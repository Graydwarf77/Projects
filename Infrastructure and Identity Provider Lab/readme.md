# Project Overview: Enterprise IAM & Two-Tier PKI Zero-Trust Lab
While I had previously studied PKI infrastructure in my university coursework, I built this lab to bridge the gap between the theoretical learning I did then, and the hands on security engineering I do now. My goal was to deploy enterprise-grade authentication resources from the ground up, enforcing modern cryptographic standards and multi-factor authentication.

For this project, I engineered two primary security pillars: 

- **An Identity Provider (IdP):** Powered by Keycloak for centralized authentication and policy enforcement.  
- **A Two Tier Certificate Authoirty (CA):** A Linux-based PKI environment to manage internal cryptographic trust.

## Infrastructure & Containerization
Historically, I have relied on hypervisors like KVM to provision full virtual machines for my homelab environments. For this architecture, I pivoted entirely to Docker. Containerization significantly streamlined the deployment and allowed me to isolate the services efficiently on my host network.

The environment consists of two primary services defined in my docker-compose.yml:
1. A lightweight Ubuntu container acting as the Certificate Authority.
2. The Keycloak Identity Provider instance.

```
version: '3.8'

services:
  ca_utility:
    image: ubuntu:latest
    container_name: ca_utility
    volumes:
      - /srv/storage/docker_volumes/ca_files:/root/ca_files
    networks:
      - pki_network
    tty: true
    stdin_open: true
    restart: unless-stopped

  keycloak_server:
    image: quay.io/keycloak/keycloak:24.0.2
    container_name: keycloak_server
    command: start-dev
    environment:
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: AdminPassword123!
      KC_HTTP_PORT: 8080
      KC_HOSTNAME_STRICT: "false"
    ports:
      - "8000:8080"
    networks:      
      - pki_network
    restart: unless-stopped

networks:
  pki_network:
    driver: bridge

```

Both services spun up cleanly, allowing me to transition immediately into security configuration.

## Identity Provider Initialization & Hardening
Once Keycloak was online, my first priority was establishing a secure baseline. I immediately cycled the default administrative credentials and implemented a robust global password policy (14 Char min, Requiring Upper-Case, Special Char, and Number).

To simulate a real-world enterprise environment, I implemented Role-Based Access Control (RBAC) by defining specific organizational groups (e.g., Security-Admins and Standard-Users) and provisioning test accounts within them. This foundational structure became useful later when testing authentication flows.

## Establishing the Public Key Infrastructure (PKI)

The most complex engineering phase was establishing the Certificate Authority. The primary objective was to eliminate default HTTP traffic, as it is unencrypted and is therefore vulnerable to Man in the Middle attacks. 

1. **The Root CA**

First, I generated the Root CA's private key. From a security perspective, this is the most sensitive asset in the entire project. If compromised, an adversary could forge trusted certificates across the entire network. 

`openssl genrsa -aes256 -out rootCA.key 4096`

Next, I generated the self-signed Root Certificate using that key:

`openssl req -x509 -new -nodes -key rootCA.key -sha256 -days 3650 -out rootCA.crt`

2. **The Intermediate (Issuing) CA**

Best practice dictates that a Root CA should never issue day-today certificates. Therefore, I generated a separate private key for an Intermediate CA. 

`openssl genrsa -aes256 -out intermediate.key 4096`

I then generated a Certificate Signing Request (CSR) for the Intermediate CA and used the Root CA to securely sign it.

`openssl req -new -key intermediate.key -sha256 -out intermediate.csr`


`openssl x509 -req -in intermediate_files/intermediate.csr -CA rootCA.crt -CAkey rootCA.key -CAcreateserial -out intermediate_files/intermediate.crt -days 1825 -sha256`

3. **Application Deployment (Leaf Certificate)**

With the two-tier hierarchy established, I looked to generate a final CSR for the Keycloak server. This was a slightly different setup than the previous steps, as I had to create a .cnf file to generate the key and CSR. This is because the simple openssl commands I was using before will generate the cert based on outdated security standards, and won't inject the proper information needed to allow the cert to be trusted. 

