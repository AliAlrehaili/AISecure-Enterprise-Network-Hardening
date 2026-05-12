# 🔐 AlSecure Network Security Project

> **Enterprise Network Design & Hardening — Cisco Packet Tracer**  
> Simulated SME network for AlSecure Trading Co. implementing defense-in-depth security principles.

---

## 👤 Author

**Ali Hassan Alrehaili**  
CCNA | CompTIA Security+ | CEH v13 *(In Progress)*  
📧 aali.arraheli@gmail.com | 📍 Almadina, Saudi Arabia

---

## 📋 Project Overview

This project demonstrates a fully configured and security-hardened enterprise network built in **Cisco Packet Tracer**. It covers real-world CCNA-level networking combined with Security+ best practices.

| Metric | Details |
|--------|---------|
| **Departments** | 4 (IT, Finance, HR, Operations) |
| **Total Devices** | 18 (routers, switches, PCs, servers) |
| **VLANs** | 6 (IT, Finance, HR, Operations, Servers, Management) |
| **Routing Protocol** | OSPF Area 0 + MD5 Authentication |
| **Internet Access** | NAT/PAT Overload |
| **Tool** | Cisco Packet Tracer |

---

## 🏗️ Network Topology
![Network Topology](./Screenshots/01_Network_Topology_Final.png)
```
          [ ISP Router ]
                |
          [ Edge Router ]  ← NAT/PAT, OSPF, ACL, Hardening
                |
          [ SW-CORE L3 ]  ← Inter-VLAN Routing, OSPF, DHCP Relay
       __________|__________
      |      |      |      |      |
   [SW-IT][SW-Fin][SW-HR][SW-Ops][SW-Srv]
   4 PCs  4 PCs  3 PCs  4 PCs  3 Servers
```

### IP Addressing Table
![Network Topology](./Screenshots/02_IP_Addressing_Table.png)
| Department | VLAN | Network | Gateway |
|---|---|---|---|
| IT Department | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Finance | 20 | 192.168.20.0/24 | 192.168.20.1 |
| HR Department | 30 | 192.168.30.0/24 | 192.168.30.1 |
| Operations | 40 | 192.168.40.0/24 | 192.168.40.1 |
| Server Farm | 50 | 192.168.50.0/24 | 192.168.50.1 |
| Management | 99 | 192.168.99.0/24 | 192.168.99.1 |
| Core ↔ Edge | — | 192.168.100.0/30 | 192.168.100.1 |
| WAN Link | — | 10.0.0.0/30 | 10.0.0.1 |

---

## 🛡️ Security Controls Implemented

### ✅ VLAN Segmentation
- 6 VLANs with 802.1Q trunking
- Native VLAN changed to VLAN 99
- No VLAN 1 in use anywhere

### ✅ Access Control Lists (ACLs)
| ACL Name | Applied On | Purpose |
|---|---|---|
| `Block_Fin_To_HR` | VLAN 20 SVI (in) | Block Finance → HR & Server Farm |
| `BLOCK_HR_TO_SERVER` | VLAN 30 SVI (in) | Block HR → Server Farm |
| `BLOCK_OPS_TO_SERVER` | VLAN 40 SVI (in) | Block Operations → Server Farm |
| `SERVER_ACCESS` | VLAN 50 SVI (in) | Permit IT only → Server Farm |
| `INTERNET_IN` | WAN interface (in) | Block RFC 1918 IP Spoofing |

### ✅ Device Hardening
- SSH v2 only — Telnet disabled on all VTY lines
- `security passwords min-length 10`
- `service password-encryption`
- Enable secret (MD5 hashed)
- `exec-timeout 5 0` on Console and VTY
- `login local` on Console (line con 0)
- MOTD banner on all devices
- `no ip http server` — web access disabled
- `no ip domain-lookup`

### ✅ Port Security
- Sticky MAC — max 1 MAC per port
- Violation mode: **restrict**
- PortFast + BPDUGuard on all access ports

### ✅ DHCP Snooping
### Key Configuration Example (DHCP Snooping):
```ios
ip dhcp snooping
ip dhcp snooping vlan 10,20,30
interface GigabitEthernet0/1
ip dhcp snooping trust
```
- Enabled globally on all switches
- `no ip dhcp snooping information option` (Option 82 disabled for relay compatibility)
- Uplink ports set as **Trusted**
- All end-user ports remain **Untrusted** by default

