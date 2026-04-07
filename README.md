# Multibranch-network-Design
Project Overview 
The network simulates a corporate infrastructure consisting of a Head Office, Branch Office A, and Branch Office B. All branches communicate through routers via WAN links and are configured with essential network services.
## Network Architecture & Specifications.
1.Physical Topology
Head Office: 1 Router, 2 Layer-2 Switches, 1 Server, 12 PCs, and 1 Printer.
Branch A: 1 Router, 1 Switch, 6 PCs, and 1 Printer.
Branch B: 1 Router, 1 Switch, 6 PCs, and 1 Printer.
Connectivity: Routers are interconnected using Optical Fiber cables.
2. Logical Configuration (VLANs & Subnets)
The network uses Class C addressing for local networks and Class A for the WAN.
Department / Location       VLAN                    Subnet
Management(HQ)               VLAN 10                 192.168.10.0/24 
Finance (HQ)                VLAN 20              192.168.20.0/24  
IT (HQ)                     VLAN 30                192.168.30.0/24 
Branch A Staff              VLAN 40                  192.168.40.0/24 
Branch A Guest               VLAN 50                192.168.50.0/24  
Branch B Staff              VLAN 60                 192.168.60.0/24  
Branch B Sales              VLAN 70                  192.168.70.0/24 
WAN Links                    N/A                     10.0.0.0/30 
## Implemented Features
Inter-VLAN Routing: Configured using the Router-on-a-Stick method.
Dynamic Routing: OSPF (Area 0) is used to ensure full connectivity between all branches.
Network Services:
DHCP: Automatically assigns IP addresses to all PCs and Laptops.
DNS: Resolves company.com and mail.company.com.
Web Server: Hosts a company website accessible via browser.
Email Server: Configured for users manager, finance, and staff.
Security: An Access Control List (ACL) is implemented to block the Guest VLAN from accessing internal servers.
## Verification & Testing
To ensure the solution is fully functional, the following tests were performed:
1.Connectivity: Successful ICMP pings between PCs in different branches.
2.Web Access: Verified that www.company.com loads on workstation browsers.
3.Email: Successful transmission of emails between branch users.
4.DHCP: Verified all end-devices receive correct IP, Gateway, and DNS information.
5.Security: Confirmed ACL correctly drops traffic from the Guest network to internal resources.
