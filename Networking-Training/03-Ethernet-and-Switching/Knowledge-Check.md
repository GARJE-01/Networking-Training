# Topic 3 – Knowledge Check and Answer Key

Each session ends with a five-question check. Presenters read the questions aloud; the answers below are for the presenter and reviewers.


## Session 1: Layer 2 and the Ethernet Frame

**Q1. Name the three fields in the Ethernet header.**  
_Answer:_ Destination MAC, source MAC and Type (EtherType); 14 bytes.

**Q2. Which field detects bit errors?**  
_Answer:_ The FCS.

**Q3. What is the standard MTU?**  
_Answer:_ 1500 bytes.

**Q4. Which EtherType value means IPv4?**  
_Answer:_ 0x0800.

**Q5. What changes at each hop, and what stays the same?**  
_Answer:_ MAC addresses change at every hop; IP addresses stay the same end to end.


## Session 2: MAC Addresses & ARP

**Q1. How long is a MAC address?**  
_Answer:_ 48 bits (12 hex digits).

**Q2. What does the first half of a MAC address identify?**  
_Answer:_ The OUI: it identifies the manufacturer.

**Q3. What is the Ethernet broadcast address?**  
_Answer:_ FF:FF:FF:FF:FF:FF.

**Q4. Describe the two ARP messages.**  
_Answer:_ A broadcast ARP request asking who has the IP address, answered by a unicast ARP reply with the MAC.

**Q5. A PC wants to reach a host on another subnet: whose MAC does it ARP for?**  
_Answer:_ The default gateway, because the destination is on another subnet.


## Session 3: How Switches Forward Frames

**Q1. What does a switch learn from an incoming frame?**  
_Answer:_ The source MAC address and the port the frame arrived on.

**Q2. What does a switch do with an unknown unicast destination?**  
_Answer:_ It floods the frame out of all other ports in the VLAN.

**Q3. How many collision domains does a switch port create?**  
_Answer:_ One collision domain per port (none with full-duplex).

**Q4. What separates broadcast domains?**  
_Answer:_ A router or a VLAN boundary.

**Q5. Which command shows which port a device is on?**  
_Answer:_ show mac address-table (optionally with address <mac>).


## Session 4: VLANs and Segmentation

**Q1. What is a VLAN?**  
_Answer:_ A logical broadcast domain that can span one or more switches.

**Q2. Name three reasons to use VLANs.**  
_Answer:_ Broadcast control, segmentation or security, flexibility and organisation (any three).

**Q3. Which two commands make a port an access port in VLAN 10?**  
_Answer:_ switchport mode access, then switchport access vlan 10.

**Q4. What is needed to pass traffic between two VLANs?**  
_Answer:_ A router or Layer 3 switch.

**Q5. A PC gets the wrong IP range: what is the first thing to check?**  
_Answer:_ The port is probably in the wrong VLAN (check show vlan brief).


## Session 5: Trunks and Link Aggregation

**Q1. How big is the 802.1Q tag?**  
_Answer:_ 4 bytes.

**Q2. How many bits make up the VLAN ID?**  
_Answer:_ 12 bits (1 to 4094).

**Q3. What is the native VLAN?**  
_Answer:_ The one VLAN whose frames are sent untagged on a trunk; both ends must match.

**Q4. Users of VLAN 30 on a remote switch have lost service, others are fine: what might be wrong?**  
_Answer:_ That VLAN is probably not in the allowed list (or does not exist) on the trunk or far switch.

**Q5. Which command verifies an EtherChannel bundle?**  
_Answer:_ show etherchannel summary (look for SU and P flags).


## Session 6: Loops and Spanning Tree

**Q1. Why does a Layer 2 loop never clear itself?**  
_Answer:_ Ethernet frames have no time-to-live, so they circulate forever, and broadcasts multiply into a storm.

**Q2. Which switch becomes the root bridge?**  
_Answer:_ The switch with the lowest bridge ID (priority, then MAC address).

**Q3. What state is a redundant link in during normal operation?**  
_Answer:_ Blocked (discarding or alternate): kept in reserve.

**Q4. Where should PortFast be enabled?**  
_Answer:_ Access ports facing end devices, with BPDU Guard; never on switch-to-switch links.

**Q5. Which command shows who the root bridge is?**  
_Answer:_ show spanning-tree (or show spanning-tree root).


## Session 7: Layer 2 Troubleshooting in Action

**Q1. What is the first thing to check in the Layer 2 method?**  
_Answer:_ The link: confirm the port is up with the right speed and duplex.

**Q2. Which command shows which VLAN a port is in?**  
_Answer:_ show vlan brief (or show interfaces status).

**Q3. One VLAN fails only across a trunk: which command do you run?**  
_Answer:_ show interfaces trunk (the VLAN is probably not in the allowed list).

**Q4. The whole site is slow with all lights flashing: what is likely?**  
_Answer:_ A Layer 2 loop causing a broadcast storm.

**Q5. What should an escalation include?**  
_Answer:_ What is affected, when it started, which layers you proved, your command outputs, and what you changed.
