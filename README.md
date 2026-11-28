# Securing an Enterprise Network

### VLAN Segmentation, Access Control and Device Hardening Using Cisco Packet Tracer

## Project Overview

This project involved designing, configuring and securing a simulated enterprise network using Cisco Packet Tracer. The goal was to improve network security through VLAN segmentation, inter-VLAN routing, Access Control Lists (ACLs), internal DNS configuration, secure remote administration and switch security measures. The project also involved testing network access restrictions and examining how traffic is handled within the simulated environment.

## 2. Project Objectives

The key objectives were to:

- Design and configure a segmented network using VLANs and subnetting.
- Deploy DHCP and DNS to support dynamic addressing and name resolution.
- Set up inter-VLAN routing to enable controlled department communication.
- Apply ACLs to restrict access to critical resources like the File Server.
- Harden network devices by limiting admin access and disabling unused services.
- Simulate and defend against basic attacks (e.g., ARP spoofing).
- Test and verify access control, service availability, and network security.
- Document configurations and security rules for review and validation.

## Tools and Technologies Used

- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960-24TT-L Switch
- WRT300N Wireless Router
- VLANs and subnetting
- Inter-VLAN routing
- Access Control Lists (ACLs)
- DHCP and DNS
- SSH
- Switch Port Security
- DHCP Snooping
- ARP table inspection

##  (Network Topology

The network consists of a router, a managed switch, departmental computers(Sales and Finance PC), an IT Admin computer, a File Server, a printer, a wireless router and a guest laptop.

Five VLANs were configured to separate departments and devices according to their roles. The router gave the inter-VLAN routing through subinterfaces connected to the switch.

**Network topology:**

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/25d3d5e7-ed6b-4881-8d5b-4d56ce507713" />


## VLAN and IP Addressing Plan

| VLAN | Name | Network | Default Gateway |
|---|---|---|---|
| 10 | Sales | 192.168.1.0/24 | 192.168.1.1 |
| 20 | Finance | 192.168.4.0/24 | 192.168.4.1 |
| 30 | Guest | 192.168.2.0/24 | 192.168.2.254 |
| 40 | IT_Admin | 192.168.5.0/24 | 192.168.5.1 |
| 50 | File_Server | 192.168.3.0/24 | 192.168.3.1 |

### Selected Device IP Addresses

| Device | IP Address |
|---|---|
| Sales PC | 192.168.1.10 |
| Printer | 192.168.1.20 |
| Finance PC | 192.168.4.10 |
| Guest Laptop | 192.168.2.101 |
| IT Admin PC | 192.168.5.10 |
| File Server | 192.168.3.10 |

Subnet mask: `255.255.255.0`

## VLAN Configuration and Inter-VLAN Routing

Five VLANs were created on the Cisco 2960 switch:

- VLAN 10 – Sales
- VLAN 20 – Finance
- VLAN 30 – Guest
- VLAN 40 – IT_Admin
- VLAN 50 – File_Server

The connection between the switch and router was configured as an 802.1Q trunk. Router subinterfaces were configured for each VLAN to enable inter-VLAN routing. With this, devices in different VLANs are able to communicate through the router, where traffic can be controlled using ACLs.

<img width="1920" height="1080" alt="VLANS" src="https://github.com/user-attachments/assets/6c0227b3-6aa6-40d7-a152-fba332d27499" />



<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ee5380e9-245c-4488-996e-887ead66a390" />


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/475eff78-d642-4174-86cb-800799a98a64" />


## Guest Network and DHCP

A WRT300N wireless router was configured for the guest network. The wireless network was assigned the SSID:

`Precious_Guest`

WPA2-PSK security was configured, and DHCP was enabled on the wireless router. The configuration included:

- Wireless router LAN IP: `192.168.2.1`
- DHCP starting address: `192.168.2.100`
- Maximum DHCP users: `50`

The Guest Laptop was manually configured with:

- IP address: `192.168.2.101`
- Default gateway: `192.168.2.254`
- DNS server: `192.168.3.10`

**Note:** The Guest Laptop was manually assigned its IP address during troubleshooting. So, the final configuration does not show a verified DHCP lease for that device.



<img width="1920" height="1080" alt="Wireless Router Configuration" src="https://github.com/user-attachments/assets/77127bdc-c21d-4568-9fa7-84dafcdc11e2" />


