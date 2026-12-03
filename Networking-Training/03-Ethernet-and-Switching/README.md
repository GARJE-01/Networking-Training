# Topic 3: Ethernet and Switching

**Saturday 3 of 10** · 7 presenters · ~30 minutes each · builds on [Topic 2](../02-Physical-Networking/)

Topic 3 moves up to Layer 2: how data is framed, addressed with MAC addresses, forwarded by switches, segmented with VLANs, carried over trunks, protected from loops by Spanning Tree, and troubleshot.

## Session plan

| # | Session (click to open the PPT) | Focus | Slides | Presenter |
|---|---|---|---|---|
| 1 | [Layer 2 and the Ethernet Frame](Presentations/01_Layer-2-and-the-Ethernet-Frame.pptx) | Data link layer, frame fields, FCS, MTU | 17 | ______ |
| 2 | [MAC Addresses & ARP](Presentations/02_MAC-Addresses-and-ARP.pptx) | MAC format, unicast/broadcast/multicast, ARP | 15 | ______ |
| 3 | [How Switches Forward Frames](Presentations/03_How-Switches-Forward-Frames.pptx) | Learn, flood, forward, filter; MAC table; domains | 16 | ______ |
| 4 | [VLANs and Segmentation](Presentations/04_VLANs-and-Segmentation.pptx) | VLANs, access ports, VLAN plan, verification | 14 | ______ |
| 5 | [Trunks and Link Aggregation](Presentations/05_Trunks-and-Link-Aggregation.pptx) | 802.1Q, native VLAN, allowed list, LACP | 15 | ______ |
| 6 | [Loops and Spanning Tree](Presentations/06_Loops-and-Spanning-Tree.pptx) | Loops, STP/RSTP, root bridge, PortFast, BPDU Guard | 14 | ______ |
| 7 | [Layer 2 Troubleshooting in Action](Presentations/07_Layer-2-Troubleshooting-in-Action.pptx) | Method, output decoding, case files, labs, escalation | 15 | ______ |

Fill in the presenter names in the last column when the allocation is confirmed.

## Suggested agenda for the Saturday (4 h 50 min)

| Activity | Time |
|---|---|
| Recap of Topic 2 and objectives for today | 10 min |
| Seven presenter sessions (about 30 minutes each) | 210 min |
| Practical: Lab 03 and Lab 04 (see [Practical-Labs](../Practical-Labs/)) | 45 min |
| Breaks and transitions | 15 min |
| Questions, recap and feedback | 10 min |
| **Total** | **290 min** |

## How every session is structured

Same sequence as Topics 1 and 2: title, Topic 3 roadmap with a "you are here" marker, objectives, core content, where it is used in the common reference network, what can go wrong, how to verify, key takeaways, a five-question knowledge check and a hand-over to the next presenter.

## Folder contents

| Folder / file | Purpose |
|---|---|
| `Presentations/` | The seven PPTX decks (16:9, speaker notes included) |
| `Speaker-Notes/` | Same notes as Markdown, readable on GitHub |
| `Knowledge-Check.md` | Questions and answer key for all seven sessions |

Related labs: [Lab 03](../Practical-Labs/Lab-03-Configure-a-Switch.md) and [Lab 04](../Practical-Labs/Lab-04-Create-Multiple-VLANs.md).

## Slide flow per session

### Session 1: Layer 2 and the Ethernet Frame
File: `Presentations/01_Layer-2-and-the-Ethernet-Frame.pptx` · [Speaker notes](Speaker-Notes/01_Layer-2-and-the-Ethernet-Frame.md)
What does the data link layer do? → Encapsulation: the frame wraps the packet → Anatomy of an Ethernet frame → Frame fields and what each one does → EtherType: what is inside the frame → Frame size limits → The FCS: how errors are caught → Shared Ethernet vs switched Ethernet → Frames hop by hop in our network → Frame-level problems → Seeing frames and testing size → Session 1 in five lines → Quick check: can you answer these?

### Session 2: MAC Addresses & ARP
File: `Presentations/02_MAC-Addresses-and-ARP.pptx` · [Speaker notes](Speaker-Notes/02_MAC-Addresses-and-ARP.md)
Anatomy of a MAC address → Unicast, broadcast and multicast → Layer 2 versus Layer 3 addresses → ARP: finding the MAC for an IP address → The ARP cache → Related ARP behaviours → ARP in our reference network → ARP and MAC problems → Commands for MAC and ARP → Session 2 in five lines → Quick check: can you answer these?

