# Session 2: NICs & Ethernet Interfaces

Speaker notes exported from the presentation. Timings in square brackets are indicative (the session is ~30 minutes).

## Slide 1: NICs & Ethernet Interfaces

[~1 min] Session 1 covered what Layer 1 carries. Today: the hardware that creates those signals, the network interface card, and the naming system for Ethernet standards, plus auto-negotiation, the feature that quietly causes many 'slow link' tickets.

## Slide 2: Topic 2 roadmap: seven sessions, one story

[~1 min] Show where this session sits. Each presenter builds on the previous one, from the first session to the final end-to-end session on our reference network. Session 2 is highlighted.

## Slide 3: By the end of this session you can…

[~1 min] Read the objectives aloud. Point at the right-hand panel: it shows what you are assuming the audience already knows and where the topic is taken further, so nobody feels the session is isolated.

## Slide 4: What is a network interface card?

[~3 min] A NIC connects a device to the network. It has a port for the cable (or a radio for Wi-Fi), electronics that turn frames into signals, and a burned-in MAC address. Today it is usually built into the motherboard, but servers often add extra NICs or high-speed adapters. The operating system talks to it through a driver: a missing or buggy driver makes a perfectly good NIC look dead. Ask: where have you seen 'Ethernet adapter' in Windows? (ipconfig output.)

## Slide 5: From application to cable

[~3 min] Follow data downward. The application hands data to the operating system, which builds packets. The driver passes frames to the NIC. The NIC's MAC part adds the frame check sequence and the PHY part turns the frame into signals. The port connects to the cable. If something fails, you can test each step: application, OS, driver, hardware, cable. That is exactly the order of a bottom-up troubleshooting method.

## Slide 6: Ethernet standards at a glance

[~4 min] Standards are published by IEEE 802.3. The first part is speed, then BASE meaning baseband signalling, then the medium. Walk the rows: 10BASE-T is the historical 10 Mbps. 100BASE-TX is Fast Ethernet on two pairs. 1000BASE-T gives gigabit on all four pairs of Cat5e or better. 2.5G and 5GBASE-T (802.3bz) let existing cable carry more, which suits Wi-Fi 6 access points. 10GBASE-T runs on Cat6a to 100 m. 1000BASE-SX and 10GBASE-SR are multimode fibre; 10GBASE-LR is single-mode to 10 km. Distances are the standard's maximum; real links depend on cable quality.

## Slide 7: Decode a name: 10GBASE-SR

[~2 min] Three parts, read left to right. 10G is the speed: 10 gigabits per second. BASE means baseband: the signal uses the whole channel. SR is the medium and reach: Short Reach over multimode fibre. T means twisted pair, SX short-wavelength fibre, LR long reach over single-mode, ER extended reach. Give them a couple to decode: 1000BASE-T (1 Gbps twisted pair), 10GBASE-LR (10 Gbps long reach).

## Slide 8: Auto-negotiation: two ends agree

[~3 min] When a copper cable is connected, both ends advertise what they can do: speeds and duplex modes. They pick the highest common mode, in priority order: fastest speed first, and full-duplex ahead of half. This is why plugging a 1 Gbps PC into a 1 Gbps port just works. Gigabit and above requires auto-negotiation on copper. Auto-negotiation can fail if one side is hard-coded: the other side then falls back to the speed it can detect but assumes half duplex. That is the origin of duplex mismatch, next slide.

## Slide 9: Duplex mismatch: the silent slowdown

[~3 min] One end is fixed at 100 full, the other is on auto. The auto end cannot see the other side's negotiation, so it detects 100 Mbps but falls back to half-duplex. Now one end sends whenever it likes while the other waits its turn, and collisions appear that the full-duplex side does not expect. Result: the link is up, pings work, but file copies crawl and error counters climb: late collisions on the half side, CRC and runt errors on the full side. The fix is to make both ends match, preferably both auto. Cheap to prevent, annoying to find.

## Slide 10: Reading interface lights and status

[~2 min] LEDs vary by vendor, so confirm in the product manual, but the pattern is similar. Steady link light: connected. Blinking: traffic. Different colours or a second LED often show speed: for example green for 1 Gbps and amber for 100 Mbps. No light: no link. Remember software status matters too: a cable can be connected but the port administratively shut down.

## Slide 11: Interfaces in our reference network

[~3 min] Every device in this diagram has at least one interface. PCs and servers have NICs facing access switches. Switches have many ports: access ports for endpoints, uplink ports towards distribution. Firewalls have interfaces labelled by role: inside, outside, and possibly a management port. Each interface has a speed and duplex that must agree with its neighbour. Typical numbers shown here are design choices rather than facts from the diagram.

## Slide 12: Beyond one physical NIC

[~3 min] Real servers rarely rely on one NIC. NIC teaming or bonding combines several physical ports for redundancy and sometimes extra bandwidth. A virtual NIC is software inside a virtual machine, connected to a virtual switch on the host. Management ports (out-of-band) let you reach a device even if its main network is down. When troubleshooting a VM, remember there is a physical NIC underneath. Detail on link aggregation comes in Topic 3.

## Slide 13: Common NIC and port problems

[~2 min] Typical interface-level faults. Disabled adapter is the most embarrassing and the most common. Wrong driver after an update. Speed stuck at 100 Mbps because of a bad cable. Duplex mismatch as covered. Port shut down or err-disabled by the switch. For each, the first move is to look at the status before changing anything.

## Slide 14: Commands to check an interface

[~3 min] Live demo candidates. On Windows: Get-NetAdapter shows status and link speed; Get-NetAdapterStatistics shows packet counters; ipconfig /all shows MAC address and IP settings. On a Cisco switch, show interfaces status gives a one-line view per port, and show interfaces gives full detail with counters. On Linux, ip link and ethtool give similar information. Encourage everyone to run these on their own laptop after the session.

## Slide 15: Session 2 in five lines

[~1 min] Recap and questions.

## Slide 16: Quick check: can you answer these?

ANSWERS:
1) Port, MAC and PHY electronics, MAC address, and a driver.
2) 10 Gbps over twisted-pair copper (needs Cat6a for 100 m).
3) The best speed and duplex both ends support.
4) Late collisions, CRC errors, slow transfers while the link stays up.
5) show interfaces status (or show interfaces).

## Slide 17: Next: Session 3, Copper Cabling

[~30 s] Hand over to Session 3: copper cabling, the most common medium plugged into these ports.
