# NetworkingPE — The "Pro Enough" Guide to IP Networking

A friendly, practical, zero-gatekeeping guide to how networks really work, from Ethernet frames to WireGuard, built for students and new software engineers.

## Files in This Repository

- **[`pro-enough-ip-networking-guide.md`](pro-enough-ip-networking-guide.md)** — Full Markdown source (with Mermaid diagrams, tables, and exercises).
- **[`pro-enough-ip-networking-guide.html`](pro-enough-ip-networking-guide.html)** — Standalone, offline, print-ready HTML handout.
- **[`pro-enough-ip-networking-guide.pdf`](pro-enough-ip-networking-guide.pdf)** — Ready-to-share PDF version.

## What's Inside

1. **Part 1: The Foundations** — Why networking skills set engineers apart, a 90-second history (ARPANET to IPv6), the OSI and TCP/IP models with encapsulation, a safe namespace-based lab plus the legal rules of the road, and the core toolbelt (`ip`, `mtr`, `dig`, `ss`, `curl -v`, `tcpdump`, Wireshark, `iperf3`, `nmap`).
2. **Part 2: Layer 2** — Ethernet frames and MAC addresses, switches and MAC tables, broadcast domains and STP, ARP and gratuitous ARP, Wi-Fi generations, channels and WPA3.
3. **Part 3: Layer 3** — IPv4 and special ranges, subnetting and CIDR with a block-size method and worked examples, IPv6 and SLAAC, routing tables and longest-prefix match, OSPF and BGP in plain English, ICMP/TTL/traceroute, MTU and Path MTU discovery.
4. **Part 4: Layer 4 and Up** — TCP, UDP, QUIC, ports and sockets, NAT/PAT/port forwarding/CGNAT, DHCP, DNS in depth, HTTP/HTTPS and TLS.
5. **Part 5: Segment, Protect, Connect** — VLANs (802.1Q, trunks, inter-VLAN routing), firewalls (nftables, ufw, security groups), VPNs (IPsec, OpenVPN), WireGuard in depth and mesh VPNs, tunnels and overlays (SSH, GRE, VXLAN, reverse tunnels), and cloud networking.
6. **Part 6: Build It** — A complete home-lab / small-office build on a Linux router: address plan, VLANs, dnsmasq DHCP and DNS, inter-VLAN nftables rules, WireGuard remote access, a verification matrix, and a bottom-up "Something Broke, Now What?" playbook.
7. **Appendix A:** The "Pro Enough" Networking Cheat Sheet, grouped by job.
8. **Appendix B:** A–Z Glossary.
9. **Appendix C:** Where to Learn More (books, docs, sites, YouTube, communities and labs).

## Read It Online

The latest edition of this guide, and the rest of the series, is free at **[proenough.com/guides](https://proenough.com/guides/)**.

## Suggest a Change

Corrections and improvements are welcome. [Open an issue](../../issues/new/choose) to flag a mistake, or send a pull request that edits `pro-enough-ip-networking-guide.md` (the HTML and PDF are rebuilt after merging). See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the details.

## Build

```bash
~/Claude/pe-guides-kit/.venv/bin/python ~/Claude/pe-guides-kit/build_guide.py ~/Claude/NetworkingPE/pro-enough-ip-networking-guide.md
```

## License

© 2026 Sam Posten, ProEnough LLC. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (see [`LICENSE`](LICENSE)). You're free to read, print, share, and adapt it, including for classes and workshops, as long as you credit "Sam Posten, ProEnough LLC (proenough.com)" and share adapted versions under the same license.