```
keycloak.cnf
[req]
distinguished_name = req_distinguished_name
req_extensions = v3_req

[req_distinguished_name]
CN = Keycloak Identity Provider

[v3_req]
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

[alt_names]
DNS.1 = localhost
IP.1 = 127.0.0.1
```
The most important sections of this config file are in the v3_req section, and the alt_names section. The variables defined in those sections ensure that the certificate we generate will have the correct identification (the alt_names variables) and can be used for browser certification (the v3_req variables). 

Now, with this config file set up, I will use it to generate the private key and certificate signing request for the leaf certificate. 

`openssl req -new -newkey rsa:2048 -nodes -keyout keycloak.key -out keycloak.csr -config keycloak.cnf -subj "/C=US/ST=WA/O=Ukai Palace Lab/CN=Keycloak Identity Provider"`

Afterwards, I generated the leaf certificate for my Keycloak instance using the certificate signing request I had just generated. 

`openssl x509 -req -in keycloak.csr -CA ../intermediate_files/intermediate.crt -CAkey ../intermediate_files/intermediate.key -CAcreateserial -out keycloak.crt -days 47 -sha256`

I securely mounted this final certificate and its corresponding private key into the Keycloak Docker container.

```
version: '3.8'

services:
  ca_utility:
    build: .
    container_name: ca_utility
    volumes:
      - /srv/storage/docker_volumes/ca_files:/root/ca_files
    networks:
      - pki_network
    tty: true
    stdin_open: true
    restart: unless-stopped

  keycloak_server:
    image: quay.io/keycloak/keycloak:24.0.2
    container_name: keycloak_server
    command: start-dev --http-enabled=false --https-port=8443
    environment:
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: AdminPassword123!
      KC_HTTP_PORT: 8080
      KC_HOSTNAME_STRICT: "false"
      KC_DB: dev-file
      KC_HTTPS_CERTIFICATE_FILE: /cert_storage/certs/keycloak.crt
      KC_HTTPS_CERTIFICATE_KEY_FILE: /cert_storage/certs/keycloak.key
    ports:
      - "8443:8443"
    volumes:
      - /srv/storage/docker_volumes/keycloak_data:/opt/keycloak/data
      - /srv/storage/docker_volumes/ca_files/leaf_files:/cert_storage/certs:ro
    networks:
      - pki_network
    restart: unless-stopped

networks:
  pki_network:
    driver: bridge


```

Upon restarting the services, the Keycloak web interface successfully negotiated a secure, encrypted connection using our custom PKI!

![Screenshot of a website showing the link of the Keycloak website with a https connection.](./Media/https.png)

## MFA Setup for Zero-Trust Enforcement
For the final phase of the project, I returned to the Keycloak admin console to harden the user access policies. By default, standard authentication requires only a username and password. to harden the process, I modified the standard registration flow to mandate Time-Based One-Time Password (TOTP) for all users. 

![Screenshot showing a new flow being created in Keycloak.](./Media/FlowScreen1.png)
![Photo showing the completed flow for the new MFA section.](./Media/FlowSetup.png)

By enforcing this at the identity provider level, any application utilizing this Keycloak instance for authentication automatically inherits strong MFA requirements, fulfilling both the "something  you know" and "something you have" security factors. Finally, I verified that the my flow was working by going through the MFA setup with a standard user account. 

<video src="https://github.com/user-attachments/assets/c3ca14c1-02e6-419d-869b-a1826b7b4a4e" controls="controls" style="max-width: 100%;"></video>

## Key Takeaways
* **Containerization Accelerates Deployment:** Shifting from heavy virtual machines to Docker drastically reduced infrastructure overhead. The ability to define complex, multi-node environments in a single YAML file is incredibly powerful, and I plan to utilize containerization heavily in future infrastructure builds.

* **Cryptographic Chain of Trust Complexity:** Manually building a Root-to-Intermediate-to-Leaf certificate chain gave me an appreciation for how much heavy lifting is needed to maintain and secure the PKI infrastructure across the internet. It makes sense why automated tools dominate much of the the website certificate infrastructure, and we will likely only become more reliant on them as the certificate expiration time comes down to 47 days.

* **Next Steps:** I'd really like to take this project further in the future. My current interest lies in spinning up an actual service that I could integrate with this project. I think this would let me further explore identity and authentication, both central topics to cybersecurity. 
