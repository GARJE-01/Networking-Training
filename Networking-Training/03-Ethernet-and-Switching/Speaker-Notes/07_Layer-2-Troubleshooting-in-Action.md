# Session 7: Layer 2 Troubleshooting in Action

Speaker notes exported from the presentation. Timings in square brackets are indicative (the session is ~30 minutes).

## Slide 1: Layer 2 Troubleshooting in Action

[~1 min] The last session of Topic 3 puts Ethernet and switching to work. We use a repeatable bottom-up method that now covers Layers 1 and 2, decode real command output, work through classic faults, run two labs, and learn when to escalate. We finish with a recap of the whole topic.

## Slide 2: Topic 3 roadmap: seven sessions, one story

[~1 min] Show where this session sits. Each presenter builds on the previous one, from the first session to the final end-to-end session on our reference network. Session 7 is highlighted.

## Slide 3: By the end of this session you can…

[~1 min] Read the objectives aloud. Point at the right-hand panel: it shows what you are assuming the audience already knows and where the topic is taken further, so nobody feels the session is isolated.

## Slide 4: Scenario: a PC in Office A cannot reach the gateway

[~3 min] The ticket: 'New user's PC, 10.10.10.25 expected, cannot reach anything, even the gateway 10.10.10.1.' Ask the group where to start. Thanks to Topic 2 the answer is the link: is it up? After that, climb the layers. Is the port in the right VLAN? Is the PC's MAC learned? Is the VLAN carried across the trunk to the distribution switch where the gateway lives? Is STP blocking the path? Does ARP get an answer? We use that order for the method.

## Slide 5: A six-step Layer 2 method

[~4 min] Step 1, Link: is the port up and at the right speed and duplex? (Topic 2.) Step 2, VLAN: is the access port in the right VLAN, and does that VLAN exist? Step 3, MAC: does the switch learn the PC's MAC on that port in that VLAN? Step 4, Trunk: does the VLAN cross the trunk to the gateway; are allowed lists and native VLAN consistent? Step 5, STP: is the path forwarding, or blocked, and is there a loop? Step 6, ARP: does the PC resolve its gateway's MAC? At each step either you find the fault or you can cross that layer off.

## Slide 6: Reading show vlan brief and the MAC table (illustrative)

[~4 min] Left: show vlan brief. VLAN 10 Users has ports Gi1/0/1 to Gi1/0/12. The PC is plugged into Gi1/0/15, which appears under VLAN 30 Servers: wrong VLAN. That explains why it cannot see its gateway. Right: show mac address-table shows the PC's MAC in VLAN 30 on Gi1/0/15, confirming the switch learned it in the wrong VLAN. The fix is switchport access vlan 10 on that port. Then confirm the MAC moves to VLAN 10 and the PC gets a 10.10.10.x address. The output is simplified and illustrative.

## Slide 7: Symptoms mapped to Layer 2 checks

[~3 min] Use this table as a quick decision aid. Link light but no IP: VLAN or DHCP. Gets an address in the wrong subnet: wrong VLAN. Some VLAN users on a remote switch fail: trunk allowed list or VLAN not created. Intermittent drops and MAC flapping logs: loop or duplicate MAC. Whole site slow with flashing lights: a loop. One host unreachable but pings its neighbour fine: ARP or port security. Each row begins with a command you can run in under a minute.

## Slide 8: Four classic Layer 2 faults

[~5 min] Discuss each. 1) Wrong VLAN: new user, link up, no gateway; port in VLAN 30; fix the port. 2) Trunk gap: VLAN 20 created on the access switch but missing from the allowed list on its uplink; only users in VLAN 20 on that switch fail; add it to the allowed list. 3) Native VLAN mismatch: console shows native VLAN mismatch warnings; traffic leaks between VLANs; set the same native VLAN at both ends. 4) Loop: a user plugged a desk switch into two wall ports; storm; BPDU Guard on access ports would have shut the port. Ask: what would you check first in each?

## Slide 9: Controlled-fault exercises

[~3 min] In a lab, inject one fault and have the group diagnose it with the method. Move a port into the wrong VLAN. Remove a VLAN from the trunk's allowed list. Set different native VLANs on the two ends. Connect two ports of the same switch with a cable (in a lab only; BPDU Guard may shut it). Each fault gives distinct evidence, so participants practise reading output, not guessing. Always do this on a lab switch or simulator, never production.

## Slide 10: Topic 3 labs

[~3 min] These are levels 3 and 4 of the practical-labs ladder. Lab 03: configure a switch in Packet Tracer: connect two PCs to a switch, give them addresses in the same subnet, check connectivity, observe the MAC table fill with show mac address-table, and the ARP table on the PCs. Lab 04: create multiple VLANs: create VLAN 10 and VLAN 20, put PCs in different VLANs, show that they cannot talk although they share one switch, then connect two switches with a trunk and confirm each VLAN crosses it. Each lab has a baseline, a controlled failure, expected observations and verification. Run them in pairs.

## Slide 11: When to escalate, and with what

[~3 min] Escalate when you have proved a fault is outside your scope or permissions: a switch that is down or rebooting, a suspected software bug, a design question (should this VLAN exist here?), a carrier problem, or a change you may not make. A strong escalation lists what is affected, when it started, the layer you proved good, the commands and outputs you collected, and what you changed. 'Network is slow' wastes time; 'VLAN 20 hosts on SW-A3 lose gateway since 09:10; trunk Gi1/0/48 allows 10,30,40; VLAN 20 missing' gets a fix in minutes.

## Slide 12: What we covered in Topic 3

[~3 min] Walk through the seven sessions: one idea each. Ask everyone to say one thing they will check differently, for example looking at the MAC table or STP output first. The artefacts from this topic: seven decks, speaker notes, a knowledge check and two labs. Next Saturday: Topic 4, IP Addressing and Routing: the Layer 3 world that connects the VLANs we just built.

## Slide 13: Session 7 in five lines

[~1 min] Recap and questions.

## Slide 14: Quick check: can you answer these?

ANSWERS:
1) The link: confirm the port is up with the right speed and duplex.
2) show vlan brief (or show interfaces status).
3) show interfaces trunk (the VLAN is probably not in the allowed list).
4) A Layer 2 loop causing a broadcast storm.
5) What is affected, when it started, which layers you proved, your command outputs, and what you changed.

## Slide 15: Next Saturday: Topic 4, IP Addressing and Routing

[~1 min] This is the final session of Topic 3. Next Saturday we begin Topic 4, IP Addressing and Routing: IPv4 and IPv6, subnetting, default gateways and how packets are forwarded between the VLANs we built. Thank everyone for presenting.