## DNS Configuration

The File Server was configured to provide internal DNS resolution. An internal DNS record was created to map the File Server's hostname to:

`192.168.3.10`

The hostname was tested from the Finance network and successfully resolved to the File Server's IP address.


<img width="1677" height="887" alt="DNS Record" src="https://github.com/user-attachments/assets/1c1fd098-2a33-459e-985e-08d22d7fb30c" />


<img width="1677" height="887" alt="DNS Record" src="https://github.com/user-attachments/assets/c21c9b44-ef60-4a09-a1f5-54575b24d560" />


## Access Control Lists (ACLs)

An extended ACL named `FILESERVER_ACCESS` was configured on the router and applied outbound to the File Server VLAN subinterface. The purpose was to restrict access to the File Server so that only the Finance and IT Admin networks could reach it.

### Access Policy

| Source Network | Destination | Expected Access |
|---|---|---|
| Finance – 192.168.4.0/24 | File Server – 192.168.3.10 | Permit |
| IT Admin – 192.168.5.0/24 | File Server – 192.168.3.10 | Permit |
| Sales – 192.168.1.0/24 | File Server – 192.168.3.10 | Deny |
| Guest – 192.168.2.0/24 | File Server – 192.168.3.10 | Deny |

### ACL Configuration

```text
10 permit ip 192.168.4.0 0.0.0.255 host 192.168.3.10
20 permit ip 192.168.5.0 0.0.0.255 host 192.168.3.10
30 deny ip 192.168.1.0 0.0.0.255 host 192.168.3.10
40 deny ip 192.168.2.0 0.0.0.255 host 192.168.3.10
50 permit ip any any
```

The ACL processes rules from top to bottom. The first matching rule determines whether traffic is permitted or denied. The final `permit ip any any` rule allows other IP traffic that does not match the preceding rules. So, the ACL specifically controls access to the File Server instead of just blocking all other IP communication.



<img width="750" height="267" alt="ACL-Rules" src="https://github.com/user-attachments/assets/e1aa5cb2-266a-4791-b831-f34ae895b109" />


<img width="1651" height="302" alt="Guest-ACL-Match-Counter" src="https://github.com/user-attachments/assets/ac8ae510-0beb-420d-a883-2ca16ce37fb0" />

## Router Hardening

The router was hardened to restrict remote administrative access. The following measures were implemented:

- Configured a hostname and domain name.
- Created a local administrative user account.
- Configured an enable secret.
- Generated RSA keys.
- Enabled SSH version 2.
- Configured VTY lines to use local login authentication.
- Restricted remote VTY access to SSH using `transport input ssh`.

SSH access was successfully tested from the IT Admin PC. A Telnet connection attempt was also made. The connection was closed by the router, consistent with the SSH-only VTY configuration.

<img width="860" height="37" alt="SSH-Version-2-Enabled" src="https://github.com/user-attachments/assets/bfcd6e1f-8017-4410-a260-6df54c649913" />

<img width="1677" height="887" alt="SSH-Remote-Login-Successful" src="https://github.com/user-attachments/assets/2f23e841-291f-4590-92fb-e61db77d9f8a" />

<img width="1166" height="537" alt="Telnet-Access-Rejected" src="https://github.com/user-attachments/assets/26f802fe-e138-4a9e-ac00-54cafec768a8" />


## Switch Security

### Disabling Unused Ports

Unused switch ports were administratively disabled to reduce the risk of unauthorised devices connecting through inactive interfaces. The shutdown configuration covered:

- FastEthernet0/1
- FastEthernet0/8–FastEthernet0/23

The switch interface status was checked to verify the disabled ports.

### Switch Port Security

Port Security was enabled on the connected access ports:

- FastEthernet0/2
- FastEthernet0/3
- FastEthernet0/4
- FastEthernet0/5
- FastEthernet0/6
- FastEthernet0/7

The maximum secure MAC address count was set to one per port, with the default violation action set to shutdown.

### DHCP Snooping

DHCP Snooping was enabled globally for VLAN 30 (Guest).The switch port connected to the wireless router's LAN interface, FastEthernet0/7, was configured as trusted because the wireless router gives DHCP service for the guest network. The DHCP Snooping binding table showed no bindings at the time of verification because the Guest Laptop was manually configured with a static IP address.

