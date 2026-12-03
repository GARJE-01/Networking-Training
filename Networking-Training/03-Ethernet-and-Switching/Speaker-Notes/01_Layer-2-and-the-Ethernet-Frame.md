# Session 1: Layer 2 and the Ethernet Frame

Speaker notes exported from the presentation. Timings in square brackets are indicative (the session is ~30 minutes).

## Slide 1: Layer 2 and the Ethernet Frame

[~1 min] Welcome to Topic 3. In Topic 2 we got signals onto a wire. Now we give those bits structure and addresses for the next hop. Today: what Layer 2 does, the anatomy of an Ethernet frame field by field, the size limits, how errors are detected, and how to see frames in practice.

## Slide 2: Topic 3 roadmap: seven sessions, one story

[~1 min] Show where this session sits. Each presenter builds on the previous one, from the first session to the final end-to-end session on our reference network. Session 1 is highlighted.

## Slide 3: By the end of this session you can…

[~1 min] Read the objectives aloud. Point at the right-hand panel: it shows what you are assuming the audience already knows and where the topic is taken further, so nobody feels the session is isolated.

## Slide 4: What does the data link layer do?

[~3 min] Layer 2 delivers data between devices that share the same link or local network. It wraps the packet from Layer 3 into a frame, adds hardware addresses (MAC) for the next hop only, adds a check value for errors, and controls access to the medium. Key point: Layer 2 addressing is local. The MAC addresses change at every hop, while IP addresses stay the same from end to end. Ask: if a PC in Office A talks to a server in Office B, how many Layer 2 hops are there? (Several: each link is its own Layer 2 conversation.)

## Slide 5: Encapsulation: the frame wraps the packet

[~3 min] Recall encapsulation from Topic 1. Application data gets a TCP or UDP header, becoming a segment. Layer 3 adds an IP header, making a packet. Layer 2 adds a frame header in front and a trailer, the FCS, at the end, making a frame. Layer 1 sends the frame as bits. The receiver removes each layer in reverse order. The frame is the unit a switch looks at: a switch reads the Layer 2 header only.

## Slide 6: Anatomy of an Ethernet frame

[~4 min] Walk the fields left to right. Preamble and start frame delimiter, 8 bytes: alternating bits that let the receiver synchronise its clock; the NIC strips them, so you will not see them in Wireshark. Destination MAC, 6 bytes: who the frame is for on this link. Source MAC, 6 bytes: who sent it. Type, 2 bytes: which protocol is inside, for example 0x0800 for IPv4. Payload, 46 to 1500 bytes: the packet, padded if smaller than 46. FCS, 4 bytes: a checksum over the frame. Header plus FCS is 18 bytes overhead; a VLAN tag adds 4 more, which we meet in Session 4.

## Slide 7: Frame fields and what each one does

[~3 min] Use this as a reference. Emphasise two fields: the destination MAC is what the switch uses to decide where to send the frame; the Type field tells the receiving device which protocol should process the payload. If the Type is unknown the frame is discarded. Ask: which field protects against bit errors? (FCS.)

## Slide 8: EtherType: what is inside the frame

[~2 min] The EtherType value tells the receiver what to do with the payload. 0x0800 IPv4 and 0x86DD IPv6 are packets. 0x0806 is ARP, which we cover in Session 2, and notably ARP is not an IP packet: it rides directly in a frame. 0x8100 means an 802.1Q VLAN tag follows, covered in Sessions 4 and 5. Memorising the first two or three is enough.

## Slide 9: Frame size limits

[~3 min] A standard Ethernet frame is between 64 and 1518 bytes, counting from destination MAC to FCS. Below 64 means a runt, usually from a collision or fault. The payload limit of 1500 bytes is the MTU, the maximum transmission unit. With a VLAN tag the maximum frame is 1522. Some data-centre and storage networks use jumbo frames of about 9000 bytes, but every device on the path must be configured the same; a single device with a smaller MTU causes drops or fragmentation. Default to 1500 unless there is a reason.

## Slide 10: The FCS: how errors are caught

[~3 min] Before sending, the sender runs the frame through a CRC-32 calculation and puts the 4-byte result in the FCS field. The receiver runs the same calculation over what it received and compares. If they match the frame is accepted; if not, the frame is discarded silently. Ethernet does not retransmit: recovery is the job of higher layers, such as TCP. Switches count these failures as CRC errors on the interface; as we saw in Topic 2, rising CRC counters point at cable, optic or duplex problems.

## Slide 11: Shared Ethernet vs switched Ethernet

[~3 min] Original Ethernet used a shared cable or hub: every device heard every frame and used CSMA/CD, listen before sending and back off after a collision, to share the wire. That is half-duplex. Today every device has its own link to a switch, and each link is full-duplex, so there are no collisions on a modern wired network. CSMA/CD is still in the standard but is idle. Wi-Fi uses a related idea, CSMA/CA. This is also why you should treat a collision counter on a wired switch port as a fault.

## Slide 12: Frames hop by hop in our network

[~3 min] Trace PC 10.10.10.25 in Office A sending to app-b01 10.20.20.50 in Office B. Frame 1 travels from the PC to its default gateway (the distribution or core switch's Layer 3 interface): source MAC is the PC, destination MAC is the gateway. The switch forwards it at Layer 2. The gateway removes the frame and routes the packet, building a new frame for the next hop, and so on, through the firewall and across the VPN. At each hop both MAC addresses change; the source IP 10.10.10.25 and destination IP 10.20.20.50 do not. Details of routing come in Topic 4.

## Slide 13: Frame-level problems

[~3 min] Link each symptom to a cause and a counter. CRC errors: damaged frames on a bad cable, bad optic, or duplex mismatch (Topic 2). Runts: too-short frames, from collisions or duplex mismatch. Giants: frames bigger than the maximum, a config mismatch such as jumbo on one side only. MTU mismatch: small packets work, large packets fail: classic when a VPN or tunnel reduces the usable MTU; ping works but file transfer stalls. Each is visible in interface counters or by testing with different packet sizes.

## Slide 14: Seeing frames and testing size

[~3 min] Demonstrate Wireshark live if possible: capture on the Ethernet interface, click a frame, expand 'Ethernet II' and show destination, source and type. Point out that the preamble and FCS are normally not shown because the NIC removes them. For MTU testing, ping with the Don't Fragment flag: on Windows ping -f -l 1472 gives a 1500-byte packet (1472 data + 28 header bytes). If it fails but a smaller size works, find the smaller MTU on the path.

## Slide 15: Session 1 in five lines

[~1 min] Recap and questions.

## Slide 16: Quick check: can you answer these?

ANSWERS:
1) Destination MAC, source MAC and Type (EtherType); 14 bytes.
2) The FCS.
3) 1500 bytes.
4) 0x0800.
5) MAC addresses change at every hop; IP addresses stay the same end to end.

## Slide 17: Next: Session 2, MAC Addresses & ARP

[~30 s] Hand over to Session 2: MAC addresses in detail, and ARP, the protocol that finds the MAC for a given IP.
