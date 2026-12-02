# Topic 1: Networking Fundamentals

**Saturday 1 of 10** · 7 presenters · ~30 minutes each · learning level: foundation (no prior knowledge assumed)

Topic 1 builds a shared mental model: what a network is, how networks are classified, the devices and media they use, the layered models, addressing, protocols and performance, and finally one conversation traced end to end on our common reference network.

## Session plan

| # | Session (click to open the PPT) | Focus | Slides | Presenter |
|---|---|---|---|---|
| 1 | [What Is a Network?](Presentations/01_What-Is-a-Network.pptx) | Purpose, building blocks, client/server, packets | 17 | ______ |
| 2 | [Network Types & Topologies](Presentations/02_Network-Types-and-Topologies.pptx) | LAN/WAN, Internet/intranet, physical and three-tier topologies | 15 | ______ |
| 3 | [Network Devices & Media](Presentations/03_Network-Devices-and-Media.pptx) | Switch, router, firewall, AP; copper, fibre, wireless | 15 | ______ |
| 4 | [Network Models: OSI & TCP/IP](Presentations/04_Network-Models-OSI-and-TCPIP.pptx) | OSI and TCP/IP, encapsulation, layered troubleshooting | 16 | ______ |
| 5 | [Addressing Fundamentals](Presentations/05_Addressing-Fundamentals.pptx) | MAC, IP, mask, gateway, ports, names | 17 | ______ |
| 6 | [Protocols, Services & Performance](Presentations/06_Protocols-Services-and-Performance.pptx) | Standards, key protocols, bandwidth, latency, availability | 17 | ______ |
| 7 | [Fundamentals in Action](Presentations/07_Fundamentals-in-Action.pptx) | End-to-end flow, toolbox, troubleshooting method, labs 1-2 | 16 | ______ |

Fill in the presenter names in the last column when the allocation is confirmed.

## Suggested agenda for the Saturday (4 h 50 min)

| Activity | Time |
|---|---|
| Introduction and learning objectives | 10 min |
| Seven presenter sessions (about 30 min each) | 210 min |
| Common practical demonstration (see [Practical-Labs](../Practical-Labs/)) | 45 min |
| Breaks and transitions | 15 min |
| Questions, recap and feedback | 10 min |
| **Total** | **290 min** |

## How every session is structured

Each deck follows the same sequence so the programme feels like one continuous course:

1. Title, Topic 1 roadmap (with a "you are here" marker) and learning objectives
2. **What is it, why does it exist, how does it work** (labelled with a small tag above each slide title)
3. **Where it is used** in the common reference network
4. **What can go wrong** and **how to verify**
5. Key takeaways, a five-question knowledge check, and a hand-over to the next presenter

This follows the seven questions in the Plan of Action (what, why, how, depends on, where used, what goes wrong, how to verify).

## Folder contents

| Folder / file | Purpose |
|---|---|
| `Presentations/` | The seven PPTX decks (16:9, speaker notes included) |
| `Speaker-Notes/` | Same notes as Markdown, readable on GitHub |
| `Knowledge-Check.md` | Questions and answer key for all seven sessions |

## Slide flow per session

### Session 1: What Is a Network?
File: `Presentations/01_What-Is-a-Network.pptx` · [Speaker notes](Speaker-Notes/01_What-Is-a-Network.md)
What is a computer network? → Why do networks exist? → The four building blocks of every network → How a message crosses a network → Roles: client-server vs peer-to-peer → Moving data: circuit vs packet switching → Eight terms you will hear every day → Meet our reference network → Ten Saturdays, one connected story → Failures at the most basic level → First five checks: is it really the network? → Session 1 in five lines → Quick check: can you answer these?

### Session 2: Network Types & Topologies
File: `Presentations/02_Network-Types-and-Topologies.pptx` · [Speaker notes](Speaker-Notes/02_Network-Types-and-Topologies.md)
Classifying networks by size and scope → Network types side by side → Internet, intranet and extranet → Physical topologies at a glance → Hierarchical (three-tier) design → How separate LANs become a WAN → Our reference network, classified → What goes wrong, by design shape → Scope the fault: how big is the problem? → Session 2 in five lines → Quick check: can you answer these?