<img width="1677" height="887" alt="Unused-Switch-Ports-Disabled" src="https://github.com/user-attachments/assets/31f10d66-048c-47a4-8066-0c14cb6126c4" />

<img width="1677" height="887" alt="DHCP-Snooping-Configuration" src="https://github.com/user-attachments/assets/fb7c3ad6-91fd-45e2-a9a7-e7ffcb344c1b" />


## ARP Table Inspection and Testing Limitation

The ARP table on the Sales PC was inspected using:

```text
arp -a
```

The default gateway's MAC address appeared as a dynamic ARP entry.

The entry was cleared using:

```text
arp -d
```

After pinging the default gateway again, the ARP entry was learned and displayed in the table. This showed normal ARP resolution and the re-learning of a gateway's MAC address.

**Testing limitation:** An ARP spoofing attack and successful Dynamic ARP Inspection (DAI) defence were not shown. The Packet Tracer environment did not give a suitable way to complete and verify that test with the available device and command support.

The ARP work should then be treated as ARP table inspection, not proof of ARP spoofing prevention.


<img width="1616" height="476" alt="ARP-Spoofing-Resolution" src="https://github.com/user-attachments/assets/b3ee42f1-9558-4c28-81a9-c642f60107b4" />

## Simulation Mode: Traffic Filtering Tests

Packet Tracer Simulation Mode was used to observe how the ACL controlled traffic to the File Server.

Two source-to-destination tests were captured.

| Source | Destination | Expected Result | Observed Result |
|---|---|---|---|
| Sales PC – 192.168.1.10 | File Server – 192.168.3.10 | Blocked | ICMP Destination Unreachable |
| Finance PC – 192.168.4.10 | File Server – 192.168.3.10 | Allowed | ICMP Echo Reply |

### Sales to File Server

A Simple PDU was sent from the Sales PC to the File Server. The traffic reached the router, where the source and destination addresses were checked against the ACL. The Sales network matched the deny rule for the File Server, so the traffic was blocked. The test displayed an ICMP Destination Unreachable result.

### Finance to File Server

A Simple PDU was sent from the Finance PC to the File Server. The Finance network matched the permit rule. The router forwarded the traffic to the File Server, and an ICMP Echo Reply was received. These tests demonstrated that the ACL permitted Finance traffic while blocking Sales traffic to the File Server.

**Testing scope:** The Simulation Mode screenshots document the Sales and Finance tests. Although the ACL also contains rules for IT Admin and Guest, equivalent Simulation Mode packet walkthroughs were not captured for those two networks.


<img width="1920" height="1080" alt="Simulation-Mode-Sales-to-Fileserver-Blocked" src="https://github.com/user-attachments/assets/055c8cca-04eb-418a-b6c6-96b4233da572" />


<img width="1920" height="1080" alt="Simulation-Mode-Finance-to-Fileserver-Allowed" src="https://github.com/user-attachments/assets/37e182da-543a-4519-95e6-a7d05615d2b6" />



Below is the Cisco Packet Tracer project file:




## Challenges and Lessons Learned

During the project, I worked through several configuration and troubleshooting challenges, including:

- Configuring VLANs and router subinterfaces for inter-VLAN routing.
- Resolving connectivity issues between network segments.
- Configuring the guest wireless network and its addressing.
- Applying ACL rules in the correct order.
- Testing SSH access and restricting Telnet management.
- Understanding the difference between DHCP Snooping and DHCP bindings.
- Inspecting ARP entries and identifying limitations in the simulated environment.
- Using Simulation Mode to observe how access-control rules affect network traffic.

The project gave practical experience in network configuration, access control, device hardening and troubleshooting.

## Project Files and Evidence

This repository contains:

- The Cisco Packet Tracer project file (`.pkt`).
- Screenshots documenting the network topology and major configurations.
- Evidence of ACL testing and Simulation Mode results.
- Evidence of router and switch security configurations.

## Conclusion

This project showed how VLAN segmentation, inter-VLAN routing, ACLs, DNS, SSH and switch security features can be used to improve the security and organisation of a small enterprise network. The testing confirmed that the configured ACL allowed Finance access to the File Server while blocking Sales access. Router management was restricted to SSH, and selected switch security measures were implemented. Some testing, particularly ARP spoofing defence, remained limited by the Packet Tracer environment. These limitations have been documented to distinguish verified results from work that was not fully shown but will be figured out in due time.


