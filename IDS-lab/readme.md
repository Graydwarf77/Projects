# Mini IDS Lab

This project is a small intrusion detection lab created primarily for me to practice with commonly used cybersecurity tools, the Linux environment, and System Administration. 

## Tools
- Suricata
- Graylog
- KVM/Virsh
- Systemctl

## Architecture
For this project I amm using KVM to virtualize the lab. I'm doing this to make it easier to manage, and practice system administration tools with VMs. I'm using KVM to create the VMs for this project, which is a bare-metal hypervisor native to Linux. 

Each VM has a different role. They are: 
1. Attacker VM: The simplest VM, I used this one to simulate "attacks" on the other VMs, such as pings, ssh login attempts, and nmap scans.
2. Suricata VM: This VM hosts Suricata, an open-source intrusion detection system.
3. Graylog VM: This VM hosts Graylog, we are using the Docker setup for this lab.


## Setup Steps

## Conclusion / Lessons Learned
