# Common Reference Architecture

Two sites, each with a traditional three-tier campus design (core, distribution, access), connected through their perimeter firewalls by a site-to-site IPsec VPN over the Internet. All sessions use this one scenario.

![Reference topology](Enterprise_3-Tier_Network_Topology.png)

## Layers (per site)

| Layer | Role |
|---|---|
| Core | High-speed backbone; Layer 3 routing where designed |
| Distribution | Aggregates access switches; policy; inter-VLAN routing |
| Access | End-device connectivity, VLAN assignment, PoE, Wi-Fi access points |
| Edge | Firewall: perimeter security, NAT, VPN |

## VLAN and IP addressing

| Site | VLAN | Purpose | Subnet |
|---|---|---|---|
| Office A (Head Office) | 10 | Administration (Users) | 10.10.10.0/24 |
| Office A (Head Office) | 20 | Engineering | 10.10.20.0/24 |
| Office A (Head Office) | 30 | Servers | 10.10.30.0/24 |
| Office A (Head Office) | 40 | Corporate Wi-Fi | 10.10.40.0/24 |
| Office A (Head Office) | 50 | Guest Wi-Fi (Internet only) | 10.10.50.0/24 |
| Office B (Branch) | 10 | Administration (Users) | 10.20.10.0/24 |
| Office B (Branch) | 20 | Operations | 10.20.20.0/24 |
| Office B (Branch) | 40 | Corporate Wi-Fi | 10.20.40.0/24 |

## Training scenario

A user in Office A accesses an application server in Office B using its hostname, demonstrating DNS, switching (VLANs), routing, security (firewall and VPN) and end-to-end communication.

## Example hosts used in the Topic 1 decks (assumptions)

| Host | Address | Note |
|---|---|---|
| PC (client) | 10.10.10.25/24, gateway 10.10.10.1 | Office A, VLAN 10 |
| `app-b01` (server) | 10.20.20.50/24 | **Assumed in Office B VLAN 20 (Operations)**: the diagram has no server VLAN at Office B |

**Open item for the reference architecture owner:** confirm the server location, or add a Servers VLAN (for example VLAN 30, 10.20.30.0/24) at Office B and update the decks and labs.
