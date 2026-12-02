# Enterprise Multi-Branch Network Design, Implementation & Security

A three-site enterprise network designed, implemented, and verified using **Cisco Packet Tracer 9.0.1**. The infrastructure connects a Colombo Head Office with two branch offices in Kandy and Galle through an ISP network.

The project demonstrates enterprise networking concepts, including hierarchical switching, VLAN segmentation, dynamic routing, network redundancy, firewall security, DMZ architecture, site-to-site IPsec VPNs, centralized network services, and device hardening.

## Network Topology

<img width="1780" height="612" alt="image" src="https://github.com/user-attachments/assets/fbfa860e-17ff-4195-9c91-d3d6472bb658" />


*Figure 1: Enterprise multi-branch network topology (Evidence E-01).*

> Replace `docs/topology.png` with your exported Packet Tracer topology screenshot.

## Project Highlights

| Area | Implementation |
|---|---|
| Switching | Hierarchical network design (Core, Distribution, Access), VLAN segmentation, and IEEE 802.1Q trunking |
| Resilience | Rapid PVST+, PortFast, BPDU Guard, EtherChannel, and HSRP gateway redundancy for nine HQ VLANs |
| Routing | Layer 3 switching and OSPF Process 1 (Area 0) across HQ, ISP, and both branches |
| Firewalls | Three Cisco ASA firewalls with least-privilege ACLs and DMZ security |
| VPN | Two site-to-site IPsec VPN tunnels (HQ–Kandy and HQ–Galle), using AES-256 and SHA |
| Network Services | Centralized DHCP with DHCP relay, DNS, HTTP/HTTPS, FTP, SMTP/POP3 email |
| DMZ | Separate DMZ network hosting a public-facing web server |
| Security | Enable secret, password encryption, local user accounts, SSH v2, and login banners |
| Verification | 20-test verification matrix, troubleshooting documentation, and evidence screenshots |

## Network Architecture Overview

The infrastructure consists of three enterprise sites connected through an ISP network.

| Site | Estimated Users | Network Address Space | Key Devices |
|---|---:|---|---|
| Colombo Head Office (HQ) | ~300 | `10.10.0.0/16` | CORE-1, CORE-2, DIST-1, DIST-2, ASA-HQ, R-HQ, Server Farm, DMZ |
| Kandy Branch | 100 | `10.20.0.0/16` | R-BR1, ASA-BR1, BR1-MLS, Access Switches, Wireless AP |
| Galle Branch | 100 | `10.30.0.0/16` | R-BR2, ASA-BR2, BR2-MLS, Access Switches, Wireless AP |
| ISP / WAN | N/A | `172.16.0.0/16` | R-ISP and three point-to-point /30 links |

### Centralized Server Addressing

| Server | IP Address | Purpose |
|---|---|---|
| DHCP Server | `10.10.60.10` | Centralized IP address allocation |
| DNS Server | `10.10.60.11` | Internal name resolution |
| Web Server | `10.10.60.12` | Internal web hosting |
| File Server | `10.10.60.13` | File transfer services |
| Email Server | `10.10.60.14` | SMTP and POP3 email services |
| DMZ Web Server | `10.10.70.10` | Public-facing web services |

*The complete VLAN, subnet, gateway, and transit-link addressing plan is documented in the project report.*

## Technologies and Protocols

- **Switching:** VLANs, 802.1Q Trunking, EtherChannel
- **Spanning Tree:** Rapid PVST+, PortFast, BPDU Guard
- **Redundancy:** HSRP
- **Routing:** OSPF, Inter-VLAN Routing, Layer 3 Switching
- **Network Security:** Cisco ASA, ACLs, DMZ
- **VPN:** Site-to-Site IPsec, AES-256, SHA
- **Network Services:** DHCP, DHCP Relay, DNS, HTTP, HTTPS, FTP, SMTP, POP3
- **Device Management:** SSH v2, Local Authentication, Password Encryption
- **Simulation:** Cisco Packet Tracer 9.0.1

## Repository Structure

```text
Enterprise-Multi-Branch-Network/
│
├── Final_Project.pkt
│
├── docs/
│   ├── Final_Report.docx
│   ├── Final_Report.pdf
│   └── topology.png
│
├── configs/
│   ├── routers/
│   │   ├── R-HQ
│   │   ├── R-ISP
│   │   ├── R-BR1
│   │   └── R-BR2
│   │
│   ├── switches/
│   │   ├── Core/
│   │   ├── Distribution/
│   │   ├── Access/
│   │   └── Branch-MLS/
│   │
│   └── firewalls/
│       ├── ASA-HQ
│       ├── ASA-BR1
│       └── ASA-BR2
│
└── evidence/
    ├── E-01
    ├── E-02
    ├── ...
    └── E-26
```

