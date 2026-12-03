# Session 3: How Switches Forward Frames

Speaker notes exported from the presentation. Timings in square brackets are indicative (the session is ~30 minutes).

## Slide 1: How Switches Forward Frames

[~1 min] Sessions 1 and 2 gave us frames and MAC addresses. Now the device that uses them: the switch. Today: how a switch builds its MAC address table by watching traffic, the four things it can do with a frame, collision and broadcast domains, switch types, and how to read the MAC table.

## Slide 2: Topic 3 roadmap: seven sessions, one story

[~1 min] Show where this session sits. Each presenter builds on the previous one, from the first session to the final end-to-end session on our reference network. Session 3 is highlighted.

## Slide 3: By the end of this session you can…

[~1 min] Read the objectives aloud. Point at the right-hand panel: it shows what you are assuming the audience already knows and where the topic is taken further, so nobody feels the session is isolated.

## Slide 4: Hub, bridge, switch: how we got here

[~3 min] A hub repeats every bit it receives out of all other ports: one big collision domain, half-duplex, everyone hears everything. A bridge connected two segments and learned which MAC addresses were on which side. A switch is a multi-port bridge implemented in hardware: it learns which MAC is behind which port and forwards frames only to that port. Each port is its own collision domain, so full-duplex and no collisions. Today every wired LAN uses switches; hubs only appear in textbooks and museums.

## Slide 5: The switch's four jobs

[~4 min] Each time a frame arrives, the switch does up to four things. Learn: it reads the source MAC and records it against the port the frame arrived on, with a timer. Look up: it searches its table for the destination MAC. Forward: if it knows the port, it sends the frame out of that port only. Flood: if the destination is unknown, or broadcast, it sends the frame out of every port in the VLAN except the one it arrived on. Filter: if the destination is on the same port the frame arrived from, it drops the frame. Learning uses the source address; forwarding uses the destination address. That distinction is worth repeating.

## Slide 6: Worked example: learning in action

[~5 min] Walk the picture: switch with four ports, PC-A on port 1, PC-B on port 2, PC-C on port 3, server on port 4. The table starts empty. Step 1: PC-A sends to PC-B. The switch learns A is on port 1. B is unknown, so it floods to ports 2, 3, 4. Step 2: PC-B replies to A. The switch learns B is on port 2. A is known, so it forwards only to port 1; C and the server never see it. From now on, A and B talk privately. Ask: what does PC-C see? (Only the first flooded frame.) Entries age out after about 5 minutes without traffic on Cisco switches.

## Slide 7: The MAC address table

[~3 min] This is what you see with show mac address-table on a Cisco switch. Each entry: the VLAN, the MAC address, the type (dynamic means learned; static means configured), and the port. Notice that one port can have many MACs: a port connected to another switch or to a hub will show every MAC reachable behind it. The table is held in fast memory called CAM, so lookups are done at wire speed. The size is limited: if an attacker fills it with fake MACs (MAC flooding), the switch starts flooding everything: a security topic for Topic 7.

## Slide 8: Collision domain vs broadcast domain

[~4 min] Two terms that are often confused. A collision domain is the set of devices whose frames can collide: with hubs it was the whole segment; with switches each port is its own collision domain, and with full-duplex there are none. A broadcast domain is the set of devices that receive a broadcast from any member: a whole VLAN. A switch separates collision domains but not broadcast domains; a router (or a VLAN boundary) separates broadcast domains. So: a switch with 48 ports has 48 collision domains but one broadcast domain, until you create VLANs.

## Slide 9: Frame handling rules at a glance

[~3 min] A reference table to test understanding. Ask the room what happens for each case before revealing the row. Unknown unicast flooding is the one that surprises people: the frame is still addressed to one device but goes out everywhere until the switch learns its location, which happens as soon as that device sends anything. Switches never forward a frame back out of the port it came in on.

## Slide 10: Types of switches

[~3 min] Not all switches are the same. Unmanaged switches are plug-and-play, with no configuration, fine for a desk or lab. Managed switches have an interface (CLI, web, SNMP) for VLANs, monitoring and security: what we use in the NOC networks. A Layer 3 switch adds routing between VLANs at wire speed: the distribution and core layer in our reference design. PoE switches supply power to phones and APs. Modular and stackable designs add ports or merge several switches into one logical device.

## Slide 11: Switches in our reference network

[~3 min] Locate the three layers. Access switches connect PCs, phones and APs; they learn the MACs of end devices. Distribution switches aggregate access switches; their MAC tables hold the MACs of the switches below plus those of the gateways. The core switches carry traffic between distribution blocks and to the firewall. The MAC table at each layer looks different: an access port facing a PC has one MAC; an uplink from an access switch to distribution can have dozens. Remind the group that Layer 3 switches also route, which Topic 4 covers.

## Slide 12: Switching problems

[~3 min] Typical issues. Device not in the MAC table: no traffic from it, link down, wrong VLAN or port security block; check the port first. MAC flapping: the same MAC seen on two ports alternately, the classic sign of a loop or a duplicate MAC; the switch logs 'MAC flapping' messages. Table full: attacks or large networks; the switch floods. Slow due to flooding: unknown unicast in large volume, or too many broadcasts in a big VLAN. Aging: if a device is silent for minutes it disappears from the table and the next frame to it is flooded. Normal, but surprising when you first see it.

## Slide 13: Switch commands for forwarding

[~3 min] On a Cisco switch: show mac address-table lists everything; add 'address <mac>' to look for one device and see which port it is on; add 'interface <port>' to see what is behind a port; add 'vlan <n>' to filter. show mac address-table count tells how full the table is. clear mac address-table dynamic removes learned entries, useful when testing but disruptive. Teach the habit: find a device's port by its MAC, then trace the cable.

## Slide 14: Session 3 in five lines

[~1 min] Recap and questions.

## Slide 15: Quick check: can you answer these?

ANSWERS:
1) The source MAC address and the port the frame arrived on.
2) It floods the frame out of all other ports in the VLAN.
3) One collision domain per port (none with full-duplex).
4) A router or a VLAN boundary.
5) show mac address-table (optionally with address <mac>).

## Slide 16: Next: Session 4, VLANs and Segmentation

[~30 s] Hand over to Session 4: VLANs. A single switch can be split into several logical switches, each its own broadcast domain.
