
## Executive Summary
This project demonstrates enterprise local area network (LAN) design, Layer 2 segmentation using Virtual LANs (VLANs), Router-on-a-Stick Inter-VLAN routing via IEEE 802.1Q trunking, and perimeter traffic filtering using Extended Access Control Lists (ACLs). Using Cisco Packet Tracer, a multi-department network was built to isolate IT infrastructure, Engineering workstations, and Guest devices while verifying both authorized cross-VLAN communication and strict unauthorized access blocking.

---

## 1. Objective
* Design and wire a segmented enterprise topology separating IT Admin, Engineering, and Guest networks.
* Configure IEEE 802.1Q trunking and access ports on a Cisco Catalyst 2960 Layer 2 switch.
* Implement Router-on-a-Stick Inter-VLAN routing on a Cisco 2911 router using sub-interfaces.
* Enforce network security policies using an Extended ACL to block Guest traffic from reaching internal IT servers.

---

## 2. Environment & Tools
* **Simulation Platform:** Cisco Packet Tracer
* **Network Hardware:** Cisco 2911 ISR Router (`Core-Router`), Cisco Catalyst 2960-24TT Switch (`Access-Switch`)
* **End Devices:** 3 Workstations (`IT-Admin-PC`, `Eng-Workstation`, `Guest-Laptop`), 1 Internal Server (`ICT-Internal-Server`)
* **Protocols & Features:** VLANs (10, 20, 30), IEEE 802.1Q Encapsulation, Sub-interface Routing, Extended IPv4 ACLs, ICMP
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/171af7a1-18a7-4079-83ba-dede2add5437" />
<img width="814" height="575" alt="image" src="https://github.com/user-attachments/assets/bc4b58bb-cace-4bdb-9565-e12b362422f1" />

 
## 3. Implementation & Verification

### Step 1: Network Topology Design & Physical Cabling
Constructed a hierarchical star topology connecting a Cisco 2911 router (`Core-Router`) to a Catalyst 2960 switch (`Access-Switch`) via a Gigabit trunk uplink (`Gig0/0` to `Gig0/1`), with four end hosts segmented across separate FastEthernet access ports (`Fa0/1` through `Fa0/4`).

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/92a11417-5855-446f-8c78-6289ba621319" />
<img width="940" height="944" alt="image" src="https://github.com/user-attachments/assets/571b1625-12fb-4d8e-af21-a56028d1865f" />

### Step 2: Layer 2 VLAN Segmentation & 802.1Q Trunk Configuration
Created three isolated broadcast domains (`VLAN 10: IT_ADMIN`, `VLAN 20: ENGINEERING`, and `VLAN 30: GUEST_NETWORK`) on `Access-Switch`. Assigned host interfaces to static access mode and configured `GigabitEthernet0/1` as an 802.1Q trunk port to carry tagged multi-VLAN traffic to the core router.
<img width="940" height="924" alt="image" src="https://github.com/user-attachments/assets/7c975701-195b-48a3-a717-ed47a156693d" />

 ### Step 3: Router-on-a-Stick Sub-Interfaces & Extended ACL Enforcement
Configured IEEE 802.1Q sub-interfaces (`Gig0/0.10`, `Gig0/0.20`, and `Gig0/0.30`) on `Core-Router` to serve as default gateways for each subnet. Applied an inbound Extended Access Control List (`BLOCK_GUEST_TO_IT`) on `Gig0/0.30` to deny all IPv4 traffic originating from the Guest subnet (`192.168.30.0/24`) destined for the IT Admin subnet (`192.168.10.0/24`) while permitting general internet/inter-VLAN traffic.

<img width="940" height="943" alt="image" src="https://github.com/user-attachments/assets/3e563ea9-f2ae-4067-90fd-b1677aee78a3" />

<img width="940" height="940" alt="image" src="https://github.com/user-attachments/assets/607bc770-1245-4dfb-bafb-d9d6bf61d51d" />

### Step 4: End-to-End Routing & ACL Policy Verification
Verified Inter-VLAN routing via ICMP echo requests from `Eng-Workstation` to `ICT-Internal-Server` (`192.168.10.20`), confirming successful packet delivery across VLANs. Tested security isolation from `Guest-Laptop` (`192.168.30.10`), confirming permitted routing to Engineering (`192.168.20.10`) while traffic toward `ICT-Internal-Server` (`192.168.10.20`) was actively dropped (`Destination host unreachable`) by the inbound ACL.

---

## 4. Key Engineering Takeaways
* **Broadcast Containment:** Segmented network traffic into logical VLANs to reduce unnecessary broadcast overhead and isolate sensitive administrative hosts.
* **Scalable Gateway Design:** Implemented Router-on-a-Stick sub-interfaces with 802.1Q tagging to route between multiple subnets over a single physical uplink.
**Zero-Trust Subnet Isolation:** Enforced granular Layer 3/4 traffic filtering using Extended ACLs at the gateway boundary to protect internal servers from untrusted guest endpoints.

 




