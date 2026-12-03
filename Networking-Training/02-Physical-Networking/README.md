# Topic 2: Physical Networking

**Saturday 2 of 10** · 7 presenters · ~30 minutes each · builds on [Topic 1](../01-Networking-Fundamentals/)

Topic 2 goes to the very bottom of the stack: Layer 1. It covers how bits become signals, the interface that creates them, the three media (copper, fibre, wireless), the infrastructure that holds it together, and a practical method for physical troubleshooting.

## Session plan

| # | Session (click to open the PPT) | Focus | Slides | Presenter |
|---|---|---|---|---|
| 1 | [The Physical Layer Explained](Presentations/01_The-Physical-Layer-Explained.pptx) | Signals, media, duplex, impairments, standards | 15 | ______ |
| 2 | [NICs & Ethernet Interfaces](Presentations/02_NICs-and-Ethernet-Interfaces.pptx) | NIC anatomy, Ethernet standards, auto-negotiation, duplex | 17 | ______ |
| 3 | [Copper Cabling](Presentations/03_Copper-Cabling.pptx) | Categories, pinouts, 100 m rule, PoE, testing | 17 | ______ |
| 4 | [Fibre Optic Cabling](Presentations/04_Fibre-Optic-Cabling.pptx) | Single-mode, multimode, connectors, optics, link budget | 18 | ______ |
| 5 | [Wireless Fundamentals](Presentations/05_Wireless-Fundamentals.pptx) | Bands, channels, Wi-Fi generations, signal, APs | 17 | ______ |
| 6 | [Connectivity Hardware & Infrastructure](Presentations/06_Connectivity-Hardware-and-Infrastructure.pptx) | Structured cabling, racks, PoE budget, power, labels | 17 | ______ |
| 7 | [Physical Troubleshooting in Action](Presentations/07_Physical-Troubleshooting-in-Action.pptx) | Method, LEDs, counters, case files, labs, escalation | 17 | ______ |

Fill in the presenter names in the last column when the allocation is confirmed.

## Suggested agenda for the Saturday (4 h 50 min)

| Activity | Time |
|---|---|
| Recap of Topic 1 and objectives for today | 10 min |
| Seven presenter sessions (about 30 min each) | 210 min |
| Practical: Labs T2-1 and T2-2 (see [Practical-Labs](../Practical-Labs/)) | 45 min |
| Breaks and transitions | 15 min |
| Questions, recap and feedback | 10 min |
| **Total** | **290 min** |

## How every session is structured

Same sequence as Topic 1: title, Topic 2 roadmap with a "you are here" marker, objectives, core content (what / why / how), where it is used in the common reference network, what can go wrong, how to verify, key takeaways, a five-question knowledge check and a hand-over to the next presenter.

## Folder contents

| Folder / file | Purpose |
|---|---|
| `Presentations/` | The seven PPTX decks (16:9, speaker notes included) |
| `Speaker-Notes/` | Same notes as Markdown, readable on GitHub |
| `Knowledge-Check.md` | Questions and answer key for all seven sessions |

Related labs: [Lab T2-1](../Practical-Labs/Lab-T2-01-Cable-Types-and-Link-Lights.md) and [Lab T2-2](../Practical-Labs/Lab-T2-02-Speed-Duplex-and-Shutdown.md).

## Slide flow per session

### Session 1: The Physical Layer Explained
File: `Presentations/01_The-Physical-Layer-Explained.pptx` · [Speaker notes](Speaker-Notes/01_The-Physical-Layer-Explained.md)
What does the physical layer do? → From bits to signals → Simplex, half-duplex and full-duplex → What degrades a signal → Choosing a medium: the trade-offs → Who writes the physical standards → Physical links in our reference network → Physical-layer symptoms → Layer 1 check routine → Session 1 in five lines → Quick check: can you answer these?

### Session 2: NICs & Ethernet Interfaces
File: `Presentations/02_NICs-and-Ethernet-Interfaces.pptx` · [Speaker notes](Speaker-Notes/02_NICs-and-Ethernet-Interfaces.md)
What is a network interface card? → From application to cable → Ethernet standards at a glance → Decode a name: 10GBASE-SR → Auto-negotiation: two ends agree → Duplex mismatch: the silent slowdown → Reading interface lights and status → Interfaces in our reference network → Beyond one physical NIC → Common NIC and port problems → Commands to check an interface → Session 2 in five lines → Quick check: can you answer these?

