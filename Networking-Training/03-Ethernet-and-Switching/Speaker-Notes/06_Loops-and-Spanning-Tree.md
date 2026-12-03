# Session 6: Loops and Spanning Tree

Speaker notes exported from the presentation. Timings in square brackets are indicative (the session is ~30 minutes).

## Slide 1: Loops and Spanning Tree

[~1 min] Sessions 4 and 5 gave us redundant links between switches. Redundancy is good, but at Layer 2 it can cause the most dramatic outage a network can have: a loop. Today: why loops are so destructive, how Spanning Tree elects a root and blocks redundant paths, the port roles and states, RSTP, protective features like PortFast and BPDU Guard, and how to check it all.

## Slide 2: Topic 3 roadmap: seven sessions, one story

[~1 min] Show where this session sits. Each presenter builds on the previous one, from the first session to the final end-to-end session on our reference network. Session 6 is highlighted.

## Slide 3: By the end of this session you can…

[~1 min] Read the objectives aloud. Point at the right-hand panel: it shows what you are assuming the audience already knows and where the topic is taken further, so nobody feels the session is isolated.

## Slide 4: Why a Layer 2 loop is so destructive

[~4 min] Three switches joined in a triangle. A PC sends a broadcast. Switch 1 floods it to both neighbours. Switch 2 floods it onward to Switch 3; Switch 3 floods it onward to Switch 2, and so on, round and round, in both directions. Unlike IP packets, Ethernet frames have no time-to-live, so a looping frame circulates forever. Every switch also sees the same source MAC arriving on different ports in rapid succession, so its MAC table flaps. Within seconds the links are full of copies of the same frames: a broadcast storm. CPU use hits 100 percent, the network is unusable, and even management access may fail.

## Slide 5: Spanning Tree Protocol in four decisions

[~4 min] STP, IEEE 802.1D, turns a looped topology into a loop-free tree by blocking some ports. Switches exchange small messages called BPDUs to decide. Decision 1: elect one root bridge, the switch with the lowest bridge ID: priority (default 32768) then MAC address as a tie-breaker. Decision 2: every other switch picks one root port, the port with the lowest total cost to reach the root. Decision 3: on each segment, one designated port, the one closest to the root, forwards for that segment. Decision 4: every port that is neither root nor designated is blocked. Blocked ports still listen to BPDUs, so they can take over if something fails.

## Slide 6: STP result: a tree with one blocked link

[~4 min] The same triangle after STP. Switch 1 has the lowest bridge ID, so it is the root bridge; all its ports are designated and forward. Switch 2 and Switch 3 each have a root port pointing directly to Switch 1. On the link between Switch 2 and Switch 3, one end is the designated port and forwards; the other end, on the switch with the higher bridge ID, is blocked. The loop is gone, the topology is a tree. If the link between Switch 1 and Switch 2 fails, Switch 2 unblocks the port towards Switch 3 and traffic continues, after the convergence time. Ask: which link carries traffic between Switch 2 and Switch 3 in normal operation? (Via Switch 1.)

## Slide 7: Port roles, states and costs

[~4 min] Classic STP has five states: blocking, listening, learning, forwarding and disabled; moving from blocking to forwarding takes up to 30 to 50 seconds, which is why classic STP feels slow. RSTP, IEEE 802.1w, replaces them with three states (discarding, learning, forwarding) and adds roles alternate and backup, and uses a handshake so a failed link recovers in about one to a few seconds. RSTP is the modern default: Cisco calls its per-VLAN version Rapid PVST+. Costs: 10 Mbps 100, 100 Mbps 19, 1 Gbps 4, 10 Gbps 2 in the classic short method; the lower the better.

## Slide 8: Protecting the spanning tree

[~4 min] Four tools. Root bridge placement: do not leave the election to chance. Set the priority on the core or distribution switch lower, for example 4096 as primary and 8192 as secondary, so that an access switch never becomes root. PortFast: on access ports facing PCs, PortFast skips the waiting states so the port is forwarding immediately: otherwise a PC may wait 30 seconds and fail to get DHCP. BPDU Guard: if a BPDU arrives on a PortFast port, someone has plugged in a switch: the port is err-disabled to protect the tree. Root Guard and Loop Guard protect against unexpected root changes and one-way link failures. Remember: PortFast only on access ports, never on switch-to-switch links.

## Slide 9: Configuring and checking STP (Cisco style)

[~4 min] The recipe: spanning-tree mode rapid-pvst selects the modern per-VLAN RSTP. spanning-tree vlan 10 root primary lowers the priority so this switch becomes root for VLAN 10; root secondary sets the backup. On access ports, spanning-tree portfast and spanning-tree bpduguard enable. Verify: show spanning-tree shows each VLAN, the root's bridge ID and, for each port, role and state (Root, Desg, Altn; FWD or BLK). Look for the line 'This bridge is the root' to confirm the root. show spanning-tree summary gives totals and show spanning-tree root shows the root ID and cost per VLAN.

## Slide 10: STP in our reference network

[~3 min] Look for loops in the picture: each access switch connects to two distribution switches, and the distribution and core switches are cross-connected. These redundant links form loops, so STP (RSTP) is running. The design rule is that the root bridge should be a central switch: ideally a core or distribution switch, with the other as the secondary root. Access switches have a high priority so they never become root. Blocked ports are normal: expect some uplinks to show as blocked or alternate. Where Layer 3 links are used between layers, routing avoids Layer 2 loops there, a design choice for Topic 9.

## Slide 11: STP problems and symptoms

[~4 min] Storm: everything slow or down, all link lights flashing in unison, CPU at 100 percent, MAC flapping logs. Fastest fix is to find and remove the loop (unplug the offending cable) then diagnose. Unplanned root: someone adds a switch with default priority and a low MAC, becomes root, and traffic takes odd paths, even through an access switch; fix with root primary and root guard. Slow DHCP at start-up: missing PortFast on access ports. Frequent topology changes: a flapping link or port without PortFast; see the logs. BPDU Guard shut a port: a switch or hub was plugged in; find the device, remove it, then recover the port (shutdown, no shutdown).

## Slide 12: Session 6 in five lines

[~1 min] Recap and questions.

## Slide 13: Quick check: can you answer these?

ANSWERS:
1) Ethernet frames have no time-to-live, so they circulate forever, and broadcasts multiply into a storm.
2) The switch with the lowest bridge ID (priority, then MAC address).
3) Blocked (discarding or alternate): kept in reserve.
4) Access ports facing end devices, with BPDU Guard; never on switch-to-switch links.
5) show spanning-tree (or show spanning-tree root).

## Slide 14: Next: Session 7, Layer 2 Troubleshooting in Action

[~30 s] Hand over to Session 7, the last of Topic 3: putting all of Layer 2 together in a troubleshooting session.
