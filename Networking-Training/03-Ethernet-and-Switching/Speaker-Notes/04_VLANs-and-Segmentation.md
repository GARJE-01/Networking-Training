# Session 4: VLANs and Segmentation

Speaker notes exported from the presentation. Timings in square brackets are indicative (the session is ~30 minutes).

## Slide 1: VLANs and Segmentation

[~1 min] Session 3 ended with the idea that a switch has one broadcast domain. Today we split it. VLANs are one of the most important tools in a NOC engineer's day: they separate departments, servers and guests on shared hardware. We cover what a VLAN is, why we use them, how ports are assigned, the VLAN plan of our reference network, configuration and verification, and what goes wrong.

## Slide 2: Topic 3 roadmap: seven sessions, one story

[~1 min] Show where this session sits. Each presenter builds on the previous one, from the first session to the final end-to-end session on our reference network. Session 4 is highlighted.

## Slide 3: By the end of this session you can…

[~1 min] Read the objectives aloud. Point at the right-hand panel: it shows what you are assuming the audience already knows and where the topic is taken further, so nobody feels the session is isolated.

## Slide 4: One switch, several logical networks

[~4 min] Without VLANs, every port on a switch is in the same broadcast domain: a broadcast from one PC reaches all the others, and any device could talk directly to any other. A VLAN, virtual LAN, assigns ports to separate logical networks inside the same switch. Ports in VLAN 10 form one broadcast domain; ports in VLAN 20 form another; the switch never forwards frames between them at Layer 2. Think of it as cutting one physical switch into several smaller independent switches using software. To move traffic between VLANs, you need a router (or Layer 3 switch): that is Topic 4.

## Slide 5: Why we use VLANs

[~3 min] Four main reasons. Broadcast control: smaller broadcast domains mean less noise reaching every device. Security: guest traffic or servers are separated from user PCs; traffic must pass a router or firewall where policy is applied. Flexibility: users can be placed in the right network wherever they sit, with no recabling; a change is a port setting. Organisation: one VLAN per function or department with one IP subnet each makes the network easier to understand. A VLAN on its own is not a security wall: it separates traffic at Layer 2, and the policy is enforced where VLANs meet at Layer 3.

## Slide 6: VLAN basics you need to know

[~3 min] VLAN IDs run from 1 to 4094; 12 bits in the tag. 1 to 1005 are the normal range, 1006 to 4094 are the extended range. VLAN 1 is the default: all ports start there, and it cannot be deleted. Best practice is to not use VLAN 1 for anything real and to move unused ports to a dead VLAN that is shut down. Names are labels for humans: use them. One VLAN corresponds to one IP subnet, by convention: VLAN 10 is 10.10.10.0/24 in our plan. Voice VLANs let IP phones use a separate VLAN while sharing the same cable as the PC.

## Slide 7: Access ports: putting a device in a VLAN

[~3 min] An access port belongs to exactly one VLAN, and the device connected to it knows nothing about VLANs: it sends and receives normal untagged frames. The switch adds the VLAN membership internally as the frame enters the port. So VLAN assignment is a switch-side decision: if you plug a PC into the wrong port, it joins the wrong VLAN. Static assignment is configured by the engineer on the port. Dynamic assignment, where a server decides by MAC or user login (802.1X), exists in larger networks. A trunk port, in the next session, is the other main port type.

## Slide 8: VLAN plan in our reference network

[~3 min] This is the addressing plan from the reference diagram. Office A (head office) has five VLANs: 10 Administration (users), 20 Engineering, 30 Servers, 40 Corporate Wi-Fi, 50 Guest Wi-Fi. Office B (branch) has 10 Administration, 20 Operations and 40 Corporate Wi-Fi. Note that the same VLAN number at two offices is a different VLAN on different switches: VLAN 10 in Office A is not the same broadcast domain as VLAN 10 in Office B. They are joined only through routing and the VPN. Each VLAN maps to its own /24.

## Slide 9: VLANs in the network picture

[~3 min] Point at the colour-coded VLAN blocks at the access layer: users, engineering, servers, Wi-Fi. Each is a separate broadcast domain, and each has its default gateway (the Layer 3 interface) at the distribution or core layer. The firewall sits above the VLANs, so traffic from Guest to the Internet passes the firewall, and Guest is not allowed to reach Servers. The same VLAN numbers recur at Office B but are separate and local to that site. Our example PC 10.10.10.25 is in VLAN 10 at Office A; the example server 10.20.20.50 is, by assumption, in VLAN 20 at Office B.

## Slide 10: Configuring and checking a VLAN (Cisco style)

[~4 min] Read the commands as a recipe. vlan 10 creates it, name Users labels it. interface gigabitEthernet 1/0/1 selects the port. switchport mode access makes it an access port, switchport access vlan 10 assigns it. Then verify: show vlan brief lists each VLAN with its ports; show interfaces status shows the VLAN for each port; show interfaces gi1/0/1 switchport shows the administrative and operational mode. A common typo: assigning a port to a VLAN that does not exist in the VLAN database; on older switches the port goes inactive. These are the same commands you will practise in Lab 04.

## Slide 11: VLAN problems and symptoms

[~4 min] The most common VLAN fault by far: the port is in the wrong VLAN. The PC gets a link light, but may get an IP address from the wrong DHCP scope, or no address, and cannot reach its normal gateway. Check show interfaces status or show vlan brief to find the port's VLAN. Second: the VLAN does not exist on the switch, so the port goes inactive. Third: the VLAN exists on one switch but is missing from the trunk to the next, so users at the far end cannot reach the gateway; this is the next session. Fourth: IP address and VLAN mismatch: a static IP in the wrong subnet for the VLAN. Always match VLAN, subnet and gateway.

## Slide 12: Session 4 in five lines

[~1 min] Recap and questions.

## Slide 13: Quick check: can you answer these?

ANSWERS:
1) A logical broadcast domain that can span one or more switches.
2) Broadcast control, segmentation or security, flexibility and organisation (any three).
3) switchport mode access, then switchport access vlan 10.
4) A router or Layer 3 switch.
5) The port is probably in the wrong VLAN (check show vlan brief).

## Slide 14: Next: Session 5, Trunks and Link Aggregation

[~30 s] Hand over to Session 5: trunks. VLANs become really useful when several switches share them over a single link.
