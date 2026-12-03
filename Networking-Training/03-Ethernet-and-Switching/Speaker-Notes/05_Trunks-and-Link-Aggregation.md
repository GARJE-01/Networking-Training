# Session 5: Trunks and Link Aggregation

Speaker notes exported from the presentation. Timings in square brackets are indicative (the session is ~30 minutes).

## Slide 1: Trunks and Link Aggregation

[~1 min] VLANs rarely stay on one switch. Today: how a trunk link carries several VLANs between switches using 802.1Q tags, the native VLAN, allowed VLAN lists, and how several physical links can be bundled into one logical link with EtherChannel and LACP.

## Slide 2: Topic 3 roadmap: seven sessions, one story

[~1 min] Show where this session sits. Each presenter builds on the previous one, from the first session to the final end-to-end session on our reference network. Session 5 is highlighted.

## Slide 3: By the end of this session you can…

[~1 min] Read the objectives aloud. Point at the right-hand panel: it shows what you are assuming the audience already knows and where the topic is taken further, so nobody feels the session is isolated.

## Slide 4: Access port vs trunk port

[~3 min] An access port carries one VLAN and sends frames without tags: used towards PCs, printers and most devices. A trunk port carries several VLANs at once over a single link, and marks each frame with a VLAN tag so the other end knows which VLAN it belongs to. Trunks join switches to switches, switches to routers or firewalls, and switches to virtualisation hosts. Without trunks you would need one cable per VLAN between every pair of switches.

## Slide 5: The 802.1Q VLAN tag

[~4 min] IEEE 802.1Q inserts a 4-byte tag between the source MAC and the EtherType. The first 2 bytes, the TPID, are always 0x8100 and say 'a tag follows'. Then 3 bits of priority (PCP) used for quality of service, 1 bit DEI (drop eligible), and 12 bits for the VLAN ID, which gives 4094 usable IDs. The original EtherType moves behind the tag. Because the frame grows by 4 bytes, the maximum frame size becomes 1522, which we saw in Session 1. The switch adds the tag as the frame leaves a trunk port and removes it before delivering to an access port; the end device never sees it.

## Slide 6: A frame crossing a trunk

[~4 min] Follow one frame from a PC in VLAN 10 on switch 1 to a server in VLAN 10 on switch 2. The PC sends an ordinary untagged frame. Switch 1 notes that it arrived on an access port in VLAN 10. The destination is behind the trunk, so the switch adds a tag with VLAN 10 and sends it over the trunk. Switch 2 reads the tag, knows this is VLAN 10 and forwards it only to VLAN 10 ports. Because the destination is an access port, the tag is removed and the server receives a normal frame. A frame in VLAN 20 over the same link is just labelled VLAN 20 and kept separate.

## Slide 7: Trunk settings that must match

[~4 min] Four settings matter. Mode: both ends must be trunks (or negotiate one). Encapsulation: 802.1Q is the standard; most modern switches support only 802.1Q. Allowed VLANs: by default all VLANs are allowed; best practice is to list only what is needed. If a VLAN is not in the allowed list it will not cross the trunk, and users in that VLAN on the far side lose service. Native VLAN: the one VLAN whose frames are sent untagged on a trunk. Both ends must agree: a mismatch leaks frames between VLANs and Cisco switches log native VLAN mismatch messages. Best practice is to set the native VLAN to an unused VLAN, not VLAN 1.

## Slide 8: Configuring and checking a trunk (Cisco style)

[~3 min] Recipe: select the interface; switchport mode trunk makes it a trunk (on switches that support more than one encapsulation add switchport trunk encapsulation dot1q first); switchport trunk allowed vlan 10,20,30,40,50 sets the allowed list; switchport trunk native vlan 999 sets the native VLAN. Verify with show interfaces trunk: it lists each trunk port, its mode, encapsulation, native VLAN, allowed VLANs, and which VLANs are active and forwarding. If a VLAN is allowed but not active, it does not exist on that switch. Also show interfaces gi1/0/48 switchport for the full detail.

## Slide 9: Link aggregation: more than one cable

[~4 min] A single uplink is a single point of failure and a bandwidth limit. Link aggregation bundles several physical links into one logical link, called an EtherChannel on Cisco or a LAG or port-channel elsewhere. Benefits: more total bandwidth; if one cable fails, the bundle keeps working on the rest. Important details: traffic is shared per flow, not per packet, using a hash of addresses, so a single large transfer still uses one link, but many flows spread out. LACP, IEEE 802.3ad/802.1AX, is the standard negotiation protocol that checks both ends agree; the alternative, static 'on' mode, has no checking and can cause loops if misconfigured. All members must have the same speed, duplex and VLAN settings.

## Slide 10: LACP modes and verification

[~3 min] Modes: active actively starts LACP negotiation; passive only responds. A bundle forms if at least one end is active: active-active or active-passive; passive-passive does not form. 'on' is static with no protocol: both ends must be set to on and match perfectly, with no verification of the partner. Config: channel-group 1 mode active on each member interface; then interface port-channel 1 carries the trunk settings. Verify with show etherchannel summary: look for flags: SU means the port-channel is in use at Layer 2 and up; P means the member is bundled; I means stand-alone; D means down; s means suspended. If a member shows s or I, the configuration does not match its neighbours.

## Slide 11: Trunks and bundles in our reference network

[~3 min] Look at the links between tiers. The links between access and distribution switches carry all the VLANs of that office, so they are trunks: for Office A the allowed list is 10, 20, 30, 40, 50 where needed. The links between the pair of distribution switches, and between distribution and core, are often port-channels for both capacity and redundancy. Links to the firewall may also be trunks carrying several VLANs, or routed links, depending on the design (Topic 4). Cables from the access switch to PCs are access ports. Whether a given link in the diagram is a single link or a bundle is a design choice; the diagram does not state it, so confirm with the architecture owner.

## Slide 12: Trunk and bundle problems

[~4 min] Walk the fault table. VLAN not allowed or not created: users of that VLAN on one switch cannot reach the gateway, while others work: compare the allowed list and show vlan brief at both ends. Mode mismatch: one end trunk, the other access: only the native VLAN works, or nothing. Native VLAN mismatch: console messages, VLAN leakage. Bundle misconfig: member ports suspended or stand-alone, or a loop with 'on' mode. Single member failure: bandwidth drops, but traffic continues; check the interface status of each member. Always compare both ends of the link.

## Slide 13: Session 5 in five lines

[~1 min] Recap and questions.

## Slide 14: Quick check: can you answer these?

ANSWERS:
1) 4 bytes.
2) 12 bits (1 to 4094).
3) The one VLAN whose frames are sent untagged on a trunk; both ends must match.
4) That VLAN is probably not in the allowed list (or does not exist) on the trunk or far switch.
5) show etherchannel summary (look for SU and P flags).

## Slide 15: Next: Session 6, Loops and Spanning Tree

[~30 s] Hand over to Session 6: the redundant links we have just created make loops possible. Spanning Tree keeps them safe.
