
# Small Business Network Design, Implementation and Security

## Project Overview

I designed, implemented and secured a simulated small-business network supporting 15 employee workstations across HR, Finance and IT, alongside a shared server.

To minimise infrastructure costs while maintaining departmental separation, I used a Cisco 2960-24TT switch and a Cisco 1941 router.

The implementation incorporates VLAN segmentation, IPv4 subnetting, 802.1Q trunking, inter-VLAN routing, automated IP addressing and extended Access Control Lists (ACLs).

This independent practical project was completed using Cisco Packet Tracer.

## Network Topology

![Network Topology](01-%20Network%20design/Network_Topology.png)

## Project Outcomes

- 15 employee workstations successfully configured.
- Four VLANs and dedicated IPv4 subnets implemented.
- Three departmental DHCP pools configured.
- Two extended ACLs implemented.
- 19 successful network tests and verification checks.
- Three technical faults diagnosed and resolved.

## Technologies and Skills Demonstrated

- Cisco IOS configuration
- IPv4 addressing and subnetting
- VLAN segmentation
- IEEE 802.1Q trunking
- Router-on-a-stick inter-VLAN routing
- DHCP configuration
- Extended Access Control Lists (ACLs)
- Network troubleshooting and root cause analysis
- Network testing and validation
- Technical documentation

## Business Requirements

The simulated business required a cost-effective network infrastructure that would:

- Support 15 employee workstations and one shared server.
- Provide logical separation between HR, Finance and IT.
- Enable authorised inter-VLAN communication.
- Automatically assign IP addresses to employee workstations.
- Restrict direct communication between HR and Finance.
- Maintain shared server accessibility across all departments.
- Accommodate future network expansion.

## IP Addressing Plan

Parent network: `192.168.10.0/24`

Subnet mask: `255.255.255.224`

| Department | VLAN | Subnet | Default Gateway |
|---|---|---|---|
| HR | 10 | 192.168.10.0/27 | 192.168.10.1 |
| Finance | 20 | 192.168.10.32/27 | 192.168.10.33 |
| IT | 30 | 192.168.10.64/27 | 192.168.10.65 |
| Servers | 40 | 192.168.10.96/27 | 192.168.10.97 |

The shared server was assigned the static IP address `192.168.10.98`.

Each subnet provides 30 usable host addresses, including its default gateway. Four additional /27 subnets remain unallocated for future expansion.

## VLAN and Switch Port Allocation

| VLAN ID | VLAN Name | Switch Ports | Connected Devices |
|---|---|---|---:|
| 10 | HR | Fa0/1–Fa0/5 | 5 |
| 20 | FINANCE | Fa0/11–Fa0/15 | 5 |
| 30 | IT | Fa0/6–Fa0/10 | 5 |
| 40 | SERVERS | Fa0/16 | 1 |

GigabitEthernet0/1 was configured as an 802.1Q trunk carrying VLANs 10, 20, 30 and 40.

## Inter-VLAN Routing

Router-on-a-stick was implemented using four logical subinterfaces on the Cisco 1941 router.

| Router Subinterface | VLAN | Gateway Address |
|---|---|---|
| G0/1.10 | 10 | 192.168.10.1/27 |
| G0/1.20 | 20 | 192.168.10.33/27 |
| G0/1.30 | 30 | 192.168.10.65/27 |
| G0/1.40 | 40 | 192.168.10.97/27 |

This design enabled inter-VLAN communication through a single physical Ethernet connection, reducing hardware requirements and infrastructure costs.

## DHCP Implementation

The Cisco 1941 router was configured to provide automatic IPv4 addressing to employee workstations.

| DHCP Pool | Available Address Range | Default Gateway |
|---|---|---|
| HR | 192.168.10.2–30 | 192.168.10.1 |
| FINANCE | 192.168.10.34–62 | 192.168.10.33 |
| IT | 192.168.10.66–94 | 192.168.10.65 |

All 15 employee workstations successfully received unique IP addresses within their respective departmental subnets.

## Network Security

Extended IPv4 ACLs were implemented to enforce the following access control policy:

| Source | HR | Finance | IT | Shared Server |
|---|---|---|---|---|
| HR | Allowed | Denied | Allowed | Allowed |
| Finance | Denied | Allowed | Allowed | Allowed |
| IT | Allowed | Allowed | Allowed | Allowed |

### ACL Configuration

