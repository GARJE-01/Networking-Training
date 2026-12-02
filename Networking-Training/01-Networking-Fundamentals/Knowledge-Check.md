# Topic 1 – Knowledge Check and Answer Key

Each session ends with a five-question check. Presenters read the questions aloud; the answers below are for the presenter and reviewers.


## Session 1: What Is a Network?

**Q1. What three ingredients does every network need?**  
_Answer:_ Devices, links (media) and rules (protocols).

**Q2. Give three reasons networks exist.**  
_Answer:_ Sharing resources, communication, central control/data, scalability, lower cost (any three).

**Q3. How does client-server differ from peer-to-peer?**  
_Answer:_ In client-server a dedicated server provides services to clients; in peer-to-peer every device is both client and server.

**Q4. Why do modern networks use packet switching?**  
_Answer:_ Packet switching shares links and re-routes around failures; circuit switching reserves a dedicated path.

**Q5. A PC has a link light but no connectivity. What do you check next?**  
_Answer:_ If the NIC and cable are fine, the next check is a valid IP address and default gateway (ipconfig).


## Session 2: Network Types & Topologies

**Q1. How does a LAN differ from a WAN?**  
_Answer:_ A LAN covers a building or floor owned by one organisation; a WAN spans cities or countries, usually over carrier links.

**Q2. Why is the star topology so common in LANs?**  
_Answer:_ Star: easy to manage, cheap and each device fails independently; the switch is the single point of failure.

**Q3. What is the difference between an intranet and an extranet?**  
_Answer:_ Intranet is private to the organisation; extranet gives controlled access to partners or vendors.

**Q4. Which network type is the VPN between our two offices?**  
_Answer:_ The IPsec VPN between the two firewalls is the WAN link.

**Q5. One floor has no network but others work. What is the scope?**  
_Answer:_ One floor down while another works: scope is one VLAN or access switch; check that switch, its uplinks and VLAN configuration.


## Session 3: Network Devices & Media

**Q1. Why did switches replace hubs?**  
_Answer:_ A switch sends frames only to the correct port (learned MACs) and gives full-duplex, collision-free links; a hub repeats to every port.

**Q2. What does a switch use to forward traffic, and a router?**  
_Answer:_ Switch: destination MAC, inside a network. Router: destination IP, between networks.

**Q3. Name three media and a good use for each.**  
_Answer:_ Copper for desktops and APs (to 100 m); multimode fibre inside buildings; single-mode fibre between buildings and sites; Wi-Fi for mobile devices.

**Q4. Which device sits at the edge for policy, NAT and VPN?**  
_Answer:_ The firewall (NAT, policy, VPN).

**Q5. A PC's link light is off. What are your first checks?**  
_Answer:_ Check LEDs and link state, swap the cable, check port status and error counters; also confirm the NIC is enabled.


## Session 4: Network Models: OSI & TCP/IP

**Q1. Name OSI layers 1 to 4, bottom up.**  
_Answer:_ Physical, Data Link, Network, Transport.

**Q2. What is the PDU at Layers 4, 3 and 2?**  
_Answer:_ Layer 4 segment, Layer 3 packet, Layer 2 frame.

**Q3. What does encapsulation mean?**  
_Answer:_ Each layer wraps the data from the layer above with its own header (and trailer at Layer 2) before passing it down.

**Q4. Which OSI layers does the TCP/IP Application layer cover?**  
_Answer:_ OSI layers 5, 6 and 7.

**Q5. Ping works but the application will not connect. Where do you look?**  
_Answer:_ Layers 1-3 are probably fine; look at Layer 4 and above: a blocked port or firewall rule, or a service that is not listening.


## Session 5: Addressing Fundamentals

**Q1. What does each identifier tell you: name, IP, MAC, port?**  
_Answer:_ Hostname (who), IP (where), MAC (which interface), port (which application).

**Q2. What does the first half of a MAC address identify?**  
_Answer:_ The first 24 bits identify the vendor (OUI).

**Q3. How does a host decide to use the default gateway?**  
_Answer:_ Compare the destination with its own subnet using the mask: same network sends directly, otherwise it uses the default gateway.

**Q4. A PC shows 169.254.12.7. What happened?**  
_Answer:_ DHCP failed; the PC assigned itself an APIPA address.

**Q5. Ping by IP works, ping by name fails. Which service is suspect?**  
_Answer:_ Pings by IP work but names do not: DNS (a wrong DNS server setting or DNS down).


## Session 6: Protocols, Services & Performance

**Q1. Which body defines Ethernet and Wi-Fi?**  
_Answer:_ IEEE (802.3 Ethernet, 802.11 Wi-Fi).

**Q2. Give one key difference between TCP and UDP.**  
_Answer:_ TCP: connection set-up, reliable and ordered. UDP: connectionless, lightweight, no guarantee.

**Q3. How do bandwidth and throughput differ?**  
_Answer:_ Bandwidth is the maximum capacity; throughput is the data actually delivered.

**Q4. Ideal time to copy 1 GB over a 100 Mbps link?**  
_Answer:_ 1 GB = 8,000 megabits; 8,000 / 100 = 80 seconds in the ideal case.

**Q5. How much downtime a year does 99.9% availability allow?**  
_Answer:_ 99.9% availability allows about 8.8 hours of downtime per year.


## Session 7: Fundamentals in Action

**Q1. Gateway ping works, server IP ping fails. Where do you look?**  
_Answer:_ Ping to the gateway works but the server IP fails: routing, firewall policy or the VPN between the offices (Layer 3).

**Q2. What stays the same and what changes at every routed hop?**  
_Answer:_ IP addresses stay the same end to end; MAC addresses and TTL change at every routed hop.

**Q3. Which command tests that TCP port 443 is reachable?**  
_Answer:_ Test-NetConnection app-b01 -Port 443.

**Q4. Name the first three steps of the troubleshooting method.**  
_Answer:_ Define the problem, gather facts, scope it (then hypothesise, test, fix and verify, document).

**Q5. Ping by IP works, by name fails. Which service is suspect?**  
_Answer:_ DNS (Layer 7 service): check the DNS server setting or the DNS server itself.
