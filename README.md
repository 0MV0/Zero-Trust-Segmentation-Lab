# Zero-Trust-Segmentation-Lab
Two-site (HQ + branch) enterprise network lab in Cisco Packet Tracer, built around zero-trust principles: VLAN segmentation, ACL-based access control, and inter-site routing. In progress.

#Zero Trust Segmentation Lab

Two-site (HQ + branch) enterprise network built in Cisco Packet Tracer around zero-trust principles: segmentation by security zone, least-privilege ACLs, redundant core and firewall pairs, and a management VLAN kept separate from user traffic. Status: in progress.

I built this to get hands-on with designing and implementing a realistic multi-site network, not just configuring isolated labs. The design is documented first, then built bottom-up in phases.

# Topology


<img width="655" height="611" alt="image" src="https://github.com/user-attachments/assets/b02ac155-2126-4974-b025-eff8dfd80cb6" />

# Design highlights


HQ: dual firewalls (active/standby), two Layer 3 core switches joined by an EtherChannel, and dual-homed access switches.
Branch: small-to-mid site using router-on-a-stick, with its own edge router and a separate ISP link.
Internet: three ISP routers, two serving HQ (redundant uplinks) and one serving the branch.
Services: AD, DHCP, DNS, NTP, RADIUS and SIEM run as separate VMs, each with its own IP. They cannot be simulated in Packet Tracer, so they are represented logically by their addressing.

### Addressing and VLAN plan

| Site | VLAN | Name | Subnet | Gateway | DHCP scope | Security zone |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| HQ | 10 | HQ-STAFF | 10.10.10.0/24 | 10.10.10.1 | .50-.200 | Inside (trusted) |
| HQ | 20 | INFRA-SERVERS | 10.10.20.0/24 | 10.10.20.1 | Static | Inside (restricted) |
| HQ | 30 | R&D | 10.10.30.0/24 | 10.10.30.1 | .50-.150 | Inside (high security) |
| HQ | 99 | NET-MGMT | 10.10.99.0/24 | 10.10.99.1 | Static | Management |
| DMZ | 50 | PUBLIC-DMZ | 172.16.50.0/24 | 172.16.50.1 | Static | DMZ |
| Branch | 110 | BR-IOT | 10.10.110.0/24 | 10.10.110.1 | .50-.150 | Branch restricted |
| Branch | 120 | BR-STAFF | 10.10.120.0/24 | 10.10.120.1 | .50-.200 | Branch inside |
| Branch | 130 | BR-WAP | 10.10.130.0/24 | 10.10.130.1 | .50-.200 | Branch guest |


### Point-to-point and WAN links

| Link | Side A | Side B | Subnet |
| :--- | :--- | :--- | :--- |
| Internet - ISP-1 | .1 | .2 | 203.0.113.0/30 |
| Internet - ISP-2 | .5 | .6 | 203.0.113.4/30 |
| Internet - ISP-3 | .9 | .10 | 203.0.113.8/30 |
| ISP-1 - HQ-FW | .1 | Active VIP .2 (standby .3) | 198.51.100.0/29 |
| ISP-2 - HQ-FW | .9 | Active VIP .10 (standby .11) | 198.51.100.8/29 |
| ISP-3 - BR-Edge-1 | .1 | .2 | 192.0.2.0/30 |
| HQ-FW - HQ-Core | Active VIP .1 (standby .2) | Core-1 .3, Core-2 .4 | 10.255.1.0/29 |

### Security design

Each VLAN belongs to a zone, and traffic between zones is denied by default and permitted only where a service needs it.

| Zone | Purpose |
| :--- | :--- |
| Inside (trusted) | Staff workstations |
| Inside (restricted) | Infrastructure servers (AD, DHCP, DNS, NTP, RADIUS, SIEM) |
| Inside (high security) | R&D workstations |
| Management | Network device management and the admin jump host |
| DMZ | Public-facing services |
| Branch restricted | IoT devices |
| Branch inside | Branch staff |
| Branch guest | Wireless guests, internet access only |

### Status

#### Done
- [x] Topology, IPAM and port-mapping documentation
- [x] Base device configuration
- [x] HQ Layer 2: VLANs, trunks, dual-homed access switches
- [x] Static EtherChannel between HQ cores (LACP kept flapping in Packet Tracer, so I used static mode)

#### In progress
- [ ] HQ firewall pair and routed links to the cores

#### Planned
- [ ] HQ inter-VLAN routing and DMZ
- [ ] ACL policy between zones, with test results
- [ ] Branch site (router-on-a-stick)
- [ ] ISP and inter-site connectivity
- [ ] Final verification tests




