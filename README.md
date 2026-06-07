# Router-Multi-Protocol-Redistribution-Lab-GNS3

📘 Overview

This project demonstrates a large-scale enterprise routing environment built in GNS3, integrating multiple dynamic routing protocols across a complex network topology consisting of 28 Cisco routers.

The lab was designed to simulate real-world service provider and enterprise network scenarios where multiple routing domains must coexist and exchange routing information securely and efficiently. The topology incorporates OSPF, EIGRP, and RIP, with controlled redistribution between protocols, authentication mechanisms, route filtering, and routing policy enforcement.

The primary focus of the project is to showcase how different routing domains can be interconnected while maintaining stability, preventing routing loops, controlling route propagation, and influencing path selection through metrics and route-maps.

📸 Topology
![Network Topology](topology.png)

🎯 Lab Objectives
Core Routing Configuration
Configure all 28 Cisco routers
Assign IP addressing to all interfaces
Configure and verify loopback networks
Establish end-to-end connectivity within each routing domain
Validate routing table population and reachability
Dynamic Routing Protocol Deployment
OSPF
OSPF deployed as the primary backbone routing protocol
Multi-area OSPF design implemented
Area 0 used as the central transit backbone
Multiple regions interconnected through Area 0
DR/BDR elections manually controlled
EIGRP
Multiple EIGRP Autonomous Systems (ASNs) deployed
Internal EIGRP routing configured within each ASN
Inter-AS communication achieved through redistribution
Route control enforced using route-maps and filtering
RIP
RIP configured on:
R29
R31
R32
RIP domains integrated into the enterprise network through redistribution
Route advertisement controlled to prevent unnecessary propagation
🔄 Multi-Protocol Redistribution

A major objective of this lab was implementing controlled route exchange between different routing domains.

Redistribution Paths
OSPF ↔ EIGRP
OSPF ↔ RIP
EIGRP ↔ EIGRP (between different ASNs)
Redistribution Techniques
Route-maps
ACL-based filtering
Metric manipulation
Route tagging
Controlled route injection
Example Redistribution Configuration
router eigrp 121
 redistribute ospf 1 metric 100000 1000 1 1 1
router ospf 1
 redistribute rip subnets route-map RIP_TO_OSPF

The redistribution design ensures:

Controlled route propagation
Loop prevention
Proper metric assignment
Predictable path selection
🔐 Authentication Implementation

Routing authentication was configured on selected multi-access segments to enhance routing security.

Authentication Methods Used
EIGRP MD5 Authentication
OSPF Authentication
Benefits
Prevents unauthorized routers from forming adjacencies
Protects routing domains from rogue route injection
Ensures trusted routing updates only
🏆 OSPF DR/BDR Election Control

To demonstrate OSPF network design best practices, DR and BDR elections were manually influenced using interface priorities.

Configuration Goals
Predetermine Designated Router (DR)
Predetermine Backup Designated Router (BDR)
Reduce unnecessary election changes
Improve stability on broadcast networks
Implementation
interface FastEthernet0/0
 ip ospf priority 255

Higher priority values were assigned to preferred routers, while lower values were used to influence BDR and DROTHER selection.

🚫 Route Filtering & Policy Control

Each router contains loopback networks representing enterprise prefixes that must be selectively advertised.

Specific routes were intentionally blocked from entering particular routing domains.

Examples
Route Type	Restriction
OSPF Block	Prevented from entering OSPF
RIP Block	Prevented from entering RIP
EIGRP Block	Prevented from entering selected EIGRP ASNs
Filtering Mechanisms
Standard ACLs
Route-maps
Redistribution filtering
Route tagging

Example:

access-list 10 permit 192.168.10.0 0.0.0.255

route-map BLOCK_OSPF deny 10
 match ip address 10

route-map BLOCK_OSPF permit 20
📊 Redistribution Strategy

Special attention was given to redistribution design to avoid common routing issues.

Key Design Principles
Inbound Route Filtering

Routes were filtered before redistribution using:

ACLs
Route-maps
Route tags
Metric Tuning

Metrics were manually assigned to:

Influence path selection
Prevent suboptimal routing
Ensure deterministic route choices
Loop Prevention

Implemented through:

Controlled mutual redistribution
Route tagging
Selective filtering
Redistribution boundaries
🧪 Validation & Verification

The following verification commands were used throughout the project:

OSPF
show ip ospf neighbor
show ip ospf database
show ip route ospf
EIGRP
show ip eigrp neighbors
show ip eigrp topology
show ip route eigrp
RIP
show ip protocols
show ip route rip
Redistribution Verification
show ip route
show ip protocols
show ip route | include EX
show ip route | include O E
show ip route | include D EX
🛠 Technologies Used
GNS3
Cisco IOS Routers
OSPF
EIGRP
RIP
Route Maps
Standard ACLs
MD5 Authentication
Route Redistribution
DR/BDR Manipulation
🎓 Key Skills Demonstrated
Enterprise Routing Design
OSPF Multi-Area Deployment
EIGRP Multi-AS Design
RIP Integration
Route Redistribution
Route Filtering & Policy Control
Routing Authentication
Traffic Engineering through Metrics
DR/BDR Election Management
Routing Loop Prevention
Advanced Troubleshooting & Verification
✅ Project Outcome

Successfully built and validated a large-scale multi-protocol routing environment where OSPF, EIGRP, and RIP domains exchanged routes through controlled redistribution. The implementation demonstrated secure routing adjacency formation, policy-based route control, DR/BDR manipulation, metric tuning, and loop-free inter-domain communication—closely resembling challenges encountered in real enterprise and service provider networks.


## 👤 Author

**Ahmad07**

Network Engineer


[LinkedIn](https://www.linkedin.com/in/bakhtiyark)