```cisco
access-list 101 deny ip 192.168.10.0 0.0.0.31 192.168.10.32 0.0.0.31
access-list 101 permit ip any any

access-list 102 deny ip 192.168.10.32 0.0.0.31 192.168.10.0 0.0.0.31
access-list 102 permit ip any any
```

ACL 101 was applied inbound to the HR router subinterface, while ACL 102 was applied inbound to the Finance router subinterface.

The implemented policy restricts communication between HR and Finance while preserving other IPv4 connectivity.

## Testing and Validation

A structured testing approach was used to establish baseline connectivity before implementing security restrictions and to verify network functionality afterwards.

| Test Category | Performed | Passed |
|---|---:|---:|
| Pre-ACL connectivity | 6 | 6 |
| Post-ACL security acceptance | 8 | 8 |
| DHCP regression checks | 5 | 5 |
| **Total** | **19** | **19** |

### Verification Commands

```text
show vlan brief
show interfaces trunk
show ip interface brief
show ip route
show ip dhcp pool
show ip dhcp binding
show access-lists
ping
ipconfig /all
arp -a
```

### Validation Outcomes

- Successful inter-VLAN routing.
- Successful DHCP allocation to all employee workstations.
- HR-to-Finance communication blocked.
- Finance-to-HR communication blocked.
- IT connectivity to HR and Finance maintained.
- Shared server connectivity maintained across all departments.
- Successful DHCP renewal on Finance-PC1 following ACL implementation.

## Troubleshooting Experience

Three technical incidents were diagnosed and resolved during implementation.

| Incident | Fault | Root Cause | Resolution |
|---|---|---|---|
| INC-001 | Incorrect VLAN assignments | Finance and IT access ports assigned to incorrect VLANs | Corrected switch port assignments |
| INC-002 | Inactive 802.1Q trunk | Router Ethernet interface administratively disabled | Enabled the router interface and verified trunk operation |
| INC-003 | Incorrect ACL assignment | ACL 101 applied to the Finance subinterface instead of ACL 102 | Corrected ACL assignment and verified deny counters |

Each corrective action was followed by verification testing to confirm that the fault had been resolved.

## Project Documentation

The repository contains the completed network simulation, device configurations, verification evidence and supporting technical documentation.

| Resource | Description |
|---|---|
| [Network Design](01-%20Network%20design/) | Annotated topology and IP addressing plan |
| [Packet Tracer Project](02-%20Packet%20Tracer/) | Completed network simulation |
| [Device Configurations](03-%20Configurations/) | Cisco router and switch configurations |
| [Testing Evidence](04-%20Testing%20evidence/) | Verification command outputs and network test report |
| [Troubleshooting Log](05-%20Trouble%20shooting/) | Incident records, root cause analysis and corrective actions |
| [Technical Report](06-%20Technical%20report/) | Complete technical project report |

## Design Limitations and Future Improvements

Although the implemented network meets the defined project requirements, the following improvements would increase its suitability for a production environment:

- Network device and connection redundancy.
- Layer 3 switching.
- Dedicated management VLAN.
- Secure remote administration using SSH.
- Administrative shutdown of unused switch ports.
- Switch port security and BPDU Guard.
- Stateful firewall protection.
- Centralised monitoring, Syslog and SNMPv3.

These enhancements are proposed improvements and were not implemented within the current project scope.

Testing was performed in Cisco Packet Tracer and did not include production workload performance, application-level functionality or network resilience testing.

## Key Learning Outcomes

This project strengthened my ability to translate business requirements into a functional network design, configure Cisco networking devices, enforce network access policies and systematically diagnose configuration faults.

Investigating incorrect VLAN assignments, an inactive trunk connection and a misapplied ACL reinforced the importance of root cause analysis, configuration verification and regression testing.

The project also developed my understanding of packet forwarding, ARP, IPv4 subnetting, DHCP, VLAN tagging and stateless packet filtering.

## Project Environment

| Component | Details |
|---|---|
| Simulation Platform | Cisco Packet Tracer |
| Router | Cisco 1941 |
| Switch | Cisco 2960-24TT |
| Employee Workstations | 15 |
| Shared Server | 1 |
| VLANs | 4 |
| IPv4 Subnets | 4 |
| Ethernet Connections | 17 |

## Author

**Oluwadamilola Odunlami**

Network Engineering Portfolio — Scenario 01

Completed: December 2026

Independent Network Engineering Practical Project.
