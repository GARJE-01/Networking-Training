# Session 4: Network Models: OSI & TCP/IP

Speaker notes exported from the presentation. Timings in square brackets are indicative (the session is ~30 minutes).

## Slide 1: Network Models: OSI & TCP/IP

[~1 min] Sessions 1-3 gave us networks, shapes and devices. Today's models give us the shared language: when someone says 'that's a Layer 2 problem' everyone in the room knows where to look. Keep it practical: we are learning the layers to troubleshoot, not to memorise a textbook.

## Slide 2: Topic 1 roadmap: seven sessions, one story

[~1 min] Show where this session sits. Each presenter builds on the previous one: what a network is → how networks are classified → devices and media → layered models → addressing → protocols and performance → everything together on our reference network. Session 4 is highlighted.

## Slide 3: By the end of this session you can…

[~1 min] Read the objectives aloud. Point at the right-hand panel: it shows what you are assuming the audience already knows and where the topic is taken further, so nobody feels the session is isolated.

## Slide 4: Why do we need a model?

[~2 min] Networking is too big to reason about as one blob. A layered model splits it into small jobs. Each layer only talks to the layer above and below and to its peer on the other side. Three benefits: a common language for engineers and vendors, a way to divide a problem so you can fix one layer without touching the rest, and interoperability, because products from different vendors follow the same rules. Analogy: shipping a parcel has an order, packing, courier, trucks and roads: each has its own job.

## Slide 5: The OSI model: seven layers

[~5 min] This is the main reference slide. Read it bottom-up: Physical moves bits, Data Link delivers frames locally by MAC, Network routes packets by IP, Transport provides end-to-end delivery with ports (TCP and UDP). Layers 5-7 are the application side: session, presentation and application; in practice many tools just say 'Layer 7' for anything the user sees. The PDU column is the name of the data unit at each layer. Mnemonic from layer 7 down: All People Seem To Need Data Processing.

## Slide 6: TCP/IP: the model the Internet uses

[~3 min] OSI is the teaching and troubleshooting model; TCP/IP is the model the Internet actually runs on. It merges the top three OSI layers into one Application layer, keeps Transport, calls Layer 3 the Internet layer, and merges the bottom two into Network Access (link). Many textbooks also show a five-layer hybrid that splits Network Access into Data Link and Physical. You will hear both vocabularies, so be comfortable translating between them.

## Slide 7: Encapsulation: wrapping data layer by layer

[~4 min] When an application sends data, each layer adds its own header, like putting a letter in an envelope, then in a box, then in a crate. Transport adds a TCP header and the data becomes a segment. Network adds an IP header: a packet. Data Link adds an Ethernet header and a trailer (FCS): a frame. Physical turns the frame into bits. The staircase shape makes the point: the frame is the biggest wrapper. At the receiver the process reverses (decapsulation): each layer strips its own header and passes the contents up.

## Slide 8: How layers talk: peer to peer

[~3 min] Each layer behaves as if it talks directly to the same layer on the other side (the dashed lines), but in reality data travels down the sender's stack, across the physical medium and up the receiver's stack. So the sender's Transport layer 'talks' to the receiver's Transport layer using TCP and ports, the Network layer uses IP addresses, and the Data Link layer uses MAC addresses hop by hop. Only the Physical layer actually touches the wire. This is exactly why you can test one layer at a time.

## Slide 9: Common protocols by layer

[~2 min] A quick map so later sessions feel familiar. At the top: the protocols users and applications use (HTTP/HTTPS, DNS, DHCP, SSH, SNMP). Transport: TCP and UDP. Network: IP, ICMP (the protocol behind ping) and IPsec for our VPN. ARP sits between Layers 2 and 3. Data Link: Ethernet, Wi-Fi, VLAN tagging, spanning tree. Physical: copper, fibre, radio. We will study each in its own topic.

## Slide 10: Which device works at which layer

[~3 min] This ties Session 3's devices to today's layers. A cable or hub only moves bits (Layer 1). A switch reads the destination MAC (Layer 2). A router or Layer 3 switch reads the destination IP (Layer 3). A firewall looks at IP and ports (Layer 3-4) and often the application too (up to Layer 7). An access point bridges Wi-Fi to the wired network at Layers 1-2. End devices implement every layer. In our network the Layer 3 switches and firewalls are the ones that route.

## Slide 11: One web request, layer by layer

[~3 min] Follow the training scenario downwards. The user types the server name in a browser: Application layer, HTTPS. Transport adds TCP and destination port 443. Network adds the IP header: source 10.10.10.25 to destination 10.20.20.50 (example addresses from our plan). Data Link wraps it in an Ethernet frame addressed to the default gateway's MAC. Physical sends bits. Key insight in the callout: at every routed hop the frame is rebuilt with new MAC addresses, but the IP addresses stay the same end to end.

## Slide 12: Symptoms by layer

[~2 min] Teach the NOC reflex: translate a symptom into a layer. No link light is Layer 1. Link up but no local communication, or the wrong VLAN, is Layer 2. No IP or cannot leave the subnet is Layer 3. Ping works but the application does not connect is usually Layer 4: a blocked port or a service not listening. Errors in the application itself, bad credentials or a wrong DNS record, are Layer 7.

## Slide 13: Three ways to troubleshoot with layers

[~3 min] Pick the approach that fits the symptom. Bottom-up starts at the cable and is best when nothing works. Top-down starts at the application and is best when only one application fails. Divide and conquer starts in the middle, usually with a ping (Layer 3): if it works, the problem is above; if it fails, it is below. The note strip lists one tool per layer, which Session 7 demonstrates live.

## Slide 14: Session 4 in five lines

[~1 min] Recap and questions.

## Slide 15: Quick check: can you answer these?

ANSWERS:
1) Physical, Data Link, Network, Transport.
2) Layer 4 segment, Layer 3 packet, Layer 2 frame.
3) Each layer wraps the data from the layer above with its own header (and trailer at Layer 2) before passing it down.
4) OSI layers 5, 6 and 7.
5) Layers 1-3 are probably fine; look at Layer 4 and above: a blocked port or firewall rule, or a service that is not listening.

## Slide 16: Next: Session 5, Addressing Fundamentals

[~30 s] Hand over to Session 5. We have the layers; now we look at the addresses used at each of them: MAC, IP, ports and names.