### Session 3: Network Devices & Media
File: `Presentations/03_Network-Devices-and-Media.pptx` · [Speaker notes](Speaker-Notes/03_Network-Devices-and-Media.md)
Meet the device families → From hub to switch: why hubs disappeared → Switch vs router at a high level → Anatomy of an end device → Transmission media at a glance → Where each device sits in our network → A packet's trip through the devices → Device and media failures → Physical checks first → Session 3 in five lines → Quick check: can you answer these?

### Session 4: Network Models: OSI & TCP/IP
File: `Presentations/04_Network-Models-OSI-and-TCPIP.pptx` · [Speaker notes](Speaker-Notes/04_Network-Models-OSI-and-TCPIP.md)
Why do we need a model? → The OSI model: seven layers → TCP/IP: the model the Internet uses → Encapsulation: wrapping data layer by layer → How layers talk: peer to peer → Common protocols by layer → Which device works at which layer → One web request, layer by layer → Symptoms by layer → Three ways to troubleshoot with layers → Session 4 in five lines → Quick check: can you answer these?

### Session 5: Addressing Fundamentals
File: `Presentations/05_Addressing-Fundamentals.pptx` · [Speaker notes](Speaker-Notes/05_Addressing-Fundamentals.md)
Four questions, four identifiers → MAC address: the hardware identity → IPv4 address: where the device sits → Mask and gateway: local or remote? → Public, private and special IPv4 ranges → Unicast, multicast and broadcast → Ports and names: which app, and by what name? → Our reference addressing plan → The identifiers working together → Addressing problems and their symptoms → Commands that show the identifiers → Session 5 in five lines → Quick check: can you answer these?

### Session 6: Protocols, Services & Performance
File: `Presentations/06_Protocols-Services-and-Performance.pptx` · [Speaker notes](Speaker-Notes/06_Protocols-Services-and-Performance.md)
What is a protocol? → Who writes the rules? Standards bodies → Core protocols you will meet daily → TCP vs UDP: two delivery styles → The performance vocabulary → What does latency look like? → Bits vs bytes: moving a 1 GB file → Availability: what the nines mean → Protocols along our reference path → Performance symptoms and likely causes → Reading a ping result → Session 6 in five lines → Quick check: can you answer these?

### Session 7: Fundamentals in Action
File: `Presentations/07_Fundamentals-in-Action.pptx` · [Speaker notes](Speaker-Notes/07_Fundamentals-in-Action.md)
A user at Office A reaches a server at Office B → Eight steps from the practical demonstration → The journey: what changes and what stays the same → The basic toolbox → Reading a traceroute (tracert) → A troubleshooting method in seven steps → Worked example: isolating a fault step by step → Controlled-fault exercises for the demo → Labs 1 and 2: Packet Tracer → Topic 1 on one page → Session 7 in five lines → Final check: Topic 1 in five questions


## Topic overlap agreed in these decks

| Concept | Introduced in | Expanded later |
|---|---|---|
| MAC addressing | Session 5 | Topic 3 (MAC learning, frame forwarding) |
| IP addressing | Session 5 | Topic 4 (subnetting, routing tables) |
| TCP and UDP | Session 6 (overview) | Topic 5 (sessions, ports, handshake) |
| Switches and routers | Session 3 (high level) | Topics 3 and 4 |
| DHCP, DNS, NAT | Sessions 5-6 (what they do) | Topic 6 |
| Firewall and VPN | Sessions 3 and 7 (role in path) | Topic 7 and Topic 10 |

## Notes for reviewers

- Example addresses used in the demo: PC `10.10.10.25` (VLAN 10, gateway `10.10.10.1`) and server `app-b01` `10.20.20.50`. The reference diagram has no server VLAN at Office B, so the training scenario **assumes the application server sits in Office B VLAN 20 (Operations)**. Confirm this with the reference architecture owner or add a Servers VLAN at Office B.
- Latency, speed and reach figures are typical values for teaching, not guarantees.
- Fonts are Calibri; the theme colours are embedded in each PPTX, so one change in the slide master restyles a whole deck.