### ✅ NAT/PAT
- PAT Overload on Edge Router WAN interface
- RFC 1918 addresses hidden from internet
- Static default route to ISP only

### ✅ OSPF + MD5 Authentication
- OSPF Area 0 between Edge Router and SW-CORE
- MD5 authentication to prevent route injection
- Passive interfaces on all end-user VLANs

### ✅ DHCP + ip helper-address
- DHCP Server in VLAN 50 (192.168.50.2)
- `ip helper-address` on all SVIs to relay DHCP across VLANs

---

## 🧪 Test Results

| # | Test Case | Source | Destination | Result |
|---|---|---|---|---|
| 1 | IT → Server | 192.168.10.x | 192.168.50.x | ✅[View Proof](./Screenshots/03_IT_to_Server_Success.png) |
| 2 | Finance → HR | 192.168.20.x | 192.168.30.x |❌[View Proof](./Screenshots/04_Finance_to_HR_Blocked.png) |
| 3 | Finance → Server | 192.168.20.x | 192.168.50.x | ❌[View Proof](./Screenshots/16_Finance_to_Server.png) |
| 4 | HR → Server | 192.168.30.x | 192.168.50.x | ❌[View Proof](./Screenshots/17_HR_to_Server.png)|
| 5 | Operations → Server | 192.168.40.x | 192.168.50.x | ❌[View Proof](./Screenshots/05_Ops_to_Server_Blocked.png) |
| 6 | Any PC → Internet | Any VLAN | 8.8.8.8 | ✅[View Proof](./Screenshots/06_Internet_Access_Nat.png)|
| 7 | Telnet to any device | Any | Any device | ❌[View Proof](./Screenshots/07_Telnet_Access_Refused.png) |
| 8 | SSH from IT → SW-CORE | 192.168.10.x | 192.168.99.1 | ✅[View Proof](./Screenshots/08_SSH_Admin_Login.png)|
| 9 | Rogue device on port | Unknown MAC | Access port | ❌[View Proof](./Screenshots/12_Port_Security_Violation(2).png) |
| 10 | OSPF neighbor formed | Edge-Router | SW-CORE | ✅[View Proof](./Screenshots/10_OSPF_Neighbor_ADJACENCY.png)|
| 11 | DHCP lease assigned | All VLANs | DHCP Server | ✅[View Proof](./Screenshots/11_DHCP_Lease_Success.png) |
| 12 | IP spoof block | 192.168.x.x | WAN interface | ❌[View Proof](./Screenshots/15_IP_Spoof_ACL_Matches.png) |
| 13 | DHCP Snooping | Untrusted port | Any | ❌[View Proof](./Screenshots/13_DHCP_Snooping_Config.png) |

---

## 📂 Repository Contents

```
AlSecure-Network-Security/
├── AiSecure_Project_Final.pkt   ← Packet Tracer file
├── AlSecure_Report_Final.pdf   ← Full project report
├── README.md                               ← This file
└── screenshots/                            ← Test result screenshots
    ├── topology.png
    ├── acl_tests.png
    ├── dhcp_test.png
    ├── ospf_neighbor.png
    └── port_security.png
```

---

## 🚀 How to Open

1. Install **Cisco Packet Tracer** (free from [Cisco NetAcad](https://www.netacad.com))
2. Clone or download this repository
3. Open `AiSecure_Project_Final.pkt` with Packet Tracer
4. Read the full report:[AlSecure_Report_Final.pdf](AlSecure_Report_Final.pdf)

---

## 🎯 Skills Demonstrated

- Enterprise hierarchical network design (Access / Core / Edge)
- VLAN segmentation and 802.1Q trunking
- Layer 3 inter-VLAN routing via SVIs
- OSPF with MD5 authentication
- NAT/PAT for internet connectivity
- Extended ACLs for security policy enforcement
- Cisco IOS device hardening
- Port Security with BPDUGuard
- DHCP Snooping
- DHCP relay with ip helper-address
- End-to-end verification and testing

---
## 📄 Documentation
For a deep dive into the configurations and security methodology, you can download the:
* [Download Full Technical Report (PDF)](AlSecure_Report_Final.pdf)

* 
*Built as part of CCNA + Security+ practical portfolio — 2026*