### Session 3: How Switches Forward Frames
File: `Presentations/03_How-Switches-Forward-Frames.pptx` · [Speaker notes](Speaker-Notes/03_How-Switches-Forward-Frames.md)
Hub, bridge, switch: how we got here → The switch's four jobs → Worked example: learning in action → The MAC address table → Collision domain vs broadcast domain → Frame handling rules at a glance → Types of switches → Switches in our reference network → Switching problems → Switch commands for forwarding → Session 3 in five lines → Quick check: can you answer these?

### Session 4: VLANs and Segmentation
File: `Presentations/04_VLANs-and-Segmentation.pptx` · [Speaker notes](Speaker-Notes/04_VLANs-and-Segmentation.md)
One switch, several logical networks → Why we use VLANs → VLAN basics you need to know → Access ports: putting a device in a VLAN → VLAN plan in our reference network → VLANs in the network picture → Configuring and checking a VLAN (Cisco style) → VLAN problems and symptoms → Session 4 in five lines → Quick check: can you answer these?

### Session 5: Trunks and Link Aggregation
File: `Presentations/05_Trunks-and-Link-Aggregation.pptx` · [Speaker notes](Speaker-Notes/05_Trunks-and-Link-Aggregation.md)
Access port vs trunk port → The 802.1Q VLAN tag → A frame crossing a trunk → Trunk settings that must match → Configuring and checking a trunk (Cisco style) → Link aggregation: more than one cable → LACP modes and verification → Trunks and bundles in our reference network → Trunk and bundle problems → Session 5 in five lines → Quick check: can you answer these?

### Session 6: Loops and Spanning Tree
File: `Presentations/06_Loops-and-Spanning-Tree.pptx` · [Speaker notes](Speaker-Notes/06_Loops-and-Spanning-Tree.md)
Why a Layer 2 loop is so destructive → Spanning Tree Protocol in four decisions → STP result: a tree with one blocked link → Port roles, states and costs → Protecting the spanning tree → Configuring and checking STP (Cisco style) → STP in our reference network → STP problems and symptoms → Session 6 in five lines → Quick check: can you answer these?

### Session 7: Layer 2 Troubleshooting in Action
File: `Presentations/07_Layer-2-Troubleshooting-in-Action.pptx` · [Speaker notes](Speaker-Notes/07_Layer-2-Troubleshooting-in-Action.md)
Scenario: a PC in Office A cannot reach the gateway → A six-step Layer 2 method → Reading show vlan brief and the MAC table (illustrative) → Symptoms mapped to Layer 2 checks → Four classic Layer 2 faults → Controlled-fault exercises → Topic 3 labs → When to escalate, and with what → What we covered in Topic 3 → Session 7 in five lines → Quick check: can you answer these?


## Topic overlap agreed in these decks

| Concept | Introduced in | Expanded later |
|---|---|---|
| Frame, MAC address | Sessions 1-2 | Topic 5 (ports and sockets sit above this) |
| ARP | Session 2 | Topic 4 (gateways, routing), Topic 7 (ARP spoofing, DAI) |
| VLAN plan and subnets | Session 4 | Topic 4 (IP addressing, inter-VLAN routing) |
| Trunks, EtherChannel | Session 5 | Topic 9 (design and redundancy) |
| STP, BPDU Guard | Session 6 | Topic 7 (switch security), Topic 9 |
| Layer 2 method and counters | Session 7 | Topic 8 (troubleshooting) |

## Notes for reviewers

- The VLAN plan in Session 4 is taken from the reference diagram's addressing table. The Office B server VLAN is assumed to be VLAN 20 (Operations), as in Topic 1.
- Which links are single, trunk or port-channel is a design choice: the diagram does not specify it. The decks present these as typical and flag them for the architecture owner to confirm.
- Command syntax is Cisco IOS style; other vendors use different commands. Command output shown in Sessions 3 and 7 is simplified and illustrative.
- Fonts are Calibri; theme colours are embedded in each PPTX.