## How to Open the Project

1. Install **Cisco Packet Tracer 9.0.1 or later**.
2. Clone or download this repository.
3. Open `Final_Project.pkt` using Cisco Packet Tracer.
4. Inspect the network topology and device configurations.
5. Generate traffic from a branch network before testing the IPsec VPN.

### VPN Testing

For example, generate traffic from Kandy to the HQ network:

```text
BR1-MLS# ping 10.10.10.1 source 10.20.10.1
```

Alternatively, use the extended ping feature in Packet Tracer.

Verify the VPN security associations on R-HQ:

```text
R-HQ# show crypto isakmp sa
R-HQ# show crypto ipsec sa
```

> IPsec security associations may expire while the network is idle in Packet Tracer. Generate interesting traffic before checking the VPN status.

**Note:** Device credentials are provided separately and are not included in this repository.

## Verification and Testing

The project includes a 20-test verification matrix covering routing, switching, redundancy, network services, security, and VPN connectivity.

| Verification | Expected Result |
|---|---|
| `show ip ospf neighbor` on R-ISP | Three neighbors in FULL state |
| `show standby brief` on CORE-1 | Active for all HSRP groups |
| Branch LAN to HQ (extended ping using LAN source) | 100% success |
| R-ISP ping to a branch LAN | Blocked by ASA security policy (intended) |
| `show crypto isakmp sa` on R-HQ | Two QM_IDLE entries after generating traffic |
| DHCP at HQ, Wi-Fi, and both branches | Correct IP address, gateway, and DNS |
| `nslookup www.corp.local` | Resolves to `10.10.60.12` |
| Web, FTP, and email from branches | Working across the VPN |
| DMZ web server | Accessible from HQ and blocked from branches |

## Troubleshooting and Implementation Challenges

During implementation, several real-world networking and configuration issues were identified and resolved.

| Problem | Resolution |
|---|---|
| ASA configurations lost after reload | Saved configurations using `write memory` on each firewall |
| IPsec tunnels expired (SPI 0x0) | Re-applied crypto maps and generated interesting traffic |
| Branch DHCP requests failed | Identified ASA filtering of DHCP server replies and added explicit reply permits above the final deny rule |
| Security licence activation issue | Completed the licence registration and acceptance procedure |

The project report includes twelve documented troubleshooting cases, their root causes, and implemented solutions.

## Known Limitations

The following limitations are specific to the Cisco Packet Tracer simulation environment:

1. **ASA IPsec limitation:** Packet Tracer ASA devices do not support the required IPsec VPN functionality. Therefore, the two VPN tunnels are implemented using router-to-router IPsec.
2. **Kandy-to-Galle connectivity:** Inter-branch traffic is routed through the ISP and is not encrypted.
3. **Email domain:** The email domain uses `corp.com` because Packet Tracer does not accept `.local` for its email service. Internal DNS, web, and DMZ names use `corp.local`.
4. **DHCP reply handling:** Explicit DHCP reply permits are required on the simulated branch ASAs.
5. **ASA SSH limitation:** SSH access is not supported on the simulated ASA devices.

## Skills Demonstrated

Through this project, I developed practical knowledge and hands-on experience in:

- Enterprise network architecture and hierarchical network design
- VLAN configuration and network segmentation
- Inter-VLAN routing and Layer 3 switching
- Spanning Tree Protocol and switching loop prevention
- HSRP gateway redundancy and EtherChannel
- OSPF dynamic routing
- Cisco ASA firewall configuration and access control
- DMZ architecture and network security
- Site-to-site IPsec VPN configuration
- DHCP, DNS, and centralized network services
- Network device hardening and secure remote management
- Network troubleshooting, testing, and technical documentation

## Project Documentation

The repository includes:

- Complete Cisco Packet Tracer network simulation
- Detailed technical implementation report
- Router, switch, and firewall configurations
- Network topology diagram
- Configuration and verification screenshots (E-01 to E-26)
- Troubleshooting records and test results

## Author

Lakshitha Walakuluarachchi

Aspiring Network and Security Engineer

- **GitHub:** [WalakuluArachchiLakshitha](https://github.com/WalakuluArachchiLakshitha)
- **LinkedIn:** www.linkedin.com/in/lakshitha-w-arachchi

---

*This project was developed for practical learning and professional portfolio development, focusing on enterprise networking, infrastructure security, and network administration.*
