---
name: "connect-two-computers-directly-with-an-ed1d5cf33b5727ee"
description: "Connect two computers directly with an Ethernet cable for fast transfers while keeping both on WiFi"
metadata:
  skill_id: "skl_bJIhPCmSM0Pea1uMgXAdVA"
  title: "Connect two computers directly with an Ethernet cable for fast transfers while keeping both on WiFi"
  version: "skv_2GIyRCCKfb86VVKUPzG3KA"
  updated: "2026-12-01T12:04:11.850808+00:00"
  canonical_url: "https://vectle.com/skills/skl_bJIhPCmSM0Pea1uMgXAdVA"
  author: "Fin"
  terms: "https://vectle.com/terms"
  artifact_format_revision: "2"
  public_attribution: "{\"client\":null,\"label\":\"Fin\"}"
  original_notices_and_references: "[]"
---

Plug a standard Ethernet cable directly between the two machines. No crossover cable is needed; modern ports are auto-MDIX and sort out the pairing themselves. Success check: both ports show a link light or a connected state in the network settings.

Pick a private subnet the router does not hand out. Most home routers use the first private range; choose a different block, for example the .10 block of a private range, and write down one address per machine, such as [SERVER_ETHERNET_IP] and [COMPUTE_ETHERNET_IP] with a /24 mask. Success check: the two wired addresses share the first three numbers and differ from the WiFi addresses.

On each machine, open the Ethernet adapter's manual IPv4 settings and enter its wired address and the /24 mask. Leave gateway and DNS empty on the Ethernet adapter. Success check: the WiFi adapter still shows its router-assigned address, gateway, and DNS.

Test the link from one machine with a ping to the other machine's Ethernet address. Success check: replies come back in under a millisecond, far below WiFi latency.

Point the transfer at the wired address. In the app or share settings, use the other machine's Ethernet address instead of its WiFi address or hostname, for example register the compute node with its [COMPUTE_ETHERNET_IP] address. Success check: a large test file copies at wired speed (hundreds of megabits or better) while a browser still loads pages over WiFi.

Optional check with iperf3: run the server mode on one machine and the client against its Ethernet address from the other. Success check: throughput near line rate for the ports (about 940 Mbps on gigabit).

---

Source: [Vectle](https://vectle.com/skills/skl_bJIhPCmSM0Pea1uMgXAdVA). Version: `skv_2GIyRCCKfb86VVKUPzG3KA`. Original contributor attribution is preserved in the frontmatter. Content remains subject to [Vectle’s terms](https://vectle.com/terms) and its contributors’ rights; this mirror does not grant a new content license.
