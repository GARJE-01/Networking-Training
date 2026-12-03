# Session 2: MAC Addresses & ARP

Speaker notes exported from the presentation. Timings in square brackets are indicative (the session is ~30 minutes).

## Slide 1: MAC Addresses & ARP

[~1 min] Session 1 showed that every frame carries two MAC addresses. Today: what a MAC address is, the three kinds of destination (unicast, broadcast, multicast), and ARP, the protocol that finds the MAC address belonging to an IP address on the same network.

## Slide 2: Topic 3 roadmap: seven sessions, one story

[~1 min] Show where this session sits. Each presenter builds on the previous one, from the first session to the final end-to-end session on our reference network. Session 2 is highlighted.

## Slide 3: By the end of this session you can…

[~1 min] Read the objectives aloud. Point at the right-hand panel: it shows what you are assuming the audience already knows and where the topic is taken further, so nobody feels the session is isolated.

## Slide 4: Anatomy of a MAC address

[~4 min] A MAC address is 48 bits, written as 12 hexadecimal digits, for example 00:1A:2B:3C:4D:5E (also seen as 00-1A-2B-3C-4D-5E or 001A.2B3C.4D5E on Cisco). The first 24 bits are the OUI, the organisationally unique identifier, assigned to the manufacturer: you can look it up to find the vendor of an unknown device. The last 24 bits are assigned by the vendor to make each NIC unique. Two special bits live in the first byte: the lowest bit says unicast (0) or multicast (1); the next bit says globally unique (0) or locally administered (1). Virtual machines and phones with private Wi-Fi addresses often use locally administered MACs.

## Slide 5: Unicast, broadcast and multicast

[~3 min] Every frame's destination is one of three kinds. Unicast: one specific device; the destination is that device's MAC. Broadcast: every device on the local network; the destination is all F: FF:FF:FF:FF:FF:FF. Used by ARP and DHCP discovery. Multicast: a group of interested devices; the first byte's lowest bit is 1, for example 01:00:5E for IPv4 multicast. A switch floods broadcasts out of every port in the VLAN, so too many broadcasts hurt performance, which is why we segment with VLANs in Session 4.

## Slide 6: Layer 2 versus Layer 3 addresses

[~3 min] Compare the two addressing systems side by side. MAC addresses identify a NIC and are used for delivery on one link; they are flat, with no location information, so they cannot be used to route across the world. IP addresses identify a host's place in the network hierarchy and are used for end-to-end delivery. A frame carries both: the IP says where the packet finally goes, the MAC says who gets it on this hop. The question that ARP answers: 'I know the IP address of the next hop; what is its MAC?'

## Slide 7: ARP: finding the MAC for an IP address

[~4 min] Scenario: PC 10.10.10.25 wants to talk to 10.10.10.1, its gateway, and does not know the gateway's MAC. It checks its ARP cache: nothing. So it sends an ARP request as a broadcast: 'Who has 10.10.10.1? Tell 10.10.10.25.' Every device in the VLAN receives it, but only the owner of 10.10.10.1 answers, with a unicast ARP reply: '10.10.10.1 is at this MAC.' The PC stores the pair in its ARP cache for a few minutes, then sends the real frame. ARP is not an IP packet: it uses EtherType 0x0806. ARP only works inside one subnet.

## Slide 8: The ARP cache

[~3 min] Every host and router keeps an ARP table of recent IP-to-MAC mappings, which avoids asking again for each frame. Entries age out after a few minutes (for example 2 minutes on Windows after last use, 4 hours on Cisco routers). Dynamic entries are learned automatically; static entries are configured by hand. Run arp -a on your own laptop now and find the gateway: you will see its MAC address. Note that the table is on every Layer 3 device, not on a pure Layer 2 switch, which keeps a different table, the MAC address table, covered in Session 3.

## Slide 9: Related ARP behaviours

[~3 min] Three variations. Gratuitous ARP: a device announces its own IP and MAC without being asked, to update others after a failover or to detect a duplicate IP address. Proxy ARP: a router answers an ARP request on behalf of a remote host; rarely needed and often turned off. ARP spoofing: an attacker sends false ARP replies to redirect traffic; defences such as Dynamic ARP Inspection on switches are covered in Topic 7. Mention these so people recognise the names.

## Slide 10: ARP in our reference network

[~3 min] Take PC 10.10.10.25 sending to server app-b01 at 10.20.20.50. The PC applies its subnet mask, sees that the destination is not on its own subnet, and decides to send to its default gateway 10.10.10.1. It sends an ARP request for 10.10.10.1 inside VLAN 10 at Office A and gets the gateway's MAC. It never ARPs for 10.20.20.50: that device is in another network at another site. Later hops do their own ARP for their next hop, for example on the link towards the firewall.

## Slide 11: ARP and MAC problems

[~3 min] Typical symptoms. Incomplete ARP entry: the device asked but nobody answered: the target is down, in a different VLAN, or the link is broken. Duplicate IP: two devices claim the same address; the ARP entry flips between two MACs and connectivity is intermittent; Windows shows an 'IP address conflict' warning. Stale entry: a device's NIC was replaced, so its MAC changed, but others still have the old one for a few minutes; clearing the cache fixes it. Wrong VLAN: the ARP request never reaches the target because it is in a different broadcast domain.

## Slide 12: Commands for MAC and ARP

[~3 min] Live demo. ipconfig /all shows your adapter's MAC (Physical Address) and gateway. arp -a lists the ARP cache. ping the gateway first, then arp -a: the entry appears. arp -d * clears the cache (needs admin). In Wireshark, filter on arp to watch requests and replies, and note the broadcast destination. On a Cisco device, show ip arp lists the ARP table; show interfaces shows the interface's MAC (burned-in address).

## Slide 13: Session 2 in five lines

[~1 min] Recap and questions.

## Slide 14: Quick check: can you answer these?

ANSWERS:
1) 48 bits (12 hex digits).
2) The OUI: it identifies the manufacturer.
3) FF:FF:FF:FF:FF:FF.
4) A broadcast ARP request asking who has the IP address, answered by a unicast ARP reply with the MAC.
5) The default gateway, because the destination is on another subnet.

## Slide 15: Next: Session 3, How Switches Forward Frames

[~30 s] Hand over to Session 3: how a switch uses these MAC addresses to learn, flood and forward frames.
