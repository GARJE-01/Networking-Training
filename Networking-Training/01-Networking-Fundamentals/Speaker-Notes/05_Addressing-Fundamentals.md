# Session 5: Addressing Fundamentals

Speaker notes exported from the presentation. Timings in square brackets are indicative (the session is ~30 minutes).

## Slide 1: Addressing Fundamentals

[~1 min] Every packet needs to know who it is for. Today we introduce the four identifiers used on every network: hostname, IP address, MAC address and port. This session is the introduction: MAC learning is in Topic 3, subnetting and routing in Topic 4, DNS and DHCP in Topic 6. We only need the idea and how to read them.

## Slide 2: Topic 1 roadmap: seven sessions, one story

[~1 min] Show where this session sits. Each presenter builds on the previous one: what a network is → how networks are classified → devices and media → layered models → addressing → protocols and performance → everything together on our reference network. Session 5 is highlighted.

## Slide 3: By the end of this session you can…

[~1 min] Read the objectives aloud. Point at the right-hand panel: it shows what you are assuming the audience already knows and where the topic is taken further, so nobody feels the session is isolated.

## Slide 4: Four questions, four identifiers

[~3 min] Use the parcel analogy again. The hostname is the person's name: easy for humans. The IP address is the postal address: it says where in the network. The MAC address is the serial number of one network card: it identifies the interface on the local link only. The port is the department or room inside the building: it tells the receiver which application should get the data. Each identifier works at a different layer, which is why a fault can sit in one and not the others.

## Slide 5: MAC address: the hardware identity

[~3 min] A MAC address is 48 bits, shown as six pairs of hex digits. The first half is the OUI, which identifies the manufacturer; the second half is assigned by the vendor to the individual card. It is only used inside one LAN: when a packet crosses a router the MAC addresses are replaced. All ones (FF:FF:FF:FF:FF:FF) is the broadcast address. Switches learn which MAC sits on which port: that is Topic 3. The example MAC here is made up.

## Slide 6: IPv4 address: where the device sits

[~4 min] An IPv4 address is 32 bits, written as four decimal numbers (octets) from 0 to 255. Computers see the binary underneath: 10 is 00001010 and 25 is 00011001. An address has two parts: the network portion (which network) and the host portion (which device). The subnet mask says where the split is: with /24 the first three octets are the network. Subnetting in detail is Topic 4. IPv6 exists because IPv4 addresses ran short; it uses 128 bits and is covered later.

## Slide 7: Mask and gateway: local or remote?

[~4 min] Before sending, a host asks one question: is the destination in my own subnet? It applies its subnet mask to its own address and to the destination. If they match, the destination is on the same network, so the host delivers directly (it needs the destination's MAC). If not, the host sends the packet to its default gateway, the router interface on its subnet. Example: PC 10.10.10.25 /24. To 10.10.10.40: same subnet, direct. To 10.20.20.50: different subnet, so via gateway 10.10.10.1 (example gateway address). If the gateway is wrong or missing, a host can talk locally but nowhere else.

## Slide 8: Public, private and special IPv4 ranges

[~3 min] Three private ranges (RFC 1918) are not routed on the Internet; organisations reuse them freely. Our reference network uses 10.10.x.x at Office A and 10.20.x.x at Office B. Two special ones to recognise on sight: 169.254.x.x means the device failed to get an address from DHCP and gave itself one (APIPA): a classic first clue. 127.0.0.1 is the loopback: the device talking to itself, useful to test the local stack. Everything else is public. NAT (Topic 6) lets private hosts reach the Internet.

## Slide 9: Unicast, multicast and broadcast

[~3 min] Three ways to address traffic. Unicast: one sender to one receiver: almost everything users do. Multicast: one sender to a chosen group, used for video streams and some routing protocol updates. Broadcast: one sender to every device in the same broadcast domain (VLAN): ARP requests and DHCP discovery. Routers do not forward broadcasts, which is one reason we divide networks into VLANs and subnets. Too many broadcasts slow a network down.

## Slide 10: Ports and names: which app, and by what name?

[~3 min] Once a packet reaches the right device, the port number selects the application. Well-known server ports: 80 for HTTP, 443 for HTTPS, 53 for DNS, 22 for SSH, 3389 for Remote Desktop, 67 and 68 for DHCP. The client uses a random high port for its side of the conversation. Names: people use names, networks use addresses, so DNS translates app-b01 into 10.20.20.50. If DNS is broken, ping by IP works but ping by name fails. Ports are Topic 5; DNS and DHCP are Topic 6.

## Slide 11: Our reference addressing plan

[~3 min] This is the addressing plan from the reference diagram. Each VLAN has its own /24 subnet. Office A uses 10.10.x.x, Office B uses 10.20.x.x. Note that the diagram shows no server VLAN at Office B, so for the training scenario we assume the application server app-b01 (10.20.20.50) lives in Office B's VLAN 20 (Operations). The example PC is 10.10.10.25 in VLAN 10 with gateway 10.10.10.1. These are examples for teaching; the architecture owner should confirm them before the labs.

## Slide 12: The identifiers working together

[~4 min] Follow the scenario one step at a time. 1) The user types app-b01; DNS turns it into 10.20.20.50. 2) The PC applies its mask: 10.20.20.50 is not in 10.10.10.0/24, so it must use the gateway. 3) It needs the gateway's MAC address, so it asks the LAN with an ARP broadcast: 'who has 10.10.10.1?' 4) It builds the frame: destination MAC is the gateway's, destination IP is the server. 5) The gateway forwards it onward and rewrites the MAC addresses at each hop. 6) At the server the TCP port 443 delivers it to the web service. Name, IP, MAC, port: each answers a different question.

## Slide 13: Addressing problems and their symptoms

[~2 min] Five classic addressing faults. A 169.254 address points at DHCP. A duplicate IP gives intermittent drops and a conflict warning. A wrong mask or gateway breaks only traffic that leaves the subnet. Wrong DNS breaks names but not IPs. A blocked or stopped service gives a refused or timed-out connection even though name and IP are fine.

## Slide 14: Commands that show the identifiers

[~3 min] These are the five commands the team will use daily. ipconfig /all shows the address, mask, gateway, DNS server, DHCP server and MAC. arp -a shows the IP-to-MAC cache; the gateway should appear after you ping it. nslookup tests name resolution on its own. Test-NetConnection with -Port tests a TCP port end to end; TcpTestSucceeded True means the port is reachable. Session 7 uses all of them live.

## Slide 15: Session 5 in five lines

[~1 min] Recap and questions.

## Slide 16: Quick check: can you answer these?

ANSWERS:
1) Hostname (who), IP (where), MAC (which interface), port (which application).
2) The first 24 bits identify the vendor (OUI).
3) Compare the destination with its own subnet using the mask: same network sends directly, otherwise it uses the default gateway.
4) DHCP failed; the PC assigned itself an APIPA address.
5) Pings by IP work but names do not: DNS (a wrong DNS server setting or DNS down).

## Slide 17: Next: Session 6, Protocols, Services & Performance

[~30 s] Hand over to Session 6. We know how devices are identified; next we cover the protocols and services that use these identifiers, and the vocabulary for how well a network performs.
