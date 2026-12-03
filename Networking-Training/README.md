# Networking Training: Documentation and Shared Learning Repository

A structured, topic-by-topic learning programme for the NOC team. The goal is to move from identifying network symptoms to understanding the underlying mechanisms, isolating failure domains and troubleshooting in a structured way.

One topic is covered each Saturday. Every topic has seven presenters, each with their own presentation, and all presentations use the **same two-office, three-tier reference network** so the learning builds on one picture.

## Learning roadmap

| Saturday | Folder | Subject | Coverage | Status |
|---|---|---|---|---|
| 1 | [`01-Networking-Fundamentals`](01-Networking-Fundamentals/) | Networking Fundamentals | Networks, communication, basic terminology and network types. | Ready (7 PPTs) |
| 2 | [`02-Physical-Networking`](02-Physical-Networking/) | Physical Networking | NICs, Ethernet, copper, fibre, wireless and physical connectivity. | Ready (7 PPTs) |
| 3 | [`03-Ethernet-and-Switching`](03-Ethernet-and-Switching/) | Ethernet and Layer 2 | Frames, MAC addressing, switching, VLANs and loop prevention. | Ready (7 PPTs) |
| 4 | [`04-IP-Addressing-and-Routing`](04-IP-Addressing-and-Routing/) | IP Networking and Layer 3 | IPv4/IPv6, subnetting, gateways, routing and packet forwarding. | Planned |
| 5 | [`05-Transport-and-Application`](05-Transport-and-Application/) | Transport and Application | TCP, UDP, ports, DNS, HTTP/HTTPS and application communication. | Planned |
| 6 | [`06-Network-Services`](06-Network-Services/) | Network Services | DHCP, DNS, NAT/PAT and default gateway operation. | Planned |
| 7 | [`07-Network-Security`](07-Network-Security/) | Network Security | Firewalls, ACLs, segmentation, VPNs and access control. | Planned |
| 8 | [`08-Network-Troubleshooting`](08-Network-Troubleshooting/) | Network Operations and Troubleshooting | Monitoring, diagnostics, packet captures and troubleshooting methodology. | Planned |
| 9 | [`09-Network-Architecture`](09-Network-Architecture/) | Network Architecture | Enterprise LAN, campus, WAN and data centre designs. | Planned |
| 10 | [`10-WAN-Networking`](10-WAN-Networking/) | WAN and Site-to-Site Connectivity | Internet connectivity, site-to-site VPN, routing between offices and WAN fundamentals. | Planned |

## Repository layout

```
Networking-Training/
├── 01-Networking-Fundamentals/     Ready: 7 PPTs, speaker notes, knowledge check
├── 02-Physical-Networking/         Ready: 7 PPTs, speaker notes, knowledge check
├── 03-Ethernet-and-Switching/      Ready: 7 PPTs, speaker notes, knowledge check
├── 04-IP-Addressing-and-Routing/
├── 05-Transport-and-Application/
├── 06-Network-Services/
├── 07-Network-Security/
├── 08-Network-Troubleshooting/
├── 09-Network-Architecture/
├── 10-WAN-Networking/
├── Common-Reference-Architecture/  The shared topology and addressing plan
├── Practical-Labs/                 Hands-on lab guides
├── Packet-Captures/                Sample .pcap files (to be added)
├── Technical-References/           Standards and cheat sheets
└── Presentation-Templates/         Common slide format
```

## How to use this repository

1. Open the topic folder for the coming Saturday and read its `README.md`.
2. Each presenter opens their own deck in `Presentations/` and the matching file in `Speaker-Notes/`.
3. Everyone reviews [`Common-Reference-Architecture`](Common-Reference-Architecture/) before the session.
4. After the session, add questions, feedback, captures and lab files to the topic folder.

## Ownership

| Role | Responsibility |
|---|---|
| Programme coordinator | Schedule, presenters, communication, actions |
| Topic presenters | Prepare and deliver their allocated sessions |
| Technical reviewers | Accuracy, depth, dependencies and overlap |
| Reference architecture owner | Maintain the common topology and addressing |
| Practical lab owner(s) | Prepare, validate and document labs |
| Participants | Review material, do exercises, give feedback |

## Contribution conventions

- File names: `NN_Short-Title.pptx` (two-digit session number).
- Keep the common slide structure and theme (see `Presentation-Templates/`).
- Use the addresses in the reference architecture; do not invent new ones without updating that folder.
- Do not commit real customer data, credentials or production configurations.
