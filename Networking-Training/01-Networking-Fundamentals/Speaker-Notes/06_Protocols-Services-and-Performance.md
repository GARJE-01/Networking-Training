# Session 6: Protocols, Services & Performance

Speaker notes exported from the presentation. Timings in square brackets are indicative (the session is ~30 minutes).

## Slide 1: Protocols, Services & Performance

[~1 min] We have addresses and layers. Today we add two things: the protocols and services that actually run on a network, and the vocabulary for how well the network performs. By the end you should be able to read a ping result and talk about latency, loss and availability with confidence.

## Slide 2: Topic 1 roadmap: seven sessions, one story

[~1 min] Show where this session sits. Each presenter builds on the previous one: what a network is → how networks are classified → devices and media → layered models → addressing → protocols and performance → everything together on our reference network. Session 6 is highlighted.

## Slide 3: By the end of this session you can…

[~1 min] Read the objectives aloud. Point at the right-hand panel: it shows what you are assuming the audience already knows and where the topic is taken further, so nobody feels the session is isolated.

## Slide 4: What is a protocol?

[~2 min] A protocol is an agreed set of rules for communication. Use a phone call as the analogy: you agree on a language (format), you take turns and say hello (order), you ask 'can you repeat that?' when the line is bad (error handling) and you do not talk faster than the other person can listen (flow control). Network protocols define exactly the same four things.

## Slide 5: Who writes the rules? Standards bodies

[~2 min] Standards make multi-vendor networking possible. IEEE defines Ethernet and Wi-Fi (802.3, 802.11) and VLAN tagging (802.1Q). The IETF publishes Internet protocols as numbered RFCs: RFC 791 is IP and RFC 9293 is TCP. ISO/IEC defined the OSI model. ITU-T covers telecom and carrier standards such as fibre. TIA defines structured-cabling standards. When someone says 'it follows the standard', these are the bodies behind it.

## Slide 6: Core protocols you will meet daily

[~4 min] Treat this as the 'who's who'. ARP finds the MAC for an IP on the local LAN. DHCP hands out addresses. DNS turns names into IPs. ICMP carries error and test messages: ping and traceroute use it. TCP and UDP are the two transport protocols. HTTP and HTTPS carry web traffic and most application APIs. SSH is secure remote administration. SNMP, Syslog and NTP are the NOC's monitoring, logging and time protocols. Do not memorise: you will meet each one again in its own topic.

## Slide 7: TCP vs UDP: two delivery styles

[~3 min] A preview: Topic 5 goes deep. TCP is like a phone call: it sets up a connection first (the three-way handshake), acknowledges data, retransmits what is lost and keeps order. That reliability costs a little overhead. UDP is like posting a postcard: just send it, no setup, no guarantee. It is lighter and faster, which suits real-time traffic like voice and video, and short request-reply protocols like DNS. The application decides which one fits.

## Slide 8: The performance vocabulary

[~4 min] Use the motorway analogy. Bandwidth is the number of lanes: maximum capacity. Throughput is the traffic that really gets through, always lower than bandwidth. Latency is the journey time. Jitter is how much that journey time varies from car to car. Packet loss is cars that never arrive. Utilisation is how full the lanes are. Many 'slow network' complaints are really one of these six, and each has different causes.

## Slide 9: What does latency look like?

[~3 min] Typical round-trip times; real numbers vary by path and provider, so treat these as illustrative orders of magnitude. Same LAN is about a millisecond. Within a city, around ten. Across a country tens of milliseconds, across continents over a hundred, and a geostationary satellite adds about 600 because of the distance up and down. Physics sets a floor: light in fibre covers roughly 1,000 km in 5 ms one way, so no tuning can make Office A to a distant Office B faster than the distance allows.

## Slide 10: Bits vs bytes: moving a 1 GB file

[~3 min] A classic confusion: link speeds are in bits per second (Mbps, Gbps), file sizes in bytes (MB, GB), and one byte is eight bits. So 1 GB is 8,000 megabits. Divide by the link speed: 100 Mbps gives 80 seconds, 1 Gbps gives 8 seconds, 10 Gbps gives 0.8 seconds. These are ideal figures: real transfers are slower because of protocol overhead, sharing and latency. Ask the audience: what is the best case for copying 10 GB over our 100 Mbps VPN? (About 800 seconds, roughly 13 minutes.)

## Slide 11: Availability: what the nines mean

[~3 min] NOC teams live by availability. 99 percent sounds great but allows about 3.65 days of downtime a year. 99.9 percent, 'three nines', is about 8.8 hours. 'Four nines' is under an hour, and 'five nines' about 5 minutes: that level needs redundancy everywhere. This is why our design has paired core and distribution switches: removing single points of failure is how availability rises. Figures are per year (365.25 days).

## Slide 12: Protocols along our reference path

[~3 min] Follow the training scenario and name the protocols at each stage. At the endpoint: DHCP gave the address, DNS resolves the name, ARP finds the gateway. Across the LAN: Ethernet frames, VLAN tagging on trunks and spanning tree preventing loops. In the middle: IP routing and firewall policy. Between offices: IPsec, negotiated with IKE on UDP 500 or 4500. At the server: HTTPS over TCP 443. Alongside everything, the NOC watches with SNMP, Syslog and NTP for accurate time.

## Slide 13: Performance symptoms and likely causes

[~2 min] Map user complaints to the vocabulary. 'It is slow' might be high latency, low throughput or packet loss, and each has different causes. Packet loss is especially damaging because TCP retransmits and everything slows down. Jitter ruins voice and video even when average latency is fine. Intermittent drops often mean a flapping link or unstable power.

## Slide 14: Reading a ping result

[~4 min] Ping uses ICMP echo to test reachability and measure round-trip time. Walk the sample (illustrative): the name resolved to 10.20.20.50, so DNS works. 'time=28ms' is the round-trip latency. TTL=62 started at 64 and fell by one for each routed hop, so about two routed hops away. 'Request timed out' is one lost packet: 1 of 4 is 25 percent loss, which is serious. The spread between minimum and maximum hints at jitter. Remember a firewall can block ICMP, so a failed ping is a clue, not proof.

## Slide 15: Session 6 in five lines

[~1 min] Recap and questions.

## Slide 16: Quick check: can you answer these?

ANSWERS:
1) IEEE (802.3 Ethernet, 802.11 Wi-Fi).
2) TCP: connection set-up, reliable and ordered. UDP: connectionless, lightweight, no guarantee.
3) Bandwidth is the maximum capacity; throughput is the data actually delivered.
4) 1 GB = 8,000 megabits; 8,000 / 100 = 80 seconds in the ideal case.
5) 99.9% availability allows about 8.8 hours of downtime per year.

## Slide 17: Next: Session 7, Fundamentals in Action

[~30 s] Hand over to Session 7. We now have all the pieces: concepts, shapes, devices, layers, addresses, protocols and performance. The final presenter puts them together on our reference network.
