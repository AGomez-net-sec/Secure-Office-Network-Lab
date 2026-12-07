***//Secure Small Office Network (Cisco Packet Tracer)//***



I'm an IT student working toward a career in cybersecurity. I built this lab to get hands-on with the networking fundamentals that security work depends on. The goal was simple: design a small office network where guests can get online but can't reach the company servers.



**//What I built//**



An office network split into three VLANs and routed through a single router:



| VLAN | Name | Subnet | Gateway | Devices |

|------|------|--------|---------|---------|

| 10 | Staff | 192.168.10.0/24 | 192.168.10.1 | PC1, PC2 |

| 20 | Guest | 192.168.20.0/24 | 192.168.20.1 | PC3, PC4 |

| 30 | Servers | 192.168.30.0/24 | 192.168.30.1 | Server1 |



!\[Network topology](screenshots/01 Topology)



**//How it works//**



\- \*\*VLANs on the switch (SW1):\*\* I created the three VLANs and assigned each device's port to the right one, which separates the traffic at Layer 2.

\- \*\*Router-on-a-stick (R1):\*\* The router connects to the switch through one trunk link (SW1 Gi0/1 to R1 g0/0). I created one subinterface per VLAN, and each one acts as that VLAN's default gateway.

\- \*\*Access control list:\*\* I wrote an ACL called `GUEST\_RESTRICT` that blocks the Guest subnet from reaching the Servers subnet and allows everything else. I applied it inbound on the Guest subinterface so the traffic is stopped as early as possible.



**//Testing//**



| Test | Expected | Result |

|------|----------|--------|

| Staff PC pings Server1 | Works | Passed |

| Guest PC pings its gateway | Works | Passed |

| Guest PC pings Server1 | Blocked | Blocked, as intended |



After testing, `show access-lists` showed 12 matches on the deny rule, which came from the failed pings to the server.



!\[Guest blocked from server](screenshots/06 Guest Blocked)

!\[ACL match counts](screenshots/08 ACL Hits)



More screenshots (VLAN table, trunk status, router interfaces) are in the \[`screenshots`](screenshots/) folder.



**//A problem I ran into//**



At first, none of my PCs could reach their gateways. I had set the trunk on Gi0/1, but I had plugged the router into Fa0/6, so the VLANs had no path to the router. Running `show interfaces status` made it obvious: Fa0/6 was connected but sitting in VLAN 1, and Gig0/1 was set to trunk but not connected. I moved the cable to Gi0/1, and everything started working.



**//What I learned//**



\- How a trunk link carries multiple VLANs, and why the `encapsulation dot1Q` number has to match the VLAN ID.

\- Why ACL order matters. Rules are checked top to bottom, and the invisible "deny all" at the end means I needed an explicit `permit ip any any`.

\- How to verify my work with show commands (`show vlan brief`, `show interfaces trunk`, `show ip interface brief`, `show access-lists`) instead of assuming it worked.

\- How to troubleshoot from the bottom up: check the cabling and port status first, then VLANs, then routing.



**//Things I'd improve next//**



\- \[Block Guest from reaching Staff as well.]

\- \[Add NAT and a simulated internet connection.]

\- \[Monitor this network with a SIEM in a separate lab.]



**//Files//**



\- `secure-office-network.pkt`: the Packet Tracer project (open with Cisco Packet Tracer)

\- `configs/`: router and switch configurations (passwords removed)

\- `screenshots/`: proof of each configuration and test



**//Tools//**



Cisco Packet Tracer, Cisco IOS CLI