### Session 3: Copper Cabling
File: `Presentations/03_Copper-Cabling.pptx` · [Speaker notes](Speaker-Notes/03_Copper-Cabling.md)
Inside a twisted pair cable → Cable categories → UTP or shielded? → T568B pinout → Straight-through, crossover and rollover → The 100 metre rule → Power over Ethernet (PoE) → Installing copper well → Copper in our reference network → Common copper faults → Testing a copper link → Session 3 in five lines → Quick check: can you answer these?

### Session 4: Fibre Optic Cabling
File: `Presentations/04_Fibre-Optic-Cabling.pptx` · [Speaker notes](Speaker-Notes/04_Fibre-Optic-Cabling.md)
How light travels in a fibre → Single-mode vs multimode → Fibre types and jacket colours → Fibre connectors → Transceivers: the optics in the port → Transmit goes to receive → Measuring light: dBm and dB → Worked link budget (illustrative) → Handling fibre safely and cleanly → Fibre in our reference network → Common fibre faults → Fibre test tools → Session 4 in five lines → Quick check: can you answer these?

### Session 5: Wireless Fundamentals
File: `Presentations/05_Wireless-Fundamentals.pptx` · [Speaker notes](Speaker-Notes/05_Wireless-Fundamentals.md)
Wired vs wireless → The three Wi-Fi bands → 2.4 GHz channels: why only 1, 6 and 11 → Wi-Fi generations → How a client joins Wi-Fi → Reading signal strength: RSSI → What affects Wi-Fi performance → Access point architectures → Wi-Fi in our reference network → Wi-Fi symptoms and first checks → Checking Wi-Fi from a laptop → Session 5 in five lines → Quick check: can you answer these?

### Session 6: Connectivity Hardware & Infrastructure
File: `Presentations/06_Connectivity-Hardware-and-Infrastructure.pptx` · [Speaker notes](Speaker-Notes/06_Connectivity-Hardware-and-Infrastructure.md)
Structured cabling: six subsystems → MDF and IDF: how a building is wired → Inside a 19-inch rack → Connectivity hardware → Switch port roles → Worked PoE budget (illustrative) → Power, cooling and protection → Labelling and documentation → Infrastructure in our reference network → Infrastructure problems → Physical site-check routine → Session 6 in five lines → Quick check: can you answer these?

### Session 7: Physical Troubleshooting in Action
File: `Presentations/07_Physical-Troubleshooting-in-Action.pptx` · [Speaker notes](Speaker-Notes/07_Physical-Troubleshooting-in-Action.md)
Scenario: a PC at Office A has no connectivity → A six-step Layer 1 method → The language of LEDs → Interface counters decoded → Reading show interfaces (illustrative) → Interface states → Four classic faults → Controlled-fault exercises → Topic 2 labs → When to escalate, and with what → What we covered in Topic 2 → Session 7 in five lines → Quick check: can you answer these?


## Topic overlap agreed in these decks

| Concept | Introduced in | Expanded later |
|---|---|---|
| Duplex and collisions | Session 1 (concept), Session 2 (mismatch) | Topic 3 (CSMA/CD history, switching) |
| Link aggregation, teaming | Session 2 (mention) | Topic 3 (LACP, EtherChannel) |
| PoE | Session 3 (standards), Session 6 (budget) | Topic 9 (design) |
| Wi-Fi VLAN mapping (SSID to VLAN) | Session 5 | Topic 3 (VLANs), Topic 7 (guest security) |
| Interface counters | Session 7 | Topic 8 (monitoring and troubleshooting) |

## Notes for reviewers

- The reference diagram does **not** specify cable or media types. Where the decks mention copper, fibre or speeds in our network, they are presented as typical design choices to confirm with the reference architecture owner.
- Distances, speeds, link-budget values, counters output and PoE figures are teaching values, labelled illustrative where they are examples. Check vendor datasheets for real designs.
- The sample `show interfaces` output in Session 7 is simplified and illustrative.
- Fonts are Calibri; theme colours are embedded in each PPTX.
