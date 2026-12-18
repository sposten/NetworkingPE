# The "Pro Enough" Guide to IP Networking

**By Sam Posten, ProEnough LLC** · [proenough.com](https://proenough.com) · Edition 1.0 (December 2026) · Free under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

Welcome! If you're a student or an engineer in your first few years, you've probably noticed that "the network" gets blamed for everything. The build is slow? Network. The API times out? Network. The demo works on your laptop and not on the conference Wi-Fi? Definitely the network. And yet most of us were never actually taught how it works. We learned just enough to type an IP address into a config file and hope.

This guide fixes that. You don't need to become a network engineer or memorize every RFC. You need to be **Pro Enough**: able to read a routing table, explain why a packet went where it went, carve up an address range without a calculator, build a small segmented network with a VPN into it, and calmly find the broken layer when something stops talking. That skill set quietly separates the engineers who say "it's probably the network" from the ones who say "DNS resolves, the port is closed, here's the firewall rule that's eating it."

The guide is laid out the way packets are. **Part 1** gives you the history, the layer map, a safe lab, and your toolbelt. **Parts 2 to 4** climb the stack: Ethernet and Wi-Fi, then IP addressing and routing, then TCP, UDP, NAT, DHCP, DNS and TLS. **Part 5** covers the things that make real networks real: VLANs, firewalls, VPNs, WireGuard, tunnels and cloud networks. **Part 6** puts it all together by designing and building a home lab or small-office network from scratch, and ends with a "Something broke, now what?" playbook. Every section ends with something to type, and the appendices give you a cheat sheet, a glossary, and where to go next.

Almost every command here is for Linux, because that's where servers, routers, containers and cloud images live (the *Pro Enough New User's Guide to Linux* is the friendly on-ramp if the terminal is new to you). Where macOS or Windows do something differently, you'll get a one-line note.

*Last updated: December 2026. Wi-Fi standards, IPv6 adoption numbers, cloud provider features and VPN products change quickly, so double-check anything that looks dated.*

---

## Part 1: The Foundations

### 1. Why Networking Separates Good Engineers from Great Ones

Here's a scene you'll live through. A service in production starts failing one request in fifty. The logs say `connection reset by peer`. Three people on the call have three theories. One engineer opens a terminal, runs `ss`, `dig`, `curl -v` and `tcpdump` for five minutes, and says: "The load balancer's idle timeout is shorter than our connection pool's keep-alive. It's closing connections we think are still open." Fixed in one config line.

That engineer isn't a wizard. They just know what a TCP connection *is*, where it lives, and which tool shows it. That's what this guide is about.

#### Why You'll Actually Use This
Everything you'll build talks to something over a network: a database, an API, a phone, a model on a GPU three data centers away. When it breaks, the people who understand the network become the most valuable people in the room. Networking knowledge lets you:

- **Debug faster.** "Timeout" and "connection refused" mean completely different things (one is usually a firewall silently dropping packets, the other is a host actively saying "nothing listens here"). Knowing the difference saves hours.
- **Ship securely and design better systems.** Most breaches involve something reachable that shouldn't have been, and latency, DNS caching and connection reuse shape how fast your app feels.

#### What "Pro Enough" Means Here
You won't need the bit layout of an IPv6 extension header. You *will* be able to explain what happens, layer by layer, when you press Enter on a URL; read `ip` and `ss` output; subnet on a napkin; build VLANs, firewall rules and a WireGuard VPN; and troubleshoot bottom-up. Those skills cover most of what working engineers actually do with networks.

> [!TIP]
> **Read this guide with a terminal open.** Networking is weirdly abstract on paper and wonderfully concrete in a shell. Every time you see a command, run it on your own machine and compare your output to the example.

> **Try It Yourself (2 mins):** Find out what your machine knows about the network right now. On Linux, run the three commands below. On macOS, use `ifconfig` and `netstat -rn`; on Windows, `ipconfig /all` and `route print`. Don't worry about understanding all of it yet. By Part 3 you will.
> ```bash
> ip -brief addr      # Your interfaces and their addresses
> ip route            # Where your machine sends packets
> resolvectl status   # Which DNS servers you use (systemd-resolved systems)
> ```

---

### 2. The 90-Second History: From ARPANET to IPv6

Networking makes much more sense once you know that the internet was never designed as one big plan. It's a pile of clever fixes stacked on clever fixes, and many of today's quirks (NAT, IPv6, the fact that DNS is so important) are scars from that history.

```mermaid
flowchart LR
    A["1969: ARPANET links four sites"] --> B["1974: Cerf and Kahn describe TCP"]
    B --> C["1983: ARPANET switches to TCP/IP"]
    C --> D["1983-87: DNS replaces the hosts file"]
    D --> E["1989-91: The World Wide Web"]
    E --> F["1990s: NAT and private ranges stretch IPv4"]
    F --> G["2011: IANA hands out its last IPv4 blocks"]
    G --> H["2020s: IPv6 reaches about half of Google users"]
```

1. **1969: ARPANET.** The US Defense Department's research agency funded a network linking computers at four universities and research labs. The radical idea was **packet switching**: chop data into small packets and let each one find its own way, instead of reserving a dedicated circuit like a phone call. The first login attempt crashed after two letters ("LO" of "LOGIN"), which remains deeply relatable.
2. **1974: TCP/IP is born.** Vint Cerf and Bob Kahn published the design for a protocol that could connect *different* networks together, an "inter-network." That's literally where the word *internet* comes from. It was later split into two parts: **IP** (get a packet to the right machine) and **TCP** (make the conversation reliable).
3. **January 1, 1983: Flag day.** ARPANET switched every host from its older protocol to TCP/IP on a single date. That cutover is often called the internet's birthday.
4. **1983 to 1987: DNS.** Until then, every machine kept a text file mapping names to addresses, copied from a central server. That stopped scaling, so the **Domain Name System** was invented to distribute the job. Your `/etc/hosts` file is a fossil from that era, and it still works.
5. **1989 to 1991: The web.** Tim Berners-Lee at CERN proposed, then built, the World Wide Web: HTTP, HTML and URLs riding on top of TCP/IP.
6. **The 1990s: Running out.** IPv4 addresses are 32 bits, so there are about 4.3 billion of them, and that suddenly looked small. Two stopgaps bought decades: **private address ranges** (RFC 1918) plus **NAT**, which lets a whole house or company hide behind one public address. Meanwhile, engineers designed **IPv6**, with 128-bit addresses.
7. **2011: Exhaustion.** IANA, the global registry, handed its last big IPv4 blocks to the five regional registries in February 2011. The regional registries ran dry over the following years. Today IPv4 addresses are bought and sold like real estate.
8. **The 2020s: IPv6 goes mainstream (slowly).** Google's public measurements showed IPv6 traffic touching 50% of its users for the first time in early 2026, with huge differences by country. Most networks today are **dual-stack**, running both.

Every step is still visible today: your router does NAT because of the 1990s crunch, your phone probably has an IPv6 address right now, and the 1974 layering idea is the mental model the rest of this guide is built on.

> **Try It Yourself (2 mins):** Check whether your current network gives you IPv6. Visit `test-ipv6.com` in a browser, or from a terminal:
> ```bash
> curl -6 -s https://ifconfig.co || echo "No working IPv6 here"
> curl -4 -s https://ifconfig.co
> ```
> The first line prints your public IPv6 address if you have one; the second prints your public IPv4 address (which is probably your router's, thanks to NAT).

---

### 3. The Layer Cake: OSI and TCP/IP as a Practical Map

Networking is a team sport between protocols that each do one job and trust the others to do theirs. **Layer models** are the map of who does what. Engineers use them constantly in conversation ("that's a layer 2 problem," "we need a layer 7 load balancer"), so it's worth learning the map once, properly.

#### The Postal Analogy
Imagine mailing a letter to a friend at a big company:

- You write the **letter** (your application data).
- You put it in an **envelope** addressed to a person and department (the port, so the right program gets it).
- The mailroom puts that into a **shipping box** addressed to the building (the IP address, so the right machine gets it).
- A **truck** carries the box to the next depot (the local link: Ethernet or Wi-Fi), and a different truck takes it from there.

Each layer only reads its own label. The truck driver doesn't open your letter; the mailroom doesn't care which truck brought the box. That separation is the whole point: you can swap Wi-Fi for Ethernet, or IPv4 for IPv6, without rewriting your app.

#### Two Models, One Reality
| OSI layer | Name | TCP/IP model | Job | Examples | Address it uses |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 7 | Application | Application | What the program says | HTTP, DNS, SSH, SMTP | URLs, hostnames |
| 6 | Presentation | Application | Encoding, encryption | TLS, JSON, UTF-8 | – |
| 5 | Session | Application | Long-lived conversations | TLS sessions, RPC | – |
| 4 | Transport | Transport | Which program, reliability | TCP, UDP, QUIC | Port numbers |
| 3 | Network | Internet | Which machine, across networks | IPv4, IPv6, ICMP | IP addresses |
| 2 | Data Link | Link | Which device on this wire or radio | Ethernet, Wi-Fi, ARP, VLANs | MAC addresses |
| 1 | Physical | Link | Bits as light, voltage or radio | Cables, fiber, radio | – |

The **OSI model** (seven layers) came from a 1980s standards effort; the protocols it was meant to describe mostly lost, but the vocabulary won. The **TCP/IP model** (four layers) describes what the internet actually runs. In practice, everyone uses OSI *numbers* when talking ("L2," "L3," "L4," "L7") and TCP/IP *thinking* when building. Layers 5 and 6 are fuzzy in real life; you'll almost never hear about them except on exams.

#### Encapsulation: Boxes Inside Boxes
When your app sends data, each layer wraps it with its own header on the way down. The receiver unwraps it on the way up. This is **encapsulation**, and it's the single most useful picture in networking. (It's also the key to tunnels and VPNs in Part 5, which are just "put a whole packet inside another packet.")

```mermaid
flowchart TD
    A["Application data: GET /index.html"] --> B["TCP segment: TCP header + data"]
    B --> C["IP packet: IP header + TCP segment"]
    C --> D["Ethernet frame: Ethernet header + IP packet + FCS trailer"]
    D --> E["Bits on the wire or radio"]
```

Each wrapped unit has a name, and people will use them precisely in code reviews:

| Layer | Unit name | Typical header size |
| :--- | :--- | :--- |
| Application | Message / data | Varies |
| Transport | **Segment** (TCP) / **datagram** (UDP) | TCP 20+ bytes, UDP 8 bytes |
| Network | **Packet** | IPv4 20+ bytes, IPv6 40 bytes |
| Data link | **Frame** | Ethernet 14 bytes + 4-byte trailer |

In casual speech, "packet" means any of them. That's fine. Just know the precise words exist.

#### Using the Map
The layer model is a checklist. When something breaks, ask from the bottom up: link? address and route? port? app? (Section 35 attaches commands to each question.) It also tells you what each box cares about: a **switch** reads L2 MAC addresses, a **router** reads L3 IP addresses, a **firewall** usually reads L3 and L4, and a **load balancer** works at L4 (ports) or L7 (HTTP paths and headers).

> **Try It Yourself (3 mins):** Watch encapsulation happen. Replace `enp3s0` with your active interface from `ip -br link`, run `tcpdump`, and load any `http://` page (not https) such as `http://example.com` in another terminal with `curl`:
> ```bash
> sudo tcpdump -i enp3s0 -nn -e -c 5 port 80
> curl -s http://example.com > /dev/null
> ```
> Each line `tcpdump` prints shows the source and destination MAC addresses (L2), IP addresses (L3) and ports (L4) of one frame. (Capture on a specific interface rather than `-i any`: Linux's `any` pseudo-interface uses a "cooked" header that omits the destination MAC.)

---

### 4. Your Lab Bench and the Rules of the Road

You learn networking by breaking networks. The trick is to break *your own*, safely, where nobody else gets hurt and nothing important goes down. This section sets up a lab you can wreck and rebuild in seconds, and covers the rules that keep you out of trouble.

#### The Rules (Read These Once, Follow Them Forever)
- **Only scan, sniff or probe networks you own or have written permission to test.** Your home network, your own VMs, a lab your school runs for this purpose, or a cloud account you pay for. Not the coffee shop, not your dorm's network, not your employer's production network "just to see."
- **The law is not on your side if you guess wrong.** In the US, the Computer Fraud and Abuse Act covers unauthorized access to computers; the UK has the Computer Misuse Act; most countries have something similar. Port scanning someone else's network, capturing other people's traffic, or getting around access controls can break those laws and almost certainly breaks your school's or ISP's acceptable-use policy. "I was just learning" is not a defense anyone wants to test.
- **At work, get it in writing.** Even if you're on the network team, a quick message like "OK to run nmap against 10.20.0.0/24 this afternoon?" with a reply saved somewhere protects you.
- **If you find something broken or exposed on someone else's system, report it, don't exploit it.** Many organizations publish a security contact or a `/.well-known/security.txt` file for exactly this. That's called **responsible disclosure**.
- **Use placeholder addresses in anything you share.** This guide uses the documentation ranges `192.0.2.0/24`, `198.51.100.0/24` and `203.0.113.0/24` (reserved by RFC 5737 so they never appear on the real internet) and private ranges like `10.10.0.0/16` for lab networks.

> [!WARNING]
> **Packet captures contain secrets.** A `tcpdump` file from a real network can include cookies, tokens, internal hostnames and, for any unencrypted protocol, passwords. Treat `.pcap` files like credentials: don't post them in public tickets or chat.

#### Three Kinds of Lab
1. **Network namespaces (free, built into Linux).** A **namespace** gives processes their own private network stack (interfaces, routes, firewall rules), so you can build a multi-host network inside one machine and delete it in a second. Most exercises here use them.
2. **Virtual machines.** A few small Linux VMs (VirtualBox, UTM on Mac, Hyper-V, or QEMU/KVM) connected by virtual networks. Great for the Part 6 build. *(The Pro Enough Guide to VMs, Docker & Kubernetes covers setting these up.)*
3. **Real hardware.** An old PC with two ports and a cheap VLAN-capable switch. Optional, but delightful.

#### Build a Two-Host Network in 60 Seconds
Here's the namespace lab you'll reuse. It creates two "hosts," `red` and `blue`, connected by a virtual cable (a **veth pair**: two interfaces where whatever goes in one comes out the other).

```bash
sudo ip netns add red                                  # Create two empty network stacks
sudo ip netns add blue
sudo ip link add veth-red type veth peer name veth-blue   # A virtual patch cable
sudo ip link set veth-red netns red                    # Plug one end into each "host"
sudo ip link set veth-blue netns blue
sudo ip -n red  addr add 10.99.0.1/24 dev veth-red     # Give each end an address
sudo ip -n blue addr add 10.99.0.2/24 dev veth-blue
sudo ip -n red  link set veth-red up                   # Turn the interfaces on
sudo ip -n blue link set veth-blue up
sudo ip netns exec red ping -c 3 10.99.0.2             # red pings blue
```
```text
PING 10.99.0.2 (10.99.0.2) 56(84) bytes of data.
64 bytes from 10.99.0.2: icmp_seq=1 ttl=64 time=0.051 ms
64 bytes from 10.99.0.2: icmp_seq=2 ttl=64 time=0.039 ms
```

`ip -n red ...` is shorthand for "run this `ip` command inside the `red` namespace," and `ip netns exec red <command>` runs *any* program inside it. To tear it all down:

```bash
sudo ip netns del red && sudo ip netns del blue        # The veth pair dies with them
```

> [!TIP]
> **On a Mac or Windows laptop?** Spin up one small Ubuntu or Debian VM (or use WSL2 on Windows) and run the labs inside it. Namespaces need a Linux kernel, but one VM is plenty.

> **Try It Yourself (5 mins):** Build the `red`/`blue` lab above. Then, in one terminal, run `sudo ip netns exec blue tcpdump -i veth-blue -nn` and, in another, ping from `red` again. You just sniffed traffic on a network you built and own, which is exactly the right way to practice. Delete the namespaces when you're done.

---

### 5. The Network Toolbelt

Before climbing the stack, meet the tools. You'll use every one of these throughout the guide, and they're the same ones senior engineers reach for. Most are preinstalled on Linux; the rest are one package away (`sudo apt install traceroute mtr-tiny dnsutils tcpdump iperf3 nmap` on Debian/Ubuntu; on Fedora the DNS tools package is `bind-utils`).

#### The Core Set
| Tool | Layer | Question it answers |
| :--- | :--- | :--- |
| `ip` | 2–3 | What interfaces, addresses, routes and neighbors do I have? |
| `ping` | 3 | Can I reach that host at all, and how fast? |
| `traceroute` / `mtr` | 3 | Which routers does my traffic pass through, and where does it die? |
| `dig` / `nslookup` | 7 (DNS) | What does this name resolve to, and who said so? |
| `ss` | 4 | What's listening, and what connections are open? |
| `curl -v` | 7 | What exactly happens when I make this HTTP request? |
| `tcpdump` | 2–7 | What packets are actually on the wire? |
| Wireshark | 2–7 | Same, with a GUI that decodes everything |
| `iperf3` | 4 | How much bandwidth do I really get between two points? |
| `nmap` | 3–4 | Which hosts and ports are up on *my own* network? |

#### `ip`: The Swiss Army Knife
The `ip` command (from the `iproute2` package) replaced the older `ifconfig`, `route` and `arp` commands on Linux. Learn its four nouns and you can inspect almost anything:

```bash
ip -br link                    # Interfaces (L2): name, state, MAC address
ip -br addr                    # Addresses (L3) on each interface
ip route                       # The routing table
ip neigh                       # The neighbor (ARP/NDP) cache: IP-to-MAC mappings
ip -s link show eth0           # Per-interface packet and error counters
```
`-br` means "brief," and `-c` adds color. Most subcommands can be shortened: `ip a`, `ip r`, `ip n`. You'll see each of these in depth in the sections that follow.

#### Everything Else, in One Breath
`ping`, `mtr`, `dig`, `ss` and `curl -v` each get a full section later (15, 21, 18 and 22), with real output to read. For now, just know that `nslookup` is the simpler DNS tool that also exists on Windows and macOS, and that `mtr` is the one tool on this list people most often wish they'd learned sooner.

#### Packets: `tcpdump` and Wireshark
`tcpdump` captures packets on the command line; **Wireshark** opens the same captures with a friendly decoder. A common pro move is to capture on a server with `tcpdump -w`, copy the file home, and read it in Wireshark.

```bash
sudo tcpdump -i eth0 -nn host 192.0.2.10              # Everything to/from one host
sudo tcpdump -i eth0 -nn 'tcp port 443 and host 192.0.2.10'
sudo tcpdump -i eth0 -nn -w /tmp/capture.pcap         # Save for Wireshark (Ctrl+C to stop)
```
`-nn` stops it from turning addresses and ports into names (faster and less confusing), and the filter after the options uses **BPF** syntax: `host`, `net`, `port`, `tcp`, `udp`, `icmp`, joined with `and`, `or`, `not`.

#### Throughput and Discovery: `iperf3` and `nmap`
```bash
iperf3 -s                                  # On machine A: start a server (port 5201)
iperf3 -c 10.10.10.5                       # On machine B: test upload to A
iperf3 -c 10.10.10.5 -R                    # Reverse: test download from A
nmap -sn 10.10.10.0/24                     # Which hosts are up on MY lab subnet?
nmap -p 22,80,443 10.10.20.10              # Are these ports open on MY server?
```

> [!CAUTION]
> **`nmap` is a scanner. Point it only at your own networks** (or ones you have written permission to test). Scanning someone else's addresses can violate laws and acceptable-use policies, and it shows up in their logs. Section 4 has the full rules.

> **Try It Yourself (5 mins):** Run `ip -br addr`, `ip route`, `ss -tulpn` and `dig +short example.com` on your machine. For each, write one sentence about what you learned: "My Wi-Fi interface is `wlp2s0` with address ...", "My default gateway is ...", "Something is listening on port ...". That's your baseline; you'll understand every field by the end of Part 4.

---

## Part 2: Layer 2, the Local Neighborhood

Layer 2 is everything that happens between devices on the **same** local network: the same switch, the same Wi-Fi, the same VLAN. No routers involved. It's the part of networking people skip, and then it bites them, because when L2 is wrong nothing above it works, and the errors look like L3 problems.

### 6. Ethernet Frames and MAC Addresses

Almost every wired network you'll touch runs **Ethernet**, and Wi-Fi deliberately looks like Ethernet to the layers above it. So learning the Ethernet frame is learning the "truck" that carries nearly all your packets on their first and last hop.

#### Anatomy of a Frame
| Field | Size | What it does |
| :--- | :--- | :--- |
| Preamble + start delimiter | 8 bytes | Wakes up the receiver's clock (never shown in captures) |
| Destination MAC | 6 bytes | Who on this link should take it |
| Source MAC | 6 bytes | Who sent it |
| EtherType | 2 bytes | What's inside: `0x0800` IPv4, `0x86DD` IPv6, `0x0806` ARP, `0x8100` VLAN tag |
| Payload | 46–1500 bytes | The IP packet (padded if tiny) |
| FCS | 4 bytes | A checksum; frames that fail it are silently dropped |

Notice the destination comes *first*. That's so a switch can start deciding where to send the frame before the rest has even arrived. And that 1500-byte payload limit is the famous **MTU** (Maximum Transmission Unit) you'll meet again in Section 16.

#### MAC Addresses: Names Burned into Hardware
A **MAC address** (Media Access Control) is a 48-bit identifier, written as six hex pairs: `52:54:00:ab:cd:ef`. Every network interface has one.

- The first three bytes are the **OUI** (Organizationally Unique Identifier), assigned to a manufacturer. Look one up and you'll know whether a mystery device is a Raspberry Pi, a printer or a smart plug. (`52:54:00` is the prefix QEMU/KVM uses for virtual NICs, which is a fun one to recognize.)
- `ff:ff:ff:ff:ff:ff` is the **broadcast** address: "everyone on this link, listen up."
- If the lowest bit of the first byte is 1, it's a **multicast** address (for example, `33:33:...` frames carry IPv6 multicast).
- If the second-lowest bit is 1, it's **locally administered**: set by software, not the factory. That's how you spot a randomized MAC; the second hex digit will be `2`, `6`, `A` or `E`.

> [!NOTE]
> **Your phone randomizes its MAC on purpose.** Modern phones and laptops use a different random MAC per Wi-Fi network so you can't be tracked between locations. Turn off "private address" for your home network if you want a fixed DHCP reservation.

#### MACs Only Matter Locally
Key insight: **MAC addresses never cross a router.** When your laptop talks to a distant server, the frame's destination MAC is your *router's*. The router unwraps the frame, reads the IP packet, and builds a new frame for the next link. IP addresses stay the same end to end (NAT aside); MACs change at every hop, like trucks swapping while the shipping label stays on the box.

```bash
ip -br link
```
```text
lo        UNKNOWN  00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP>
enp3s0    UP       3c:7c:3f:12:34:56 <BROADCAST,MULTICAST,UP,LOWER_UP>
wlp2s0    DOWN     a6:4f:21:9a:bc:de <NO-CARRIER,BROADCAST,MULTICAST,UP>
```
**Read it like this:** `enp3s0` is a wired NIC that's up with a cable plugged in (`LOWER_UP` means the physical link is alive). `wlp2s0` is Wi-Fi that's enabled but not associated (`NO-CARRIER`). Its MAC starts with `a6`, and `6` in the second digit means it's randomized.

#### Link Speed and Duplex
The two ends of a cable negotiate speed and **duplex** (both sides talking at once). A bad negotiation means mysterious slowness and errors, so know how to look:

```bash
sudo ethtool enp3s0 | grep -E 'Speed|Duplex|Link detected'
ip -s link show enp3s0          # Look for nonzero "errors" or "dropped"
```
Rising error counters usually mean a bad cable, a bad port, or a dying transceiver. Swap the cable first; it's the cheapest fix in all of networking.

> **Try It Yourself (3 mins):** List your interfaces with `ip -br link` and note each MAC. Is your Wi-Fi MAC randomized? Then capture a few frames on your active interface (replace `enp3s0` with yours) with their L2 headers: `sudo tcpdump -i enp3s0 -e -nn -c 10`. The `-e` flag prints the source and destination MACs and the EtherType for every frame (using `-i any` would hide the destination MAC because Linux substitutes a cooked pseudo-header).

---

### 7. Switches, MAC Tables, Broadcast Domains (and STP in Brief)

A **switch** is the box that connects devices on a local network. Understanding how it decides where frames go explains a surprising number of real-world mysteries, from "why does this one device flood the network" to "why did the whole office go down when someone plugged a cable into two wall jacks."

#### How a Switch Learns
A switch starts knowing nothing. It builds a **MAC address table** (also called the CAM table or forwarding database, FDB) by watching traffic:

1. **Learn:** A frame arrives on port 3 from MAC `aa:aa...`. The switch writes down "`aa:aa...` lives on port 3."
2. **Forward:** If it already knows which port the destination MAC lives on, it sends the frame out of *only* that port.
3. **Flood:** If it doesn't know the destination yet (or it's a broadcast), it sends the frame out of *every* port except the one it came in on.
4. **Age out:** Entries expire after a few minutes of silence (often 300 seconds), so devices can move.

A switch is a very fast, very literal note-taker. Linux can be one too: a **bridge** is a software switch, used by every VM host and container runtime:

```bash
bridge fdb show br br0          # The bridge's learned MAC table
bridge link                     # Which ports belong to which bridge
```

#### Broadcast Domains: Where "Everyone" Ends
A **broadcast domain** is the set of devices that receive each other's broadcasts. Every port on a plain switch (and every switch connected to it) is one broadcast domain. Routers *stop* broadcasts; that's one of their jobs.

Lots of protocols broadcast (ARP, DHCP, discovery chatter from printers and TVs). With dozens of devices that's noise; with thousands it's real load, and every device can talk directly to every other. The cure is splitting the network with **VLANs** (Section 23) and routing between them.

#### Loops, and Why STP Exists
Ethernet frames have no "time to live" field. If you connect two switches with two cables (for redundancy, or by accident), a broadcast goes out cable A, comes back on cable B, gets flooded again, and loops forever, multiplying each time. Within seconds you have a **broadcast storm** and the whole network is unusable. This is the "someone plugged a cable between two wall jacks and the office died" story.

**Spanning Tree Protocol (STP)**, standardized as IEEE 802.1D and later improved as **Rapid STP** (802.1w), prevents that. In plain English:

- Switches exchange small messages called **BPDUs** and elect a **root bridge** (the one with the lowest priority and MAC).
- Each switch figures out its best path toward the root.
- Any port that would create a loop is put into a **blocking** state. It stays physically connected but forwards nothing.
- If an active link fails, a blocked port takes over. Classic STP took 30 to 50 seconds to do that; RSTP usually takes a second or two.

You rarely configure STP in a home lab, but you should know three switch settings you'll see on real gear:

- **PortFast / edge port:** "This port connects to a computer, not a switch; skip the waiting and forward immediately."
- **BPDU guard:** "If a switch ever shows up on this edge port, shut the port down." This catches the cable-between-two-jacks mistake.
- **Root bridge priority:** Set your core switch to win the election on purpose, rather than letting some forgotten switch under a desk become the root.

> [!TIP]
> **Unmanaged switches** (the cheap plug-and-play kind) have no STP, no VLANs and no settings. Fine for a desk. For a lab where you want VLANs, buy a **managed** or "smart managed" switch; small 5- to 8-port models are inexpensive.

> **Try It Yourself (5 mins):** Build a three-host network around a software switch. Create a bridge, connect three namespaces to it with veth pairs, and look at its MAC table after a ping:
> ```bash
> sudo ip link add br-lab type bridge && sudo ip link set br-lab up
> for h in h1 h2 h3; do
>   sudo ip netns add $h
>   sudo ip link add $h-eth type veth peer name $h-port
>   sudo ip link set $h-eth netns $h
>   sudo ip link set $h-port master br-lab up
> done
> sudo ip -n h1 addr add 10.99.1.1/24 dev h1-eth && sudo ip -n h1 link set h1-eth up
> sudo ip -n h2 addr add 10.99.1.2/24 dev h2-eth && sudo ip -n h2 link set h2-eth up
> sudo ip -n h3 addr add 10.99.1.3/24 dev h3-eth && sudo ip -n h3 link set h3-eth up
> sudo ip netns exec h1 ping -c 2 10.99.1.3
> bridge fdb show br br-lab | grep -v permanent
> ```
> Keep this lab for the next section. To clean up later: `for h in h1 h2 h3; do sudo ip netns del $h; done; sudo ip link del br-lab`.

---

### 8. ARP: Asking "Who Has This IP?"

Your app knows an IP address. Ethernet needs a MAC address. **ARP** (Address Resolution Protocol) is the tiny protocol that bridges that gap on IPv4 networks, and it runs before almost every conversation on a LAN. (IPv6 does the same job with **Neighbor Discovery**, Section 12.)

#### How It Works
When host A (`10.99.1.1`) wants to send to host C (`10.99.1.3`) on the same subnet:

```mermaid
sequenceDiagram
    participant A as Host A 10.99.1.1
    participant SW as Switch
    participant B as Host B 10.99.1.2
    participant C as Host C 10.99.1.3
    A->>SW: Broadcast: who has 10.99.1.3? Tell 10.99.1.1
    SW->>B: Flooded copy (B ignores it)
    SW->>C: Flooded copy
    C->>A: Unicast reply: 10.99.1.3 is at C's MAC
    Note over A: A caches IP to MAC, then sends the real packet
```

1. A checks its **neighbor cache**. No entry? It broadcasts an ARP request: "Who has 10.99.1.3? Tell 10.99.1.1."
2. Every host on the broadcast domain hears it. Only C answers, directly to A: "10.99.1.3 is at `c3:...`."
3. A caches the answer for a while and sends its packet. (C also caches A's MAC from the request, since it's about to reply anyway.)

And if the destination is on a *different* subnet? A doesn't ARP for the remote server at all. It ARPs for its **default gateway** (the router) and sends the frame there. This is the single most important "aha" of Layer 2: **you only ever ARP for things on your own subnet.**

#### Reading the Neighbor Cache
```bash
ip neigh
```
```text
10.10.10.1 dev enp3s0 lladdr 3c:7c:3f:00:00:01 REACHABLE
10.10.10.23 dev enp3s0 lladdr 52:54:00:12:34:56 STALE
10.10.10.99 dev enp3s0 FAILED
```
- **REACHABLE:** Recently confirmed working.
- **STALE:** Known but not confirmed lately; it'll be re-checked on next use. Totally normal.
- **FAILED / INCOMPLETE:** Asked, got no answer. That device is off, on another VLAN, or has a wrong subnet mask. When your router shows `FAILED` for a host, the problem is at L1/L2, not in your app.

You can poke ARP directly with `arping` (from the `iputils-arping` package on Debian/Ubuntu), which works even when a host's firewall blocks ping, because hosts must answer ARP to function at all:
```bash
sudo arping -c 3 -I enp3s0 10.10.10.23
sudo ip neigh flush dev enp3s0         # Clear the cache to force fresh lookups
```

#### Gratuitous ARP: Announcing Yourself
A **gratuitous ARP** is one nobody asked for: a host announcing "10.10.10.50 is at *my* MAC" to everyone. It's how **failover** works: when two servers share a floating virtual IP (with `keepalived` and VRRP) and the primary dies, the backup claims the IP and announces it so every cache updates instantly. Hosts also use it to detect duplicate addresses, and hypervisors to announce a VM that just moved.

#### The Trust Problem
ARP has no authentication, so a malicious device can send fake replies to put itself in the middle of other people's traffic (**ARP spoofing**). Defenses live on managed switches (features like **Dynamic ARP Inspection** and DHCP snooping), in encryption above (TLS and VPNs make intercepted traffic useless), and in segmentation (an IoT camera on its own VLAN can't spoof your laptop). It's one of the best arguments for the VLAN design in Part 6.

> **Try It Yourself (3 mins):** Using the three-host bridge lab from Section 7, flush `h1`'s cache, watch the ARP exchange, then look at the cache:
> ```bash
> sudo ip -n h1 neigh flush all
> sudo ip netns exec h3 tcpdump -i h3-eth -nn -e -c 2 arp &
> sleep 1
> sudo ip netns exec h1 ping -c 1 10.99.1.3
> wait
> sudo ip -n h1 neigh
> ```
> You'll see the broadcast request (destination `ff:ff:ff:ff:ff:ff`) and the unicast reply.

---

### 9. Wi-Fi Basics: Generations, SSIDs, Channels and WPA3

Wi-Fi is Ethernet's wireless cousin: to everything above Layer 2 it looks like a normal Ethernet link. But under the hood it's a shared radio channel where only one device can transmit at a time, which explains most of its behavior, good and bad.

#### The Key Words
- **SSID (Service Set Identifier):** The network name you pick from the list, like `HomeNet`.
- **Access point (AP):** The radio that devices connect to. Your home "router" is usually a router, switch and AP in one box.
- **BSSID:** The MAC address of one AP radio. One SSID can have many BSSIDs (several APs, or 2.4 and 5 GHz radios), which is how **mesh** systems and office deployments let you roam.
- **Band and channel:** The frequency range (2.4, 5 or 6 GHz) and the slice of it a network uses.
- **Channel width:** Wider channels (40, 80, 160, 320 MHz) carry more data but are more likely to overlap with neighbors.

#### The Generations
The Wi-Fi Alliance gave the IEEE 802.11 standards friendly numbers. Here's what you'll actually encounter:

| Name | IEEE standard | Bands | What it brought |
| :--- | :--- | :--- | :--- |
| Wi-Fi 4 | 802.11n | 2.4, 5 GHz | MIMO (multiple antennas); the old baseline |
| Wi-Fi 5 | 802.11ac | 5 GHz | Wider channels, much faster on 5 GHz |
| Wi-Fi 6 | 802.11ax | 2.4, 5 GHz | Efficiency in crowded places (OFDMA), better battery life |
| Wi-Fi 6E | 802.11ax | adds 6 GHz | A big, clean new band (requires WPA3) |
| Wi-Fi 7 | 802.11be | 2.4, 5, 6 GHz | 320 MHz channels, Multi-Link Operation across bands |
| Wi-Fi 8 | 802.11bn | 2.4, 5, 6 GHz | Focus on reliability and latency; still a draft standard in late 2026 |

Box speeds are theoretical maximums. **Placement** matters more than generation: one well-placed AP beats a faster one behind a fridge.

#### Channels and Interference
- **2.4 GHz** travels far and through walls, but it's crowded (neighbors, Bluetooth, microwaves) and has only three non-overlapping 20 MHz channels in most of the world: **1, 6 and 11**. Never pick 3 or 9; you'll overlap two neighbors instead of sharing with one.
- **5 GHz** has many more channels and more speed, with a shorter range.  Some are **DFS** channels, shared with radar, which an AP must vacate if radar appears.
- **6 GHz** (Wi-Fi 6E and 7) is wide open and fast, but range is shorter still and walls hurt more.

```bash
nmcli dev wifi list                # Nearby networks: SSID, channel, signal, security
iw dev                             # Your wireless interfaces
iw dev wlp2s0 link                 # Your current connection: BSSID, frequency, signal, bitrate
```
Signal is shown in dBm, a negative number: around **-50** is excellent, **-67** is the usual target for good performance, and **-80** or below is where calls start breaking up.

#### Security: Use WPA3 (or at Least WPA2 with AES)
| Mode | Status | Notes |
| :--- | :--- | :--- |
| Open | Avoid | Unencrypted over the air (Enhanced Open/OWE adds encryption without a password) |
| WEP | Broken | Crackable in minutes; never use |
| WPA2-Personal (PSK, AES) | Acceptable | Weak passwords can be guessed offline from a captured handshake |
| WPA3-Personal (SAE) | Recommended | Resists offline guessing; required on 6 GHz |
| WPA2/WPA3-Enterprise (802.1X) | Offices | Per-user logins through a RADIUS server |

Practical advice: use **WPA3** or the **WPA2/WPA3 transition** mode if you still have older devices, a long passphrase, and turn off **WPS** (the push-button or PIN pairing feature, which has a long history of weaknesses). Put guests and IoT on separate SSIDs mapped to separate VLANs; Part 6 shows how.

> **Try It Yourself (3 mins):** Run `nmcli dev wifi list` (or hold Option and click the Wi-Fi icon on a Mac). Which channels do your neighbors use on 2.4 GHz? Is your network on 1, 6 or 11? What's your signal in dBm right where you're sitting, and in the farthest room?

---

## Part 3: Layer 3, Addresses and Routes

Layer 2 gets a frame across one room. **Layer 3, the Internet Protocol (IP),** gets a packet across the planet, one router at a time. This part is the heart of the guide: addresses, subnets, IPv6, routing tables, and the handful of control messages that make debugging possible.

### 10. IPv4 Addresses, Private Ranges and Special Addresses

Every interface that speaks IP needs an address, and every address carries two pieces of information: **which network** it's on and **which host** it is on that network. Getting that split right is what makes routing work.

#### The Format
An IPv4 address is 32 bits, written as four decimal numbers from 0 to 255 (each is one byte, or **octet**): `192.168.1.42`. Under the hood it's just a number:

```text
192      .168      .1        .42
11000000  10101000  00000001  00101010
```

#### Network Part and Host Part
The **prefix length** (or **subnet mask**) says how many of the leading bits name the network. `192.168.1.42/24` means "the first 24 bits are the network, the last 8 bits are the host." The same thing as a mask is `255.255.255.0`: 24 one-bits followed by 8 zero-bits.

- **Network address** (`192.168.1.0`): all host bits zero. It names the subnet; you don't assign it to a device.
- **Broadcast address** (`192.168.1.255`): all host bits one. "Everyone on this subnet."
- **Usable hosts** (`192.168.1.1` to `.254`): everything in between, 254 of them.

Your machine uses the mask for one critical decision: *is the destination on my subnet (send it directly, ARP for it) or somewhere else (send it to the gateway)?* A wrong mask means wrong answers, and that's one of the most common misconfigurations in the wild.

#### Private Ranges (RFC 1918)
Three ranges are reserved for private networks. They're not routed on the public internet, so anybody can reuse them internally, and your home router uses NAT (Section 19) to share one public address among them.

| Range | CIDR | Size | Typical use |
| :--- | :--- | :--- | :--- |
| `10.0.0.0` – `10.255.255.255` | `10.0.0.0/8` | ~16.7 million | Companies, cloud VPCs, labs |
| `172.16.0.0` – `172.31.255.255` | `172.16.0.0/12` | ~1 million | Docker's default networks, corporate |
| `192.168.0.0` – `192.168.255.255` | `192.168.0.0/16` | 65,536 | Home routers |

**Pro tip for picking a lab range:** avoid `192.168.0.0/24` and `192.168.1.0/24`. Every hotel and coffee shop uses them, so the day you VPN home from one, the two networks will overlap and routing gets confused. Pick something less common inside `10.0.0.0/8`, like `10.10.0.0/16` (which Part 6 uses).

#### Special Addresses Worth Recognizing
| Address / range | Meaning | When you'll see it |
| :--- | :--- | :--- |
| `127.0.0.0/8` (usually `127.0.0.1`) | Loopback: this machine | Local dev servers; `localhost` |
| `0.0.0.0` | "Any address" when listening; "no address yet" when sending | `ss` output; DHCP requests |
| `169.254.0.0/16` | Link-local (auto-assigned when DHCP fails) | A `169.254.x.x` address means "DHCP didn't answer" |
| `100.64.0.0/10` | Shared address space for carrier-grade NAT | Your ISP's CGNAT; also Tailscale's address range |
| `224.0.0.0/4` | Multicast | Discovery protocols, OSPF, streaming |
| `255.255.255.255` | Limited broadcast | DHCP discovery |
| `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` | Documentation (RFC 5737) | Examples in docs like this one |
| `198.18.0.0/15` | Benchmark testing | Lab traffic generators |
| `240.0.0.0/4` | Reserved | Should never appear |

`169.254.169.254` deserves a special mention: in every major cloud, it's the **metadata service** a VM queries to learn its own identity and credentials. It's link-local on purpose, so it can't be reached from outside the VM.

#### Two Odd but Useful Prefixes
- **`/32`** is a single host. You'll see it in routing tables and firewall rules: "just this one address."
- **`/31`** has only two addresses and no network/broadcast addresses; it's allowed for point-to-point links between two routers (RFC 3021), which saves addresses.

```bash
ip -4 -br addr
```
```text
lo       UNKNOWN  127.0.0.1/8
enp3s0   UP       10.10.10.23/24
docker0  DOWN     172.17.0.1/16
```

> **Try It Yourself (3 mins):** Find your own IPv4 address and prefix with `ip -4 -br addr`. Work out your network address, broadcast address and number of usable hosts. Then check yourself with Python's built-in `ipaddress` module:
> ```bash
> python3 -c "import ipaddress as i; n=i.ip_interface('10.10.10.23/24').network; print(n, n.broadcast_address, n.num_addresses-2)"
> ```

---

### 11. Subnetting and CIDR Without Tears

Subnetting is the skill that makes people nervous in interviews and certification exams. It's actually just counting in blocks. Once you see the method, you'll be able to do common cases in your head, and you'll *need* to when you plan a network (Section 29), write firewall rules, or pick a cloud VPC range.

#### Why Subnet at All?
Smaller broadcast domains, security boundaries a router can filter, a layout your brain can follow ("10.10.30.x is IoT"), and not wasting 254 addresses on a two-router link.

#### The Prefix Cheat Table
| Prefix | Mask | Addresses | Usable hosts | Think of it as |
| :--- | :--- | :--- | :--- | :--- |
| /8 | 255.0.0.0 | 16,777,216 | 16,777,214 | A huge private network |
| /16 | 255.255.0.0 | 65,536 | 65,534 | A whole site or VPC |
| /20 | 255.255.240.0 | 4,096 | 4,094 | A big cloud subnet |
| /22 | 255.255.252.0 | 1,024 | 1,022 | A large office floor |
| /23 | 255.255.254.0 | 512 | 510 | Two /24s glued together |
| /24 | 255.255.255.0 | 256 | 254 | The classic LAN |
| /25 | 255.255.255.128 | 128 | 126 | Half a /24 |
| /26 | 255.255.255.192 | 64 | 62 | A quarter |
| /27 | 255.255.255.224 | 32 | 30 | A small server segment |
| /28 | 255.255.255.240 | 16 | 14 | A tiny DMZ |
| /29 | 255.255.255.248 | 8 | 6 | A small ISP static block |
| /30 | 255.255.255.252 | 4 | 2 | Old-style point-to-point |
| /31 | 255.255.255.254 | 2 | 2 (point-to-point) | Router-to-router link |
| /32 | 255.255.255.255 | 1 | 1 | One host |

Two facts generate this whole table: **each extra prefix bit halves the size**, and **usable = addresses − 2** (network and broadcast). Memorize /24 through /30 and you can derive the rest.

#### The Block-Size Method (Four Steps)
1. **Find the interesting octet:** the one where the mask isn't 255 or 0. For /17–/24 it's the third octet; for /25–/32 it's the fourth.
2. **Block size = 256 − mask value in that octet.** (For /26, the mask octet is 192, so the block size is 64.)
3. **Subnets start at multiples of the block size** in that octet: 0, 64, 128, 192.
4. **Find which block your address falls in.** That start is the network address; the next block's start minus one is the broadcast.

#### Worked Example 1: `192.168.1.130/26`
- /26 → mask `255.255.255.192`, interesting octet is the 4th.
- Block size: 256 − 192 = **64**. Subnets start at .0, .64, .128, .192.
- 130 is between 128 and 191, so:
  - **Network:** `192.168.1.128`
  - **Broadcast:** `192.168.1.191`
  - **Usable:** `192.168.1.129` – `192.168.1.190` (62 hosts)
  - **Gateway (by convention):** usually the first usable, `.129`

#### Worked Example 2: `10.20.37.200/20`
- /20 → mask `255.255.240.0`, interesting octet is the 3rd.
- Block size: 256 − 240 = **16**. Third-octet blocks start at 0, 16, 32, 48 ...
- 37 falls in the block starting at 32, so:
  - **Network:** `10.20.32.0`
  - **Broadcast:** `10.20.47.255` (the next block starts at 48, so this one ends at 47.255)
  - **Usable:** `10.20.32.1` – `10.20.47.254` (4,094 hosts)

#### Worked Example 3: Are These Two Hosts on the Same Subnet?
A classic ticket: "Host A `192.168.5.10/27` can't reach host B `192.168.5.40/27`, but they're on the same switch!"

- /27 → block size 32. Blocks: .0–.31, .32–.63 ...
- A is in `.0/27`; B is in `.32/27`. **Different subnets.** Each will send traffic for the other to its gateway, and if there's no router for those subnets, nothing happens. Same switch, same VLAN, different subnets: they can't talk directly.

#### Worked Example 4: Carving Up a Range (VLSM)
You're given `172.16.8.0/22` (that's `172.16.8.0` – `172.16.11.255`, 1,024 addresses) and need: an office of 400 hosts, a lab of 100, guest Wi-Fi of 50, servers of 20, and a router-to-router link. **Variable Length Subnet Masking (VLSM)** means giving each segment the size it needs. Rule: **allocate the biggest first**, so the blocks line up cleanly.

| Need | Hosts | Smallest fit | Subnet | Usable range |
| :--- | :--- | :--- | :--- | :--- |
| Office | 400 | /23 (510) | `172.16.8.0/23` | `.8.1` – `.9.254` |
| Lab | 100 | /25 (126) | `172.16.10.0/25` | `.10.1` – `.10.126` |
| Guest Wi-Fi | 50 | /26 (62) | `172.16.10.128/26` | `.10.129` – `.10.190` |
| Servers | 20 | /27 (30) | `172.16.10.192/27` | `.10.193` – `.10.222` |
| Router link | 2 | /31 | `172.16.10.224/31` | `.10.224`, `.10.225` |
| *Spare* | | | `172.16.11.0/24` | Room to grow |

#### Supernetting: Going the Other Way
CIDR also lets you **summarize** routes. `10.10.0.0/24`, `10.10.1.0/24`, `10.10.2.0/24` and `10.10.3.0/24` together are exactly `10.10.0.0/22`, so a router elsewhere needs just one route to reach all four. That's why good address plans keep related subnets in a contiguous, aligned block.

#### Let the Computer Check You
```bash
ipcalc 10.20.37.200/20            # sudo apt install ipcalc
python3 -c "import ipaddress as i; [print(s) for s in i.ip_network('172.16.8.0/22').subnets(new_prefix=24)]"
```
Do it by hand first, then check. Within a week, /24 to /30 math will be automatic.

> **Try It Yourself (10 mins):** Solve these by hand, then verify with `ipcalc` or Python. (1) Network and broadcast of `10.1.1.77/28`. (2) Are `172.20.5.200/22` and `172.20.6.10/22` on the same subnet? (3) Split `10.50.0.0/24` into four equal subnets. *Answers: (1) `10.1.1.64` and `10.1.1.79`. (2) Yes: both are in `172.20.4.0/22` (`.4.0`–`.7.255`). (3) `.0/26`, `.64/26`, `.128/26`, `.192/26`.*

---

### 12. IPv6: The Address Space That Doesn't Run Out

IPv6 isn't "the future" anymore. Roughly half of the traffic reaching big services like Google now arrives over IPv6, mobile carriers lean on it heavily, and cloud providers now charge for public IPv4 addresses (AWS started doing so in 2024). If you build anything that faces the internet, you'll meet it. The good news: the concepts carry over, and some things are actually simpler.

#### The Address Format
An IPv6 address is 128 bits, written as eight groups of four hex digits:

```text
2001:0db8:0000:0000:0000:ff00:0042:8329
```
Two shortening rules make it bearable:

1. Drop leading zeros in each group: `2001:db8:0:0:0:ff00:42:8329`
2. Replace **one** run of all-zero groups with `::` : `2001:db8::ff00:42:8329`

You can only use `::` once per address (otherwise you couldn't tell how many zeros each one hides). In URLs, wrap IPv6 addresses in brackets: `http://[2001:db8::10]:8080/`.

`2001:db8::/32` is the IPv6 **documentation prefix**, the equivalent of `192.0.2.0/24`, so all examples here use it.

#### The Shape of an IPv6 Network
The standard subnet size is a **/64**: the first 64 bits are the network prefix, the last 64 bits identify the interface. That's 18 quintillion addresses per subnet, which sounds absurd until you realize it's what lets hosts pick their own addresses without collisions. Your ISP typically gives your home a **/56** or **/48** (via **DHCPv6 Prefix Delegation**), which is 256 or 65,536 separate /64 subnets. Subnetting in IPv6 is mostly "use the next /64."

#### Address Types You'll See
| Prefix | Type | Like IPv4's ... |
| :--- | :--- | :--- |
| `::1/128` | Loopback | `127.0.0.1` |
| `fe80::/10` | **Link-local**: every interface has one, always | `169.254.x.x`, but used constantly |
| `fc00::/7` (in practice `fd00::/8`) | **Unique Local Addresses (ULA)**: private | RFC 1918 ranges |
| `2000::/3` | **Global unicast**: public, routable | Public IPv4 |
| `ff00::/8` | Multicast | Multicast (IPv6 has no broadcast at all) |

**Link-local addresses** are important. Every IPv6 interface gets one automatically, and routers and neighbors use them to talk on the local link. Your default route usually points to the router's `fe80::` address. Because the same `fe80::` prefix exists on every interface, you must say which interface you mean: `ping fe80::1%enp3s0`.

#### SLAAC: Addresses Without a DHCP Server
With **SLAAC** (Stateless Address Autoconfiguration), a host configures itself:

1. It creates its link-local address and checks nobody else has it (**Duplicate Address Detection**).
2. It listens for (or asks for) a **Router Advertisement (RA)**, in which the router announces "the prefix here is `2001:db8:10:20::/64`, and I'm your gateway."
3. It builds a global address by combining that prefix with an interface ID it generates. Modern systems use random or stable-but-opaque IDs for privacy, and often add short-lived **temporary addresses** for outgoing connections.

That's why your laptop often has three or four IPv6 addresses at once. Totally normal. **DHCPv6** exists too, mainly for handing out DNS settings or when admins want central control; Android doesn't use DHCPv6 for addresses, so SLAAC is the safe default.

#### Neighbor Discovery Replaces ARP
IPv6's **Neighbor Discovery Protocol (NDP)** runs over ICMPv6 and does ARP's job (Neighbor Solicitation and Neighbor Advertisement) plus router discovery. Same idea, same `ip neigh` command to see it. One consequence: **blocking all ICMPv6 breaks IPv6 completely.** Firewalls must allow it.

#### Dual-Stack, NAT and Firewalls
Most networks run **dual-stack**: IPv4 and IPv6 at the same time. Apps try both and use whichever connects first (a technique called **Happy Eyeballs**). In IPv6, every device can have a globally routable address, so there's usually no NAT. So **your firewall does the protecting**, not NAT's accidental side effect (Section 24 writes rules covering both families at once).

```bash
ip -6 -br addr                      # Your IPv6 addresses (look for scope global vs link)
ip -6 route                         # Default route usually "via fe80::... dev ..."
ip -6 neigh                         # The NDP neighbor cache
ping -6 -c 3 example.com            # Reach something over IPv6
dig +short AAAA example.com         # The name's IPv6 address(es)
```

> [!TIP]
> **Lab networks can use ULA.** Generate a random `fd` prefix (for example `fd3a:9c41:7be2::/48`) so it won't collide with anyone else's, then hand out a /64 per VLAN. Part 6 stays IPv4-only for clarity, but the same plan works for IPv6 by giving each VLAN its own /64.

> **Try It Yourself (5 mins):** Run `ip -6 addr`. Find your link-local (`fe80::`) address and any global ones. Then shorten these by hand and check with Python: `2001:0db8:0000:0000:0001:0000:0000:0001` and `fd00:0000:0000:0010:0000:0000:0000:0001`.
> ```bash
> python3 -c "import ipaddress as i; print(i.ip_address('2001:0db8:0000:0000:0001:0000:0000:0001'))"
> ```
> *(Hint: only one `::` is allowed, and the longest run of zeros gets it: `2001:db8::1:0:0:1`.)*

---

### 13. Routing: Tables, Gateways and Longest-Prefix Match

Every device that speaks IP, including your laptop, has a **routing table**: a list of "to reach *this* range, send packets *there*." Routers are just machines that take that job seriously and forward packets for others. Read one routing table properly and the internet stops being magic.

#### Reading a Routing Table
```bash
ip route
```
```text
default via 10.10.10.1 dev enp3s0 proto dhcp src 10.10.10.23 metric 100
10.10.10.0/24 dev enp3s0 proto kernel scope link src 10.10.10.23 metric 100
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
```
- **Connected routes** (`proto kernel scope link`): created automatically when you add an address. "`10.10.10.0/24` is right here on `enp3s0`; just ARP and send."
- **The default route** (`default`, which means `0.0.0.0/0`): "for everything else, hand it to `10.10.10.1`." That next hop is your **default gateway**, and it must be on a connected subnet, since you reach it by ARP.
- **metric:** a tie-breaker when two routes are equally specific (lower wins). That's how a laptop prefers Ethernet over Wi-Fi when both are up.

#### Longest-Prefix Match: The One Rule
When several routes match a destination, **the most specific one (the longest prefix) wins**, no matter what order they're listed in. Suppose a router has:

| Route | Next hop |
| :--- | :--- |
| `0.0.0.0/0` | ISP `203.0.113.1` |
| `10.10.0.0/16` | Core router `10.0.0.2` |
| `10.10.30.0/24` | IoT firewall `10.0.0.6` |
| `10.10.30.42/32` | Quarantine box `10.0.0.9` |

A packet to `10.10.30.42` matches all four; the `/32` wins. A packet to `10.10.30.7` goes to the IoT firewall (`/24`). `10.10.99.5` goes to the core router (`/16`). `198.51.100.20` matches only the default.

```mermaid
flowchart TD
    P["Packet for 10.10.30.7"] --> Q{"Which routes match?"}
    Q --> R1["0.0.0.0/0 (0 bits)"]
    Q --> R2["10.10.0.0/16 (16 bits)"]
    Q --> R3["10.10.30.0/24 (24 bits)"]
    R3 --> W["Longest match wins: send to 10.0.0.6"]
```

Linux will tell you exactly what it would do for any destination, which is the fastest way to settle an argument:
```bash
ip route get 198.51.100.20
```
```text
198.51.100.20 via 10.10.10.1 dev enp3s0 src 10.10.10.23 uid 1000
```

#### Static Routes
A **static route** is one you add by hand. Typical case: a lab network `10.10.20.0/24` sits behind a router at `10.10.10.254`, not your normal gateway.
```bash
sudo ip route add 10.10.20.0/24 via 10.10.10.254          # Temporary (gone on reboot)
sudo ip route del 10.10.20.0/24
```
To make it permanent, add it to your network config (a `routes:` entry in Netplan, as in Section 30).

#### Turning a Linux Box into a Router
By default Linux drops packets that aren't addressed to it. One setting turns forwarding on:
```bash
sudo sysctl -w net.ipv4.ip_forward=1                                     # Now
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-router.conf     # And after reboot
```

#### The Return Path Trap
Routing is **one-way**: the reply needs its own route back. "Packets arrive at the server but the client never gets a reply" almost always means a missing return route, or a reply taking a different path through a firewall that never saw the request. Run `ip route get <client-ip>` *on the server*.

> **Try It Yourself (10 mins):** Build a router in namespaces: two "hosts" on different subnets and a router between them.
> ```bash
> for n in left router right; do sudo ip netns add $n; done
> sudo ip link add l0 type veth peer name r0
> sudo ip link add r1 type veth peer name x0
> sudo ip link set l0 netns left;  sudo ip link set r0 netns router
> sudo ip link set r1 netns router; sudo ip link set x0 netns right
> sudo ip -n left   addr add 10.1.1.10/24 dev l0
> sudo ip -n router addr add 10.1.1.1/24  dev r0
> sudo ip -n router addr add 10.2.2.1/24  dev r1
> sudo ip -n right  addr add 10.2.2.10/24 dev x0
> sudo ip -n left   link set l0 up; sudo ip -n router link set r0 up
> sudo ip -n router link set r1 up; sudo ip -n right  link set x0 up
> sudo ip -n left  route add default via 10.1.1.1
> sudo ip -n right route add default via 10.2.2.1
> sudo ip netns exec router sysctl -w net.ipv4.ip_forward=0   # Ensure off (new namespaces inherit host's setting, e.g. from Docker)
> sudo ip netns exec left ping -c 2 10.2.2.10        # Fails: forwarding is off
> sudo ip netns exec router sysctl -w net.ipv4.ip_forward=1
> sudo ip netns exec left ping -c 2 10.2.2.10        # Works
> ```
> Now delete the `right` host's default route and ping again. The request arrives, but the reply has no way home: the return-path trap, live. Clean up with `for n in left router right; do sudo ip netns del $n; done`.

---

### 14. Dynamic Routing in Plain English: OSPF and BGP

Static routes are fine for a home lab. Bigger networks need routers to **tell each other** what they can reach and to reroute around failures automatically: **dynamic routing protocols**. You may not configure them in your first job, but you'll hear about them constantly.

#### Inside One Organization: OSPF
**OSPF (Open Shortest Path First)** is the classic **interior** routing protocol, used inside a single organization's network.

The analogy: every router draws its own little piece of a subway map ("I connect to these stations, and here's how fast each line is") and shares it with every other router. Each router then assembles the full map and calculates the shortest path to everywhere (Dijkstra's algorithm, the same one from your algorithms class). If a link fails, the change floods out in moments and everyone recalculates.

- It's a **link-state** protocol: routers share the topology, not just finished answers.
- Each link has a **cost**, usually based on bandwidth; lower total cost wins.
- Big networks split into **areas** (with area 0 as the backbone) to keep the map manageable.
- Alternatives you'll hear about: **IS-IS** (popular with large ISPs) and, in older or smaller networks, RIP and Cisco's EIGRP.

#### Between Networks: BGP
**BGP (Border Gateway Protocol)** is how the *internet* routes. The internet is a network of networks (ISPs, clouds, universities, big companies), each an **Autonomous System (AS)** with a number (**ASN**). BGP is how they tell each other which address blocks they can deliver.

The analogy: BGP is less a map and more a set of business agreements with directions attached. An AS announces "I can deliver `198.51.100.0/24`, and the path goes through AS 64500, then AS 64511." Neighbors pass that along, adding themselves to the path. Each AS then chooses routes based on **policy** (who's a paying customer, who's a peer, who's cheaper) as much as distance.

- It's a **path-vector** protocol: routes carry the list of ASes they cross, which also prevents loops.
- It's built on trust, which is its weakness: if a network mistakenly (or maliciously) announces addresses it doesn't own, traffic can be pulled in the wrong direction. Famous incidents include YouTube's worldwide outage in 2008 after a bad announcement from Pakistan, and Facebook's 2021 outage, when a configuration change withdrew the routes to its own DNS servers.
- **RPKI** (Resource Public Key Infrastructure) lets address owners cryptographically sign which AS may announce their prefixes, and many large networks now reject invalid announcements.

Data centers also run BGP internally, and Kubernetes plugins such as **Calico** and **Cilium** can use it to advertise pod addresses to the physical network.

#### Trying It on Linux
**FRRouting (FRR)** is the open-source routing suite that runs OSPF, BGP and more on Linux; it's what many commercial "white box" routers run underneath. If you want to see OSPF form neighbors and fill routing tables, a few FRR containers in **Containerlab** on your own machine is the gentlest way.

> [!NOTE]
> **Private ASNs and safe practice.** Lab BGP uses private ASNs (64512–65534) and private or documentation prefixes, and never peers with a real provider. Announcing routes on the real internet is something you do only with your own registered resources and your provider's agreement.

> **Try It Yourself (5 mins):** Look up the network behind a public address from your own machine. Find your public IP (`curl -4 -s https://ifconfig.co`), then search it on `bgp.he.net` (Hurricane Electric's BGP toolkit). You'll see your ISP's ASN, the prefix it announces, and which networks it peers with. You're reading the internet's routing table.

---

### 15. ICMP, TTL and Traceroute

**ICMP (Internet Control Message Protocol)** is IP's feedback channel: the little error and status messages routers and hosts send back when something goes wrong (or when you ask). `ping` and `traceroute` are both built on it, and knowing what the messages mean turns vague failures into specific ones.

#### The Messages That Matter
| ICMP message (IPv4 type) | Meaning | What it tells you |
| :--- | :--- | :--- |
| Echo Request / Reply (8 / 0) | "Are you there?" / "Yes" | `ping` |
| Destination Unreachable (3) | Couldn't deliver | Code says why: no route, host down, port closed, admin prohibited, **fragmentation needed** |
| Time Exceeded (11) | TTL hit zero | Used by `traceroute` (or a routing loop) |
| Redirect (5) | "Use a better gateway" | Mostly ignored or disabled today |

ICMPv6 has equivalents, plus the Neighbor Discovery and Packet Too Big messages that IPv6 can't live without.

#### TTL: How Packets Avoid Living Forever
Every IP packet carries a **TTL (Time To Live)** in IPv4, called **Hop Limit** in IPv6. Each router decrements it by one; at zero, the router drops the packet and sends back "Time Exceeded." That's what stops a routing loop from circulating a packet forever (unlike Ethernet frames, Section 7).

Fun trick: Linux and macOS start at 64 and Windows at 128, so a reply with `ttl=117` is probably a Windows host 11 hops away.

#### How Traceroute Works
`traceroute` sends probes with TTL 1, then 2, then 3. The first router drops the TTL-1 probe and replies "Time Exceeded," revealing itself. The second router reveals itself on TTL 2, and so on, until the destination answers.

```mermaid
sequenceDiagram
    participant You
    participant R1 as Router 1
    participant R2 as Router 2
    participant Dst as Destination
    You->>R1: Probe with TTL 1
    R1-->>You: Time Exceeded (hop 1 is R1)
    You->>R1: Probe with TTL 2
    R1->>R2: Forwarded, TTL now 1
    R2-->>You: Time Exceeded (hop 2 is R2)
    You->>Dst: Probe with TTL 3 (via R1, R2)
    Dst-->>You: Reply (destination reached)
```

Linux `traceroute` sends UDP probes to high ports by default; Windows `tracert` uses ICMP echo. If a firewall eats one kind, try another:
```bash
traceroute -n example.com          # UDP probes
sudo traceroute -n -I example.com  # ICMP echo probes
sudo traceroute -n -T -p 443 example.com   # TCP SYN to port 443: passes most firewalls
mtr -n -rwc 100 example.com        # 100-round report with loss and latency per hop
```

#### Reading `mtr` Without Fooling Yourself
```text
HOST                     Loss%   Snt   Last   Avg  Best  Wrst
1. 10.10.10.1             0.0%   100    0.6   0.7   0.4   2.1
2. 100.64.0.1             0.0%   100    8.9   9.4   7.8  21.0
3. 198.51.100.17         38.0%   100   12.1  12.6  11.2  30.4
4. 203.0.113.9            0.0%   100   14.8  15.0  13.9  22.7
5. 192.0.2.80             0.0%   100   15.2  15.3  14.1  19.8
```
Hop 3 shows 38% loss, but hops 4 and 5 show none. That means **hop 3 is just rate-limiting the ICMP replies it generates** (routers deprioritize that chore); it's forwarding your traffic fine. **Real loss continues all the way to the last hop.**

Rows of `* * *` mean a hop didn't reply at all, which is common and usually harmless if later hops answer.

> [!IMPORTANT]
> **Don't block all ICMP.** It's tempting to "harden" a server by dropping every ICMP packet. That breaks Path MTU discovery (next section), makes IPv6 fail outright, and turns clear errors into silent timeouts. Allow at least echo, destination-unreachable, time-exceeded and, for IPv6, the neighbor-discovery and packet-too-big types. Rate-limit if you're worried.

> **Try It Yourself (5 mins):** Run `mtr -n -rwc 30 1.1.1.1` and `mtr -n -rwc 30 example.com`. Which hop is your router? Which is your ISP (try `100.64.x.x` or an address in your ISP's network)? Where does latency jump? A big jump usually means a long physical distance, like crossing an ocean.

---

### 16. MTU, Fragmentation and Path MTU Discovery

A classic head-scratcher: SSH connects, small pages load, pings work, but big downloads or TLS handshakes hang with no error. The culprit is very often **MTU**.

#### What MTU Is
The **MTU (Maximum Transmission Unit)** is the largest IP packet a link can carry in one frame. Standard Ethernet's is **1500 bytes**. Subtract the headers and you get the largest chunk of TCP data per packet, the **MSS (Maximum Segment Size)**:

```text
1500 MTU − 20 (IPv4 header) − 20 (TCP header) = 1460 bytes MSS
1500 MTU − 40 (IPv6 header) − 20 (TCP header) = 1440 bytes MSS
```

Many links have a *smaller* MTU because they wrap packets in something extra: PPPoE DSL/fiber connections (1492), VPNs and tunnels (WireGuard's default interface MTU is 1420), VXLAN overlays (1450 on a 1500 network). Data centers often use **jumbo frames** (9000) inside storage networks.

#### Fragmentation and Why We Avoid It
IPv4 routers can **fragment** a too-big packet into pieces, but that's slow and fragile (lose one piece, lose the packet), so modern stacks avoid it: TCP sets the **Don't Fragment (DF)** bit and instead discovers how big it can go. IPv6 goes further: **routers never fragment IPv6 packets at all**; only the sender can.

#### Path MTU Discovery (PMTUD)
1. The sender sends full-size packets with DF set.
2. A router whose next link is smaller drops the packet and sends back an ICMP "Fragmentation Needed" (IPv4) or "Packet Too Big" (IPv6) message saying what size would fit.
3. The sender lowers its packet size for that destination and retransmits.

It's elegant, and it has one fatal dependency: **that ICMP message has to get back.** If a firewall somewhere blocks ICMP, the sender never learns, keeps sending big packets, and they vanish. Small packets (pings, SSH keystrokes, the start of a handshake) get through; big ones (file data, certificates) don't. That's a **PMTUD black hole**, and it's exactly the symptom from the top of this section.

#### Finding the Real MTU
`ping` with DF set and a chosen size tells you what fits. Subtract the IP + ICMP header size: **28 bytes** for IPv4 (20 + 8) or **48 bytes** for IPv6 (40 + 8). Pass `-4` when testing 1472 bytes—otherwise on a dual-stack network `ping` may pick IPv6, turning 1472 into a 1520-byte packet that fails even on a normal 1500-MTU link:
```bash
ping -4 -c 2 -M do -s 1472 example.com  # IPv4: 1472 + 28 = 1500 (full Ethernet packet)
ping -6 -c 2 -M do -s 1452 example.com  # IPv6: 1452 + 48 = 1500
ping -4 -c 2 -M do -s 1392 example.com  # IPv4: 1392 + 28 = 1420 (WireGuard-sized)
ip link show wg0 | grep -o 'mtu [0-9]*' # An interface's configured MTU
tracepath -n example.com                # Reports the path MTU hop by hop
```
An IPv4 `message too long` error at `-s 1472` indicates a size limit. Silence alone is inconclusive because packets or replies can be filtered or lost. (On macOS use `ping -D -s 1472` for IPv4. On Windows use `ping -4 -f -l 1472`.)

#### Fixes
- **Allow the ICMP** that PMTUD needs (Section 15). This is the real fix.
- **Lower the MTU** on the tunnel or interface that adds overhead.
- **Clamp the TCP MSS** on the router, so TCP connections passing through negotiate small-enough segments from the start. Every home router does this on PPPoE links. In nftables (Section 24):
  ```text
  table inet mangle {
    chain forward {
      type filter hook forward priority mangle;
      tcp flags syn tcp option maxseg size set rt mtu
    }
  }
  ```

> **Try It Yourself (5 mins):** Suppose an IPv4 path passes a 1464-byte ping payload but rejects 1472 bytes as too large. Try bisection on paper. Pick the midpoint, rounding down. If it passes, replace the lower bound. If it is too large, replace the upper bound. Stop when they differ by one byte. Assume payloads through 1469 bytes pass. Which sizes do you test? Add 28 bytes for ordinary IPv4 and ICMP headers to estimate the path MTU.
>
> **Check:** 1468 passes, 1470 fails and 1469 passes, giving 1497 bytes. A single eight-byte step would have underestimated the limit.
>
> **Then try it live:** bisect the same way against a public site with `ping -4 -M do -s <size>` (or `ping -6 -M do -s <size>` and 48 bytes of headers for IPv6), and compare your answer with `tracepath -n example.com`. If you have a VPN, repeat with it connected and watch the tunnel overhead eat into the size.

---

## Part 4: Layer 4 and Up: Connections, Names and the Web

IP gets a packet to the right machine. Now we need the right *program*, a reliable conversation, a way to share one public address, automatic configuration, human-friendly names and encryption. This part covers the protocols your code actually touches.

### 17. TCP: Reliable Conversations

**TCP (Transmission Control Protocol)** turns IP's "best effort, may lose, may reorder" packets into a reliable, ordered byte stream. HTTP/1.1 and HTTP/2, SSH, databases, email: all TCP. When your app says "connection refused," "connection reset" or "timed out," it's TCP talking.

#### The Three-Way Handshake
Before any data flows, the two sides agree to talk and pick starting **sequence numbers**:

```mermaid
sequenceDiagram
    participant C as Client 10.10.10.23
    participant S as Server 10.10.20.10:443
    C->>S: SYN (seq = x)
    S->>C: SYN-ACK (seq = y, ack = x+1)
    C->>S: ACK (ack = y+1)
    Note over C,S: Connection ESTABLISHED, data flows both ways
    C->>S: FIN (done sending)
    S->>C: ACK, then its own FIN
    C->>S: ACK (client waits in TIME-WAIT)
```

That handshake is also your best debugging signal:

- **SYN, then SYN-ACK:** the port is open and something is listening.
- **SYN, then RST:** the host is up but nothing listens there. Your app reports **"connection refused."** Fast failure.
- **SYN, then silence:** something (usually a firewall) dropped it. Your app waits, retries, and eventually reports **"timed out."** Slow failure.

*Refused* points at the server process; *timeout* points at the path or a firewall.

#### How TCP Stays Reliable
- **Sequence numbers** label every byte, so the receiver can reorder and detect gaps.
- **Acknowledgments (ACKs)** tell the sender what has arrived. Missing data is **retransmitted**.
- **Flow control:** each side advertises a **receive window**, "I have room for this many more bytes," so a fast sender can't drown a slow receiver.
- **Congestion control:** the sender also keeps its own **congestion window**, starting small (**slow start**), growing while things go well, and backing off sharply when it sees loss, which it treats as a sign the network is overloaded. Linux uses **CUBIC** by default; Google's **BBR** estimates bandwidth and round-trip time instead. That's why packet loss hurts throughput so much.

The practical consequence: TCP throughput is limited by **latency** as well as bandwidth. A connection across an ocean (high round-trip time) needs a large window to fill a fast link, which is why `iperf3 -P 4` (four parallel streams) often beats one stream on long paths.

#### Connection States You'll See in `ss`
```bash
ss -tan | awk 'NR>1 {print $1}' | sort | uniq -c   # Count connections by state
```
| State | Meaning | Worry if ... |
| :--- | :--- | :--- |
| `LISTEN` | Waiting for connections | It's missing (your service isn't up) |
| `ESTAB` | Open and working | Thousands from one client (connection leak) |
| `SYN-SENT` | We sent SYN, no answer yet | It's stuck: a firewall is dropping |
| `TIME-WAIT` | Closed recently; waiting out stray packets | Huge numbers on a busy client: reuse connections |
| `CLOSE-WAIT` | Other side closed; *our app* hasn't | It piles up: your code isn't closing sockets |

`CLOSE-WAIT` piling up is a bug in your program, not the network, and that's a satisfying thing to be able to say in a meeting.

> **Try It Yourself (5 mins):** Watch a handshake and a refusal. In one terminal: `sudo tcpdump -i lo -nn 'tcp port 8000 or tcp port 8001'`. In another: `python3 -m http.server 8000 &`, then `curl -s localhost:8000 > /dev/null` and `curl localhost:8001`. You'll see SYN, SYN-ACK, ACK for the first, and SYN then RST for the second ("Connection refused"). Stop the server with `kill %1`.

---

### 18. UDP, QUIC, Ports and Sockets

Not everything wants TCP's guarantees. Sometimes a late packet is worse than a lost one, and sometimes you'd rather build your own reliability. Enter UDP, and its modern superstar, QUIC. Then we'll pin down what a "port" and a "socket" really are.

#### UDP: Fire and Forget
**UDP (User Datagram Protocol)** adds just ports and a checksum to IP: an 8-byte header, no handshake, no retransmissions, no ordering. Each send is one independent **datagram**. That's perfect for:

- **DNS** (one tiny question, one tiny answer; just ask again if it's lost),
- **Voice, video and games** (a 200 ms-late audio packet is useless; skip it),
- **DHCP**, **NTP** (time sync), **syslog**, streaming telemetry,
- **VPNs** like WireGuard, which tunnel TCP inside UDP and let the inner TCP handle reliability.

Because UDP has no connection, "is the port open?" is harder to test: silence could mean "open and ignoring you" or "dropped." Test with the actual protocol (`dig @server` for DNS) instead.

#### QUIC: TCP's Replacement for the Web
**QUIC**, standardized in 2021 and the basis of **HTTP/3**, runs over UDP port 443 and rebuilds reliability, congestion control and encryption in user space:

- **TLS 1.3 is built in.** Connection setup and encryption happen together, so a new connection usually takes one round trip, and a repeat one can send data immediately.
- **Independent streams.** In TCP, one lost packet stalls everything behind it (**head-of-line blocking**). QUIC multiplexes streams so a loss only delays the stream it belongs to.
- **Connection migration.** A QUIC connection has an ID that isn't tied to your IP, so your phone can switch from Wi-Fi to cellular without the download restarting.

Browsers already use QUIC with most major sites, and quietly fall back to TCP if UDP 443 is blocked.

#### Ports: Which Program Gets It
A **port** is a 16-bit number (0–65535) that identifies a program endpoint on a host. Both TCP and UDP have their own separate sets.

- **0–1023: well-known.** Binding to them on Linux traditionally requires root.
- **1024–49151: registered** (assigned to specific applications by IANA, loosely).
- **Ephemeral ports:** random source ports your OS picks for outgoing connections (32768–60999 on Linux).

| Port | Proto | Service | | Port | Proto | Service |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 22 | TCP | SSH | | 443 | TCP/UDP | HTTPS / HTTP/3 |
| 25, 587 | TCP | SMTP mail | | 853 | TCP | DNS over TLS |
| 53 | UDP/TCP | DNS | | 3306 | TCP | MySQL / MariaDB |
| 67, 68 | UDP | DHCP | | 5432 | TCP | PostgreSQL |
| 80 | TCP | HTTP | | 6379 | TCP | Redis |
| 123 | UDP | NTP | | 51820 | UDP | WireGuard (default) |

#### Sockets: The Five-Tuple
A **socket** is the OS object your program reads and writes. A TCP connection is uniquely identified by its **five-tuple**: protocol, source IP, source port, destination IP, destination port. That's how one web server on port 443 can hold thousands of simultaneous connections: each one differs in the client's IP or port.

```bash
sudo ss -tulpn                         # Listening sockets with process names
```
```text
Netid State  Local Address:Port  Peer Address:Port Process
udp   UNCONN 127.0.0.53%lo:53         0.0.0.0:*    users:(("systemd-resolve",pid=612,fd=13))
tcp   LISTEN 0.0.0.0:22               0.0.0.0:*    users:(("sshd",pid=901,fd=3))
tcp   LISTEN 127.0.0.1:5432           0.0.0.0:*    users:(("postgres",pid=1188,fd=6))
tcp   LISTEN [::]:443                 [::]:*       users:(("nginx",pid=1320,fd=7))
```
**Read the Local Address carefully.** `0.0.0.0:22` and `[::]:443` listen on every interface, reachable from the network (subject to firewalls). `127.0.0.1:5432` listens only on loopback: other machines *cannot* reach this Postgres no matter what the firewall says. "My container works locally but not from my laptop" is very often an app bound to `127.0.0.1` instead of `0.0.0.0`.

> **Try It Yourself (5 mins):** Use `nc` (netcat) to build a tiny UDP chat with yourself. Terminal 1: `nc -u -l 9999`. Terminal 2: `nc -u 127.0.0.1 9999`, then type. While it runs, look at both sockets with `ss -uanp | grep 9999`. Try the same with TCP by dropping `-u`.

---

### 19. NAT, PAT, Port Forwarding and CGNAT

**NAT (Network Address Translation)** is how your whole household (laptops, phones, TV, fridge) shares one public IPv4 address. It saved IPv4 from running out in the 1990s, and it's also the reason you can't simply connect to a game server running on your friend's laptop. Every engineer hits NAT eventually.

#### How Your Router Does It
What home routers actually do is **PAT (Port Address Translation)**, also called NAT overload or **masquerading**: they rewrite both address *and* port.

1. Your laptop `10.10.10.23:51544` sends to `198.51.100.20:443`.
2. The router rewrites the source to its public address and a free port: `203.0.113.10:40001`, and records the mapping in its **connection-tracking table**.
3. The reply comes back to `203.0.113.10:40001`; the router looks up the mapping and rewrites the destination back to `10.10.10.23:51544`.

| Inside (private) | Outside (public) | Remote |
| :--- | :--- | :--- |
| `10.10.10.23:51544` | `203.0.113.10:40001` | `198.51.100.20:443` |
| `10.10.10.31:60112` | `203.0.113.10:40002` | `198.51.100.20:443` |

On Linux, the table is visible with `sudo conntrack -L` (from the `conntrack` package), and the rule that turns a box into a NAT router is one line of nftables (Section 24 builds the full firewall):
```text
table ip nat {
  chain postrouting {
    type nat hook postrouting priority srcnat;
    oifname "enp1s0" masquerade      # Rewrite sources going out the WAN port
  }
}
```

#### The Side Effect: Inbound Doesn't Work
Mappings are created by *outgoing* traffic, so an unsolicited inbound packet has no entry and is dropped. That feels like a firewall, but it's an accident of design, not a policy (real firewalls are Section 24).

#### Port Forwarding (DNAT)
To host something at home, you create a static mapping, **port forwarding** (technically **destination NAT**): "anything arriving at `203.0.113.10:8443` goes to `10.10.20.10:443`."
```text
table ip nat {
  chain prerouting {
    type nat hook prerouting priority dstnat;
    iifname "enp1s0" tcp dport 8443 dnat to 10.10.20.10:443
  }
}
```
Note that DNAT happens *before* the `forward` firewall hook: on a default-deny router (like the one in Section 32), you also need a `forward` rule allowing traffic to the *translated* destination (`iifname "enp1s0" ip daddr 10.10.20.10 tcp dport 443 accept`), or the forwarded packets will silently drop.

Forwarding a port exposes that service to the whole internet, and automated scanners will find it within hours. Forward only what you must, keep it patched, and prefer a VPN (Section 26) or a reverse tunnel (Section 27) for personal access. Also turn off **UPnP** on your router unless you need it: it lets any device on your network open ports for itself.

> [!NOTE]
> **Hairpin NAT.** Ever noticed that your forwarded port works from outside but not from inside your own house using the public IP? The router has to "hairpin" the traffic back inward, and many don't. Use local DNS (Section 31) so inside clients get the private address instead.

#### CGNAT: NAT on Top of NAT
Many ISPs, especially mobile and fiber providers short on IPv4, put customers behind **carrier-grade NAT**: your router's "public" WAN address is actually from `100.64.0.0/10`, and the ISP NATs again. Port forwarding can't work (you don't control the outer NAT), peer-to-peer apps struggle, and one customer's abuse block hits everyone sharing the address.

**How to tell:** compare your router's WAN address to what the internet sees.
```bash
curl -4 -s https://ifconfig.co      # What the internet sees
# If your router's WAN page shows 100.64.x.x (or anything different), you're behind CGNAT.
```
Escape hatches: use IPv6 (no NAT), ask your ISP for a public IPv4 (sometimes for a fee), or use outbound-initiated tools like mesh VPNs and reverse tunnels, which work through any number of NAT layers.

> **Try It Yourself (3 mins):** Log in to your home router's admin page and find its WAN address. Compare it to `curl -4 -s https://ifconfig.co`. Same? You have a public IPv4. Different, or `100.64.x.x`? CGNAT. While you're there, check whether UPnP is on and which ports are forwarded.

---

### 20. DHCP: Addresses on Autopilot

Plug in a laptop and it just gets an address, a gateway and DNS servers. That's **DHCP (Dynamic Host Configuration Protocol)**. You'll run your own DHCP server in Part 6, and "no DHCP" is a classic troubleshooting branch (that `169.254.x.x` address again).

#### DORA
A new client has no address and doesn't know where the server is, so it starts with a broadcast:

```mermaid
sequenceDiagram
    participant C as New client (no IP yet)
    participant S as DHCP server 10.10.10.1
    C->>S: Discover (broadcast from 0.0.0.0 to 255.255.255.255)
    S->>C: Offer: 10.10.10.57, lease 12h, gateway, DNS
    C->>S: Request: I'll take 10.10.10.57 (broadcast)
    S->>C: Ack: it's yours until the lease expires
```

**D**iscover, **O**ffer, **R**equest, **A**cknowledge: **DORA**. The Request is broadcast too, so any other DHCP servers that offered know they weren't chosen. DHCP uses UDP: servers listen on port 67, clients on 68.

#### What DHCP Hands Out
- The **address** and **subnet mask**,
- The **lease time** (the client renews at about half of it),
- **Options**: default gateway (option 3), DNS servers (option 6), domain search name (option 15), NTP servers, and more.

#### Reservations, Relays and Rogues
- **Reservation (static lease):** "this MAC always gets `10.10.20.10`." Fixed addresses, managed centrally.
- **DHCP relay:** broadcasts don't cross routers, so when one central server serves many VLANs, the router forwards DHCP requests to it (Cisco calls this `ip helper-address`). In Part 6 the router *is* the DHCP server, so no relay is needed.
- **Rogue DHCP server:** a consumer router plugged in backwards starts handing out its own addresses. Managed switches block this with **DHCP snooping**.

```bash
sudo tcpdump -i any -nn -v 'udp port 67 or udp port 68'   # Watch DHCP happen
nmcli device show enp3s0 | grep -E 'IP4|DHCP4'              # What DHCP gave you (NetworkManager)
networkctl status enp3s0                                     # Same, on systemd-networkd systems
```

> [!TIP]
> **`169.254.x.x` means "I asked, nobody answered."** Check the cable or Wi-Fi association, the VLAN on the switch port, and whether the DHCP server is running and has free addresses in its pool, in that order.

> **Try It Yourself (3 mins):** Start the `tcpdump` above, then reconnect your network (`nmcli connection down <name> && nmcli connection up <name>`, or toggle Wi-Fi). Spot the four DORA packets, the offered address and the lease time. Then look at your lease with `nmcli device show`.

---

### 21. DNS in Depth

Ops people have a running joke: *"It's not DNS. There's no way it's DNS. It was DNS."* Nearly everything depends on name resolution, and caching makes failures inconsistent. Learn DNS well and you'll solve a remarkable fraction of mysterious outages.

#### The Resolution Path
**DNS (Domain Name System)** is a distributed, hierarchical, heavily cached database. When your laptop looks up `www.example.com` with nothing cached:

```mermaid
sequenceDiagram
    participant App as Your app (stub resolver)
    participant R as Recursive resolver
    participant Root as Root server
    participant TLD as .com TLD server
    participant Auth as example.com authoritative
    App->>R: A record for www.example.com?
    R->>Root: www.example.com?
    Root-->>R: Ask the .com servers (referral)
    R->>TLD: www.example.com?
    TLD-->>R: Ask example.com's name servers (referral)
    R->>Auth: www.example.com?
    Auth-->>R: 192.0.2.80, TTL 3600
    R-->>App: 192.0.2.80 (now cached for an hour)
```

1. Your OS's **stub resolver** (on many Linux systems that's `systemd-resolved` at `127.0.0.53`) checks `/etc/hosts` and its cache, then asks a **recursive resolver**: your router, your ISP's, or a public one like `1.1.1.1`, `8.8.8.8` or `9.9.9.9`.
2. The recursive resolver does the legwork: it asks a **root server**, which refers it to the **TLD** (top-level domain) servers for `.com`, which refer it to the domain's **authoritative** name servers, which hold the real answer.
3. Every answer is cached along the way for its **TTL** (time to live, in seconds).

#### Record Types You'll Actually Use
| Type | Holds | Example |
| :--- | :--- | :--- |
| `A` | IPv4 address | `www → 192.0.2.80` |
| `AAAA` | IPv6 address | `www → 2001:db8::80` |
| `CNAME` | Alias to another name | `shop → shops.example-host.net` |
| `MX` | Mail servers, with priority | `10 mail.example.com` |
| `TXT` | Free text: SPF, domain verification, DKIM | `"v=spf1 include:... -all"` |
| `NS` | The zone's authoritative name servers | `ns1.example.com` |
| `PTR` | Reverse lookup: IP → name | `80.2.0.192.in-addr.arpa → www.example.com` |
| `CAA` | Which certificate authorities may issue for this domain | `0 issue "letsencrypt.org"` |
| `HTTPS` / `SVCB` | Connection hints such as HTTP/3 support | Used by modern browsers |

#### TTLs and Caching: The Source of "It Works for Me"
A TTL of 3600 means resolvers may keep using an answer for an hour, even after you change it. That's why DNS changes seem to "propagate" slowly: nothing propagates; caches expire. Pro move: **lower the TTL (say to 300) a day before a planned migration**, make the change, then raise it again. Failed lookups are cached too (**negative caching**, governed by the SOA), so querying a name *before* you create it can make it seem missing for a while afterward.

#### `dig`: Your DNS X-Ray
```bash
dig www.example.com                     # Full answer; note the TTL and the SERVER line
dig +short www.example.com AAAA         # Just the answer
dig @1.1.1.1 www.example.com            # Ask a specific resolver (bypass your local one)
dig @ns1.example.com www.example.com    # Ask the authoritative server directly: the truth
dig +trace www.example.com              # Do the whole root → TLD → authoritative walk yourself
dig -x 192.0.2.80                       # Reverse (PTR) lookup
dig example.com MX +short               # Mail servers
resolvectl query www.example.com        # What your OS resolver returns (systemd-resolved)
resolvectl flush-caches                 # Clear the local cache
```
The debugging pattern: **compare what your machine gets, what a public resolver gets, and what the authoritative server says.** If the authoritative server is right but your machine is wrong, it's a cache, a local override in `/etc/hosts`, or split DNS. If the authoritative server is wrong, fix the zone.

#### Private and Encrypted DNS
- **Split-horizon DNS:** internal resolvers return private addresses for internal names (`nas.home.arpa → 10.10.20.10`). Part 6 sets this up. `home.arpa` is the special-use domain reserved for home networks (RFC 8375), and safer than inventing `.lan` or `.local` (`.local` belongs to multicast DNS, the protocol behind Apple Bonjour).
- **DNS over TLS (DoT, port 853)** and **DNS over HTTPS (DoH)** encrypt queries between you and your resolver, so the coffee-shop network can't read or tamper with them. Browsers and phones support them; so does `systemd-resolved` (`DNSOverTLS=yes` paired with a DoT upstream like `DNS=1.1.1.1#cloudflare-dns.com`, or `DNSOverTLS=opportunistic` if you rely on DHCP resolvers that may not support DoT).

> **Try It Yourself (5 mins):** Run `dig +trace www.wikipedia.org` and follow the referrals. Then run `dig www.wikipedia.org` twice and watch the TTL count down between runs: that's caching. Finally, add `127.0.0.1 example.com` to `/etc/hosts`, run `curl -4 -sSI example.com` (`-4` stops dual-stack systems from falling back to IPv6 DNS, and `-S` shows the error), and see it fail locally (then remove the line). You've just simulated the most common "it works on my machine" DNS bug.

---

### 22. HTTP, HTTPS and TLS at a High Level

Most of the traffic your code generates is HTTP, almost always wrapped in TLS. You don't need to implement either, but you need to read a request, recognize what each failure means, and know what a certificate actually proves.

#### HTTP in One Screen
**HTTP** is a request/response protocol. A client sends a method, a path, headers and maybe a body; the server sends back a status code, headers and a body.
```bash
curl -v http://example.com/ 2>&1 | head -20
```
```text
* Connected to example.com (192.0.2.80) port 80
> GET / HTTP/1.1
> Host: example.com
> User-Agent: curl/8.x
>
< HTTP/1.1 200 OK
< Content-Type: text/html
< Cache-Control: max-age=3600
```
Lines with `>` are what you sent; `<` is what came back. The `Host` header is what lets one IP serve thousands of websites.

| Status family | Meaning | Common ones |
| :--- | :--- | :--- |
| 2xx | Success | 200 OK, 201 Created, 204 No Content |
| 3xx | Go elsewhere | 301/308 permanent, 302/307 temporary, 304 not modified |
| 4xx | *Your* request is wrong | 400, 401 unauthenticated, 403 forbidden, 404, 429 rate limited |
| 5xx | *The server* failed | 500, 502 bad gateway, 503 unavailable, 504 gateway timeout |

A **502 or 504** from a load balancer means *it* is fine but the app behind it isn't answering, which is a networking clue: check that the backend is listening and reachable from the load balancer.

**Versions:** HTTP/1.1, **HTTP/2** (many requests multiplexed over one TCP connection) and **HTTP/3** (over QUIC, Section 18).

#### TLS: The S in HTTPS
**TLS (Transport Layer Security)** wraps a connection in encryption and proves the server's identity. In a TLS 1.3 handshake, in essence:

1. The client says hello, lists what it supports, sends a key share, and names the site it wants (**SNI**, Server Name Indication, so a shared IP knows which certificate to present).
2. The server answers with its key share and its **certificate**, plus a signature proving it holds the matching private key.
3. Both sides derive the same session keys, and everything after that is encrypted. One round trip in total.

A **certificate** binds a domain name to a public key and is signed by a **certificate authority (CA)** your OS or browser already trusts, usually through an **intermediate** certificate (the **chain**). Validation checks: the chain leads to a trusted root, the name matches, and it hasn't expired. **Let's Encrypt** issues free, automated certificates, and automation is now essential: the industry has agreed to shrink maximum certificate lifetimes in steps over the next few years, down to 47 days by 2029.

```bash
curl -vI https://example.com 2>&1 | grep -E 'SSL connection|subject:|issuer:|expire date'
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

| Error | Usually means |
| :--- | :--- |
| `certificate has expired` | Renewal automation broke (or the client's clock is wrong) |
| `hostname mismatch` / `no alternative certificate subject name matches` | You connected by IP or the wrong name |
| `unable to get local issuer certificate` | Server didn't send its intermediate, or a private CA isn't trusted |
| Handshake hangs midway | Often MTU (Section 16): certificates are big packets |

> [!CAUTION]
> **Never "fix" TLS errors with `curl -k` or `verify=False` in real code.** It turns off the exact check that stops someone in the middle from impersonating the server. Fix the certificate or trust your private CA properly instead.

> **Try It Yourself (3 mins):** Run `curl -v https://example.com -o /dev/null` and find, in order: the DNS result, the TCP connection, the TLS version and cipher, the certificate subject and issuer, the HTTP request, and the status code. That one command walks you up the whole stack, which makes it the best single debugging command in this guide.

---

## Part 5: Segment, Protect, Connect

You now know how packets move. This part is about controlling *where they're allowed* to move and building private paths across networks you don't control: VLANs, firewalls, VPNs, tunnels and cloud networks. It's also the toolkit for the build in Part 6.

### 23. VLANs in Depth

A **VLAN (Virtual LAN)** lets one physical switch act like several separate switches. Ports in VLAN 30 can't reach ports in VLAN 10 at Layer 2 at all; they're separate broadcast domains. To get between them, traffic must go through a router, which is exactly where you want a firewall.

#### Why Segment?
**IoT devices** get few updates and phone home constantly, so keep a compromised bulb away from your laptop. **Guests** need internet, not your NAS. **Servers** deserve a zone with tight rules. And smaller broadcast domains mean less chatter and a smaller blast radius.

#### 802.1Q Tagging
When frames from several VLANs share one cable, the switch inserts a 4-byte **802.1Q tag** after the source MAC. It contains a 12-bit **VLAN ID** (1–4094 usable) and a 3-bit priority field. The EtherType becomes `0x8100`, and the receiving device strips the tag.

#### Access Ports, Trunk Ports and the Native VLAN
- **Access port:** belongs to one VLAN; frames are untagged. Plug in a laptop, printer or camera here. The device has no idea VLANs exist.
- **Trunk port:** carries many VLANs, each frame tagged. Used between switches, to a router, to a hypervisor, or to a Wi-Fi access point that maps each SSID to a VLAN.
- **Native VLAN:** the one VLAN on a trunk whose frames travel *untagged*. Default is often VLAN 1. Best practice: set the native VLAN to an unused ID (or tag everything) and don't put devices on VLAN 1, which closes off a class of "VLAN hopping" tricks.

#### Inter-VLAN Routing
Two common designs:

1. **Router-on-a-stick:** one trunk link to a router, with one virtual subinterface per VLAN, each holding that VLAN's gateway address. Simple and cheap, and the router is a natural firewall. Part 6 uses this.
2. **Layer-3 switch:** the switch routes between VLANs itself using **SVIs** (switched virtual interfaces). Much faster for heavy east-west traffic; filtering is with switch ACLs, which are less expressive than a real firewall.

```mermaid
flowchart TD
    GW["Linux router gw1: vlan10 .1, vlan20 .1, vlan30 .1, vlan40 .1"]
    SW["Managed switch"]
    GW ---|"Trunk: tagged 10, 20, 30, 40"| SW
    SW ---|"Access VLAN 10"| L["Laptop (trusted)"]
    SW ---|"Access VLAN 20"| N["NAS (servers)"]
    SW ---|"Access VLAN 30"| C["Camera (IoT)"]
    SW ---|"Trunk: tagged 10, 30, 40"| AP["Wi-Fi AP: one SSID per VLAN"]
```

#### VLANs on Linux
```bash
sudo ip link add link enp2s0 name vlan10 type vlan id 10   # Tagged subinterface for VLAN 10
sudo ip addr add 10.10.10.1/24 dev vlan10
sudo ip link set enp2s0 up && sudo ip link set vlan10 up
ip -d link show vlan10                                     # -d shows "vlan protocol 802.1Q id 10"
sudo tcpdump -i enp2s0 -nn -e vlan                         # Tagged frames on the parent
```
Linux bridges can also be VLAN-aware (`ip link add br0 type bridge vlan_filtering 1`, then `bridge vlan add ...`), which is how hypervisors like Proxmox put VMs on different VLANs.

#### What a Switch Config Says
Every vendor's syntax differs, but every switch needs the same three facts: which ports are access ports in which VLAN, which ports are trunks, and which VLANs each trunk carries. In Cisco-style syntax:
```text
interface GigabitEthernet0/1
 description uplink-to-gw1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40
 switchport trunk native vlan 999
interface GigabitEthernet0/5
 description camera-garage
 switchport mode access
 switchport access vlan 30
```
On small web-managed switches the same thing is a grid: each VLAN row, each port marked **T** (tagged), **U** (untagged) or excluded, plus a **PVID** per port (the VLAN untagged incoming frames belong to).

> **Try It Yourself (5 mins):** In a VM or namespace, create `dummy0` (`sudo ip link add dummy0 type dummy`), add VLAN 10 and VLAN 20 subinterfaces on it, give each an address, and inspect them with `ip -d link`. Delete with `sudo ip link del dummy0`.

---

### 24. Firewalls: Stateful Filtering, Zones, nftables and Security Groups

A **firewall** decides which packets may pass. Done well, it's the difference between "a vulnerable service was running" and "a vulnerable service was running, but nobody could reach it."

#### Stateless vs Stateful
A **stateless** filter judges each packet alone, so you need rules for both directions. A **stateful** firewall tracks connections (Linux's **conntrack**): allow the outgoing request, and the replies are automatically allowed as `established`. Almost every rule set starts with:
```text
ct state established,related accept
```
**Default deny** is the other foundation: drop everything, then allow specific flows. A firewall that allows everything and blocks a few known-bad things will always be one step behind.

#### Zones
Think in **zones** (WAN, trusted, servers, IoT, guest, VPN) and write rules as "zone A may reach zone B on these ports." Each VLAN from Section 23 becomes a zone; the matrix in Section 29 is the whole policy on one page.

#### nftables, the Linux Firewall
**nftables** (`nft`) replaced iptables as the modern Linux packet filter. Vocabulary: **tables** hold **chains**; base chains attach to a **hook** (`input` for traffic to this machine, `forward` for traffic routed through it, `output` for traffic it sends, plus `prerouting`/`postrouting` for NAT) and have a default **policy**. The `inet` family handles IPv4 and IPv6 together. A host firewall for a server:
```text
#!/usr/sbin/nft -f
flush ruleset
table inet filter {
  chain input {
    type filter hook input priority filter; policy drop;
    ct state established,related accept
    ct state invalid drop
    iif "lo" accept
    meta l4proto { icmp, ipv6-icmp } accept
    tcp dport { 22, 443 } accept
  }
}
```
```bash
sudo nft -c -f /etc/nftables.conf    # Check syntax without applying
sudo nft -f /etc/nftables.conf       # Apply
sudo nft list ruleset                # Show what's loaded
sudo systemctl enable nftables       # Load at boot (Debian/Ubuntu)
```

#### Friendlier Front Ends
- **ufw** (Ubuntu): `sudo ufw allow OpenSSH`, `sudo ufw allow from 10.10.10.0/24 to any port 5432 proto tcp`, `sudo ufw enable`. Perfect for single servers.
- **firewalld** (Fedora, RHEL): zone-based out of the box; `sudo firewall-cmd --zone=public --add-service=https --permanent`.

Use one tool per machine. Mixing ufw, firewalld and hand-written nft rules is a classic source of "why is this blocked?"

#### Cloud Security Groups
In the cloud, a **security group** is a stateful allow-list attached to each VM: inbound rules by port and source, outbound usually open. AWS **network ACLs** are stateless and apply per subnet. Same principles: default deny inbound, least privilege, and rules that reference groups ("app tier may reach DB tier on 5432") rather than IPs.

> [!WARNING]
> **Lockout and bypass.** Allow SSH *before* setting a drop policy on a remote machine, and keep a console open while testing. And remember: Docker inserts its own rules for published ports, which bypass ufw (the Pro Enough New User's Guide to Linux explains).

> **Try It Yourself (5 mins):** In the `left`/`router`/`right` namespace lab from Section 13, add a forward filter on the router that drops ICMP from `left` to `right`: `sudo ip netns exec router nft add table inet f`, then `sudo ip netns exec router nft 'add chain inet f fwd { type filter hook forward priority 0; policy accept; }'` and `sudo ip netns exec router nft add rule inet f fwd ip saddr 10.1.1.0/24 icmp type echo-request drop`. Ping fails; `nft list ruleset` shows the rule's place.

---

### 25. VPNs: Why, How, IPsec and OpenVPN

A **VPN (Virtual Private Network)** builds an encrypted tunnel across a network you don't trust (the internet, hotel Wi-Fi) so two places behave as if they were connected privately. It's encapsulation (Section 3) plus encryption.

#### Two Shapes
- **Remote access:** one person's laptop or phone connects into a network. "Work from the café, reach the office file server." Part 6 builds this.
- **Site-to-site:** two networks are joined router to router. Every device in branch A can reach branch B without running any VPN software.

#### Full vs Split Tunnel
- **Full tunnel:** *all* traffic goes through the VPN (`0.0.0.0/0`). Protects you on hostile Wi-Fi; sends your Netflix through the office.
- **Split tunnel:** only specific networks (say `10.10.0.0/16`) go through the VPN; everything else uses your local internet. Faster and lighter; but your local network still sees your other traffic.

In practice, split tunneling is just **routes**: the VPN client installs routes for whatever should go through the tunnel. Check with `ip route get 10.10.20.10` while connected.

#### IPsec with IKEv2
**IPsec** is the long-standing standard, built into virtually every firewall, router and OS. Two parts: **IKEv2** negotiates keys and settings (UDP 500, and 4500 when NAT is in the path), and **ESP** carries the encrypted packets. Each direction is a **security association (SA)**. It's the default choice for site-to-site links between commercial firewalls and cloud VPN gateways. On Linux the usual implementation is **strongSwan**. Strengths: interoperability and native clients everywhere. Weakness: lots of knobs, and mismatched proposals produce cryptic errors.

#### OpenVPN
**OpenVPN** runs in user space, uses TLS for its key exchange, and can run over UDP (preferred) or TCP (which squeezes through restrictive networks on port 443). It's flexible, mature and still common in companies and commercial VPN services, at the cost of more configuration and lower throughput than WireGuard.

| | IPsec / IKEv2 | OpenVPN | WireGuard |
| :--- | :--- | :--- | :--- |
| Transport | UDP 500/4500 + ESP | UDP or TCP, any port | UDP, any port |
| Config size | Large | Medium | Tiny |
| Where it shines | Vendor interop, site-to-site | Restrictive networks, legacy | Speed, simplicity, home labs |

> **Try It Yourself (3 mins):** Connect to any VPN you already use and run `ip route` (or `netstat -rn` on macOS) before and after. Can you tell whether it's full or split tunnel from the routes alone?

---

### 26. WireGuard in Depth (and Mesh VPNs)

**WireGuard** is a modern VPN that fits in a few thousand lines of code, has lived in the Linux kernel since version 5.6 (2020), and has clients for every major OS. Most engineers who try it don't go back.

#### How It Thinks
- Every peer has a **key pair**. Public keys are identities; there are no usernames or certificates.
- **Cryptokey routing:** each peer has an `AllowedIPs` list. Outbound: a packet whose destination falls in a peer's `AllowedIPs` is encrypted to that peer. Inbound: a decrypted packet is accepted only if its *source* is in that peer's `AllowedIPs`. One setting is both the routing table and the access list.
- It uses **UDP** (commonly port 51820), is silent to anyone without a valid key (scanners see nothing), and **roams**: when your laptop's IP changes, the tunnel just keeps working.
- It's "connectionless": `wg show` reports a **latest handshake** time instead of "connected." Handshakes renew every couple of minutes while traffic flows.

#### A Working Two-Peer Config
Generate keys on each machine (never share private keys):
```bash
sudo apt install wireguard
(umask 077; wg genkey | tee privatekey | wg pubkey > publickey)
```
On the server (`gw1`, public address `203.0.113.10`), `/etc/wireguard/wg0.conf`:
```ini
[Interface]
Address = 10.10.50.1/24
ListenPort = 51820
PrivateKey = SERVER_PRIVATE_KEY_PLACEHOLDER=

[Peer]
# alex-laptop
PublicKey = ALEX_PUBLIC_KEY_PLACEHOLDER=
AllowedIPs = 10.10.50.2/32
```
On the laptop:
```ini
[Interface]
Address = 10.10.50.2/32
PrivateKey = ALEX_PRIVATE_KEY_PLACEHOLDER=
DNS = 10.10.50.1

[Peer]
PublicKey = SERVER_PUBLIC_KEY_PLACEHOLDER=
Endpoint = 203.0.113.10:51820
AllowedIPs = 10.10.0.0/16
PersistentKeepalive = 25
```
```bash
sudo chmod 600 /etc/wireguard/wg0.conf     # Protect the embedded PrivateKey
sudo wg-quick up wg0                       # Bring it up (wg-quick also adds routes and DNS)
sudo systemctl enable --now wg-quick@wg0   # Or as a service, at boot
sudo wg show                               # Peers, endpoints, latest handshake, bytes
```
*(On Ubuntu/Debian clients using `DNS =`, if `wg-quick up` fails with `resolvconf: command not found`, install `sudo apt install systemd-resolvconf` or `openresolv`.)*
`AllowedIPs = 10.10.0.0/16` makes this a **split tunnel**: only lab traffic goes through it. Change it to `0.0.0.0/0, ::/0` for a full tunnel (and the server must then NAT that traffic out). `PersistentKeepalive = 25` sends a tiny packet every 25 seconds so NAT mappings (Section 19) on the client's side stay open.

If there's no handshake: check the server's firewall allows UDP 51820, the endpoint address and port, and that each side has the *other's* public key. `sudo tcpdump -ni any udp port 51820` on the server shows whether packets arrive at all.

#### Mesh VPNs: Tailscale, Headscale and ZeroTier
Hand-editing configs for twenty devices gets old. **Mesh VPNs** automate it:

- **Tailscale** builds a WireGuard mesh: a coordination server distributes keys and access rules, every device connects directly to every other (punching through NAT, falling back to relay servers when it can't), and you log in with an existing identity provider. Devices get addresses from `100.64.0.0/10`. Very popular for home labs and small teams.
- **Headscale** is an open-source, self-hosted implementation of Tailscale's coordination server, for people who want to run the control plane themselves.
- **ZeroTier** is a similar idea with its own protocol, presenting a virtual Layer 2 network.

These work behind CGNAT because every device connects *outward*, which makes them the easiest escape from "I can't port-forward."

> **Try It Yourself (10 mins):** WireGuard works between namespaces too. Create two namespaces joined by a veth pair (Section 4), then in each run `ip link add wg0 type wireguard`, set keys with `wg set wg0 private-key ./privatekey listen-port 51820 peer <other-pubkey> allowed-ips <other-tunnel-ip>/32 endpoint <other-veth-ip>:51820`, add tunnel addresses, bring `wg0` up, and ping across. Then `tcpdump` the veth: you'll see only encrypted UDP.

---

### 27. Tunneling and Overlays

A **tunnel** is encapsulation used on purpose: put a whole packet inside another packet so it can cross a network that wouldn't carry it as-is. VPNs are encrypted tunnels; many tunnels aren't encrypted at all, they're just plumbing.

#### SSH Tunnels: The Engineer's Pocket Knife
SSH can forward ports through an encrypted connection you already have, no VPN required.
```bash
# -L local forward: localhost:5433 on my laptop -> db server's port 5432, via bastion
ssh -L 5433:10.10.20.30:5432 alex@bastion.example.com
psql -h localhost -p 5433 -U app            # Now talk to the DB as if it were local

# -R remote forward: port 8080 on the remote host -> my laptop's port 3000
ssh -R 8080:localhost:3000 alex@server.example.com

# -D dynamic forward: a SOCKS proxy on localhost:1080 that exits from the remote host
ssh -D 1080 alex@bastion.example.com
curl --socks5-hostname localhost:1080 http://intranet.home.arpa/
```
Add `-N` to skip opening a shell, and `-J bastion` to hop through a jump host. Use these on systems you're authorized to access; a tunnel that sneaks around your organization's controls is a fast way to a very awkward meeting.

#### GRE and IP-in-IP
**IP-in-IP** wraps an IPv4 packet in another IPv4 header (20 bytes of overhead). **GRE** (Generic Routing Encapsulation) adds a small header that can carry other protocols too, and is common between routers. Neither encrypts, so they're often run inside IPsec.
```bash
sudo ip tunnel add gre1 mode gre local 198.51.100.10 remote 203.0.113.20 ttl 64
sudo ip addr add 172.31.255.1/30 dev gre1 && sudo ip link set gre1 up
```

#### VXLAN: Layer 2 over Layer 3
**VXLAN** wraps whole *Ethernet frames* in UDP (port 4789), with a 24-bit network ID (about 16 million segments versus VLANs' 4094). It lets a data center stretch thousands of isolated L2 networks over a plain routed IP fabric. That's an **overlay** network (virtual, on top) over an **underlay** (the physical routed network). Kubernetes uses the same idea: plugins like Flannel can use VXLAN so every pod gets its own IP regardless of which node it's on (*the Pro Enough Guide to VMs, Docker & Kubernetes goes deeper*). Remember the 50 bytes of overhead: an overlay on a 1500-byte network gets an MTU of 1450 (Section 16).
```bash
sudo ip link add vxlan100 type vxlan id 100 dstport 4789 remote 203.0.113.20 dev enp1s0
```

#### WireGuard as a General-Purpose Tunnel
WireGuard is also just a great encrypted point-to-point link: two `wg0` peers with `AllowedIPs` covering each side's LAN make a site-to-site VPN; add a GRE or VXLAN inside it if you need multicast or Layer 2.

#### Reverse Tunnels: Cloudflare Tunnel and ngrok
Want to publish a web app from a laptop or a server behind CGNAT without opening any inbound port? A **reverse tunnel** agent (Cloudflare's `cloudflared`, `ngrok`, or similar) connects *outbound* to the provider's edge and the provider forwards public requests back down that connection. Remember you've published that service to the internet: put authentication in front of anything private.

> **Try It Yourself (5 mins):** If you have SSH access to any machine of your own, run `python3 -m http.server 8000` on it, then from your laptop `ssh -N -L 9000:localhost:8000 you@yourserver` and open `http://localhost:9000`. You just reached a service that isn't exposed to the network at all.

---

### 28. Cloud Networking in Brief

Every cloud network is the same concepts with new names. If you can design the network in Part 6, you can design a cloud VPC.

| You know it as | AWS | Azure | Google Cloud |
| :--- | :--- | :--- | :--- |
| Your private network | VPC | Virtual Network (VNet) | VPC network |
| Subnet | Subnet (in one Availability Zone) | Subnet | Subnet (regional) |
| Routing table | Route table | Route table (UDR) | Routes |
| Firewall | Security groups + network ACLs | Network security groups | Firewall rules / policies |
| Home router's NAT | NAT gateway | NAT Gateway | Cloud NAT |
| Internet uplink | Internet gateway | (implicit) | (default internet route) |
| Site-to-site VPN | VPN gateway | VPN Gateway | Cloud VPN |

The classic layout: pick a VPC range (say `10.40.0.0/16`, not overlapping with your office or other VPCs, because you'll want to connect them someday), carve **public subnets** whose route table sends `0.0.0.0/0` to the internet gateway (load balancers live here) and **private subnets** whose default route goes to a NAT gateway (app servers and databases live here, reachable only from inside). Security groups do the rest.

> [!TIP]
> **The two cloud surprises.** Data *leaving* a cloud (egress) is billed, and NAT gateways charge per gigabyte, which adds up fast. And public IPv4 addresses now cost money on major clouds, which is a quiet push toward IPv6 and private endpoints.

> **Try It Yourself (5 mins):** On paper, design a VPC with two public and two private subnets across two availability zones from `10.40.0.0/16`, using `/20`s. Write each route table's default route. *(One answer: public `10.40.0.0/20`, `10.40.16.0/20` → internet gateway; private `10.40.32.0/20`, `10.40.48.0/20` → NAT gateway.)*

---

## Part 6: Build It: A Home Lab and Small-Office Network

### The Scenario (Sections 29–34)

You've been asked to set up the network for a small office (or your own ambitious home lab): a handful of staff laptops, a NAS and a home-automation server, some cameras and smart devices, guest Wi-Fi, and secure remote access for staff working from home. You have a Linux box with two network ports (**`gw1`**, running Ubuntu Server), a VLAN-capable managed switch, and a Wi-Fi access point that can map SSIDs to VLANs. Each section starts with the **goal**, does the work, and **proves it works** before moving on. Everything runs equally well in VMs if you don't have the hardware.

*(The WAN side uses the documentation address `203.0.113.10`; at home it'd be whatever your ISP gives you, often by DHCP.)*

### 29. The Plan: Requirements, Address Plan and Policy

**The goal:** decide everything on paper first. Networks built ad hoc get renumbered painfully later.

#### The Address Plan
One `/16` from the private range, one `/24` per VLAN, and the VLAN ID matching the third octet so anyone can tell where an address lives at a glance.

| VLAN | Name | Subnet | Gateway (gw1) | DHCP pool | Who lives here |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 10 | Trusted | `10.10.10.0/24` | `10.10.10.1` | `.100`–`.199` | Staff laptops, phones, the switch and AP management |
| 20 | Servers | `10.10.20.0/24` | `10.10.20.1` | `.100`–`.149` | NAS `.10`, automation server `.11` (reserved) |
| 30 | IoT | `10.10.30.0/24` | `10.10.30.1` | `.100`–`.199` | Cameras, plugs, TV |
| 40 | Guest | `10.10.40.0/24` | `10.10.40.1` | `.100`–`.250` | Visitors |
| — | VPN (wg0) | `10.10.50.0/24` | `10.10.50.1` | Static per peer | Remote staff |

Domain: `home.arpa`. Unused space (`10.10.60.0` and up) is room to grow, and the whole site summarizes to `10.10.0.0/16`, which is exactly what the VPN clients will route.

#### The Policy Matrix
| From ↓ / To → | Internet | Trusted | Servers | IoT | Guest | gw1 itself |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Trusted (10) | Yes | Yes | Yes | Yes | No | DNS, DHCP, SSH |
| Servers (20) | Yes | Replies only | Yes | Replies only | No | DNS, DHCP |
| IoT (30) | Yes | Replies only | MQTT to `.11` only | Yes (same VLAN) | No | DNS, DHCP |
| Guest (40) | Yes | No | No | No | Yes | DNS, DHCP |
| VPN (wg0) | Yes | Yes | Yes | Yes | No | DNS, SSH |

"Replies only" is what a stateful firewall gives you for free: trusted laptops may open connections to the cameras, but a camera can't start one toward a laptop.

```mermaid
flowchart LR
    NET["Internet"] ---|"WAN enp1s0 203.0.113.10"| GW["gw1: router, firewall, DHCP, DNS, WireGuard"]
    GW ---|"Trunk enp2s0"| SW["Managed switch"]
    SW --- T["VLAN 10 Trusted"]
    SW --- S["VLAN 20 Servers"]
    SW --- I["VLAN 30 IoT"]
    SW --- G["VLAN 40 Guest"]
    R["Remote laptop"] -.->|"WireGuard UDP 51820"| GW
```

> **Try It Yourself (5 mins):** Adapt this plan to your own house: list your devices, assign each a VLAN, and pick a `/16` that doesn't clash with `192.168.0.0/24` or `192.168.1.0/24`.

---

### 30. The Router and the Switch: VLAN Interfaces on `gw1`

**The goal:** `gw1` gets its WAN address and a gateway address on each VLAN, and forwards between them.

`/etc/netplan/50-gw1.yaml` (use `dhcp4: true` on `enp1s0` if your ISP uses DHCP):
```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp1s0:
      addresses: [203.0.113.10/24]
      routes:
        - to: default
          via: 203.0.113.1
      nameservers:
        addresses: [1.1.1.1, 9.9.9.9]
    enp2s0: {}
  vlans:
    vlan10: {id: 10, link: enp2s0, addresses: [10.10.10.1/24]}
    vlan20: {id: 20, link: enp2s0, addresses: [10.10.20.1/24]}
    vlan30: {id: 30, link: enp2s0, addresses: [10.10.30.1/24]}
    vlan40: {id: 40, link: enp2s0, addresses: [10.10.40.1/24]}
```
```bash
sudo chmod 600 /etc/netplan/50-gw1.yaml
sudo netplan try                     # Applies, and rolls back in 120 s unless you confirm
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-router.conf
sudo sysctl --system
```

**The switch:** port 1 (to `gw1` `enp2s0`) is a trunk tagged 10, 20, 30, 40; staff desk ports are access VLAN 10; the NAS port is access VLAN 20; camera ports are access VLAN 30; the AP port is a trunk tagged 10, 30, 40, with SSIDs `Office` → 10, `Office-IoT` → 30 and `Office-Guest` → 40. Set the switch's own management address in VLAN 10 (say `10.10.10.2`) and change its default password.

**Prove it:**
```bash
ip -br addr | grep vlan              # Four VLAN interfaces, each UP with its .1 address
ip -d link show vlan30 | grep 802.1Q
sudo tcpdump -i enp2s0 -nn -e vlan -c 10   # Tagged frames arriving once devices connect
```
Plug a laptop into a VLAN 30 port with a static address `10.10.30.50/24`, gateway `10.10.30.1`, and `ping 10.10.30.1`. If that fails, it's the switch port's VLAN, not the router.

---

### 31. DHCP and DNS for Every VLAN with dnsmasq

**The goal:** each VLAN hands out addresses automatically, and every device can resolve `nas.home.arpa`.

**dnsmasq** is a small DHCP-plus-DNS server. Install it (`sudo apt install dnsmasq` — it may warn that port 53 is already in use by `systemd-resolved` until you add the config below and restart it) and create `/etc/dnsmasq.d/office.conf`:
```ini
# Listen only on the inside interfaces (explicitly exclude lo so it won't clash with systemd-resolved)
interface=vlan10,vlan20,vlan30,vlan40,wg0
except-interface=lo
bind-dynamic
# Upstream DNS, and don't forward private or dotless names
no-resolv
server=1.1.1.1
server=9.9.9.9
domain-needed
bogus-priv
# Local domain (skip gw1's /etc/hosts so Ubuntu's 127.0.1.1 entry isn't served to clients)
no-hosts
domain=home.arpa
local=/home.arpa/
# Static DNS records (always resolve, even before a host requests a DHCP lease)
host-record=gw1.home.arpa,10.10.10.1
host-record=nas.home.arpa,10.10.20.10
host-record=ha.home.arpa,10.10.20.11
# One pool per VLAN (dnsmasq picks the pool by the interface the request arrives on)
dhcp-range=set:trusted,10.10.10.100,10.10.10.199,12h
dhcp-range=set:servers,10.10.20.100,10.10.20.149,24h
dhcp-range=set:iot,10.10.30.100,10.10.30.199,24h
dhcp-range=set:guest,10.10.40.100,10.10.40.250,2h
# DHCP reservations: MAC, hostname, address
dhcp-host=52:54:00:aa:bb:10,nas,10.10.20.10
dhcp-host=52:54:00:aa:bb:11,ha,10.10.20.11
```
dnsmasq automatically tells each client that the router and DNS server are the `gw1` address on its own VLAN. Using `host-record` alongside `dhcp-host` ensures `nas.home.arpa` and `gw1.home.arpa` resolve immediately even when a device has no active lease. Short guest leases recycle addresses quickly.

```bash
sudo dnsmasq --test && sudo systemctl restart dnsmasq
```
**Prove it:**
```bash
journalctl -u dnsmasq -f                       # Watch DHCPDISCOVER/OFFER/REQUEST/ACK per VLAN
cat /var/lib/misc/dnsmasq.leases               # Who got what
dig @10.10.10.1 nas.home.arpa +short           # 10.10.20.10
dig @10.10.10.1 example.com +short             # Forwarding works
```
On a laptop in VLAN 10: `ip -br addr` shows a `10.10.10.1xx` address, `ip route` shows `default via 10.10.10.1`, and `resolvectl status` lists `10.10.10.1` as its DNS server.

---

### 32. Inter-VLAN Firewall Rules with nftables

**The goal:** turn the policy matrix from Section 29 into rules, and NAT everything out the WAN.

`/etc/nftables.conf`:
```text
#!/usr/sbin/nft -f
flush ruleset

define WAN    = "enp1s0"
define INSIDE = { "vlan10", "vlan20", "vlan30", "vlan40", "wg0" }

table inet filter {
  chain input {
    type filter hook input priority filter; policy drop;
    ct state established,related accept
    ct state invalid drop
    iif "lo" accept
    meta l4proto { icmp, ipv6-icmp } accept
    iifname $INSIDE udp dport { 53, 67 } accept         # DNS and DHCP for every zone
    iifname $INSIDE tcp dport 53 accept
    iifname { "vlan10", "wg0" } tcp dport 22 accept     # SSH only from trusted and VPN
    iifname $WAN udp dport 51820 accept                 # WireGuard
  }

  chain forward {
    type filter hook forward priority filter; policy drop;
    ct state established,related accept
    ct state invalid drop
    iifname { "vlan10", "wg0" } oifname { $WAN, "vlan10", "vlan20", "vlan30", "wg0" } accept  # Trusted, VPN: explicit allow (not guest or future VLANs)
    iifname "vlan30" oifname "vlan20" ip daddr 10.10.20.11 tcp dport 1883 accept              # IoT -> automation MQTT only
    iifname { "vlan20", "vlan30", "vlan40" } oifname $WAN accept                              # Everyone else: internet only
    limit rate 10/minute log prefix "fwd-drop: "
    drop
  }
}

table ip nat {
  chain postrouting {
    type nat hook postrouting priority srcnat;
    oifname $WAN masquerade
  }
}
```
Read the forward chain top to bottom: replies are always allowed; trusted and VPN may go anywhere except guest; IoT gets exactly one door into the server VLAN; servers, IoT and guests may go out to the internet and nowhere else. Everything not matched is logged (rate-limited) and dropped. Because the table is `inet`, IPv6 forwarding is also default-deny until you write v6 rules.

```bash
sudo nft -c -f /etc/nftables.conf && sudo nft -f /etc/nftables.conf
sudo systemctl enable nftables
```
**Prove it** (from a device in each VLAN):
```bash
# From a guest phone/laptop:
ping -c 2 10.10.20.10            # Should FAIL
curl -sI https://example.com     # Should work
# From an IoT test device:
nc -zv 10.10.20.11 1883          # Should succeed
nc -zv -w 3 10.10.20.10 445      # Should time out
# On gw1, watch the drops:
journalctl -k -f | grep fwd-drop
```

> [!IMPORTANT]
> **Test the denies, not just the allows.** A firewall that lets everything through passes every "does it work?" test. The rows of your policy matrix that say "No" are the ones that need proof.

---

### 33. WireGuard Remote Access

**The goal:** staff reach the office network from anywhere, with lab DNS working, without exposing anything but one UDP port.

Use the configs from Section 26 as-is: `gw1` is the server (`10.10.50.1/24`, port 51820), and each person gets a `[Peer]` block with their own `/32` (`10.10.50.2`, `.3` ...). The client's `AllowedIPs = 10.10.0.0/16` is a split tunnel covering every VLAN, and `DNS = 10.10.50.1` points at dnsmasq, which already listens on `wg0`. The firewall from Section 32 already allows UDP 51820 in and treats `wg0` like the trusted zone.

```bash
sudo systemctl enable --now wg-quick@wg0
sudo systemctl restart dnsmasq            # Pick up the new wg0 interface
```
For phones, `qrencode -t ansiutf8 < alex-phone.conf` prints a QR code the WireGuard app can scan. Delete the client config file from `gw1` afterwards; it contains the phone's private key.

**Prove it** (laptop on a phone hotspot, outside the office):
```bash
sudo wg show                              # "latest handshake: a few seconds ago"
ip route get 10.10.20.10                  # dev wg0
dig nas.home.arpa +short                  # 10.10.20.10
ping -c 3 10.10.20.10
ip route get 1.1.1.1                      # NOT via wg0: split tunnel confirmed
```
Behind CGNAT at the office? A plain WireGuard server can't be reached from outside, so use a mesh VPN (Tailscale or Headscale) on `gw1` advertising `10.10.0.0/16` as a subnet route instead.

---

### 34. Verify the Whole Build

**The goal:** a repeatable test you rerun after every change. Write it down as a checklist (or a script).

| # | From | Test | Expect |
| :--- | :--- | :--- | :--- |
| 1 | Each VLAN | Gets DHCP address, gateway `.1`, DNS `.1` | Yes |
| 2 | Each VLAN | `dig nas.home.arpa` and `dig example.com` | Both resolve |
| 3 | Each VLAN | `curl -sI https://example.com` | 200 or redirect |
| 4 | Trusted | `ssh gw1`, reach NAS, reach a camera | Yes |
| 5 | IoT | Reach NAS on 445, reach a trusted laptop | Time out |
| 6 | IoT | Reach `10.10.20.11:1883` | Yes |
| 7 | Guest | Reach anything in `10.10.0.0/16` except DNS/DHCP | Time out |
| 8 | VPN | Reach NAS by name; public traffic stays local | Yes |
| 9 | Outside | `nmap -sU -p 51820` and `nmap -p 1-1024` against *your own* WAN address | Only 51820/udp may show (as open or filtered) |
| 10 | Trusted | `iperf3` to the NAS across the router | Near line rate |

Test 9 must be run from outside (a phone hotspot or a cloud VM you own) against your own address. Test 10 tells you whether `gw1` is fast enough to route between VLANs; if not, that's when a layer-3 switch (Section 23) earns its price.

> **Try It Yourself (20 mins):** Build a mini version of Part 6 entirely in namespaces on one Linux VM: a `gw1` namespace with three veth links (trusted, IoT, guest), one "host" namespace per zone, `ip_forward` on, and the forward chain from Section 32 loaded with `ip netns exec gw1 nft -f`. Then run tests 4–7 from the matrix. When the denies deny and the allows allow, you've built a segmented network.

---

### 35. Something Broke, Now What? The Bottom-Up Playbook

When "the network is down," don't guess and don't start at the app. Walk up the layers and **prove each one** before moving on. The first step that fails is where your problem lives.

```mermaid
flowchart TD
    A["1. Link: cable, Wi-Fi, VLAN"] -->|"OK"| B["2. IP: address, mask, DHCP"]
    B -->|"OK"| C["3. Gateway and routes"]
    C -->|"OK"| D["4. DNS"]
    D -->|"OK"| E["5. Port: reachable, listening, firewall"]
    E -->|"OK"| F["6. App: TLS, HTTP, logs"]
    A -->|"Fails"| X["Fix here, then retest from the top"]
    B -->|"Fails"| X
    C -->|"Fails"| X
    D -->|"Fails"| X
    E -->|"Fails"| X
```

**1. Link (L1/L2).** Is there a physical or wireless connection?
```bash
ip -br link                     # UP and LOWER_UP? NO-CARRIER means no cable/association
iw dev wlp2s0 link              # Wi-Fi: associated? signal?
ip -s link show enp3s0          # Rising errors: bad cable or port
```
Wrong VLAN on the switch port shows up as "link up, but no DHCP."

**2. IP address (L3).** Do I have a sane address?
```bash
ip -br addr                     # 169.254.x.x = DHCP failed; check the mask too
```

**3. Gateway and routes.** Can I reach the next hop, and is the route right?
```bash
ip route                        # Is there a default route?
ip route get 192.0.2.80         # Which way would this packet go?
ping -c 3 10.10.10.1            # The gateway
ip neigh                        # Gateway FAILED here = L2 problem
ping -c 3 1.1.1.1               # Beyond the gateway, by IP (no DNS involved)
mtr -n -rwc 20 1.1.1.1          # Where it dies, if it dies
```

**4. DNS.** Pinging by IP works but names don't? It's DNS.
```bash
dig example.com                 # What my resolver says
dig @1.1.1.1 example.com        # What a public resolver says
resolvectl status               # Which resolver am I actually using?
grep example /etc/hosts         # A forgotten override?
```

**5. Port (L4).** Can I reach the service's port, and is anything listening?
```bash
nc -zv -w 3 10.10.20.10 443     # Refused = nothing listening; timeout = firewall/path
sudo ss -tulpn | grep :443      # On the server: listening? on 0.0.0.0 or 127.0.0.1?
sudo nft list ruleset           # On the server and router: what's being dropped?
sudo tcpdump -ni any port 443   # Do the SYNs arrive? Do replies leave?
```

**6. Application (L7).** The network delivered; is the app happy?
```bash
curl -v https://app.home.arpa/  # TLS errors, status codes, redirects
journalctl -u myapp -n 50       # The app's own logs
```
Large transfers hang while small ones work? Go back to MTU (Section 16).

> [!CAUTION]
> **Change one thing at a time, and write it down.** The most expensive outages are the ones where five people each "tried something" and nobody knows what state the network is in now. And as with any advice from the internet or an AI: never paste a firewall or routing command you can't explain.

> **Try It Yourself (10 mins):** Ask a friend (or your future self) to break your namespace lab in one way: delete a default route, change a mask, add a drop rule, or stop the listening service. Then find it using only this playbook, top to bottom, and note which step caught it.

---

## Appendix A: The "Pro Enough" Networking Cheat Sheet

Grouped by job. The section number tells you where the full story lives.

### Interfaces, Addresses and Neighbors
| Task | Command | Notes |
| :--- | :--- | :--- |
| Interfaces and MACs | `ip -br link` | `LOWER_UP` = cable/link alive (6) |
| Addresses | `ip -br addr` / `ip -6 addr` | `169.254.x.x` = no DHCP (10, 20) |
| Neighbor (ARP/NDP) cache | `ip neigh` | `FAILED` = L2 problem (8) |
| Link speed and errors | `ethtool <if>` / `ip -s link` | Swap the cable first (6) |
| Add a VLAN interface | `ip link add link eth0 name vlan10 type vlan id 10` | (23) |
| Subnet math | `ipcalc 10.1.1.77/28` | Or Python `ipaddress` (11) |

### Routing and Reachability
| Task | Command | Notes |
| :--- | :--- | :--- |
| Routing table | `ip route` | Look for `default via` (13) |
| Which route wins? | `ip route get <ip>` | Longest prefix (13) |
| Add a static route | `ip route add 10.10.20.0/24 via 10.10.10.254` | Not persistent (13) |
| Enable forwarding | `sysctl -w net.ipv4.ip_forward=1` | Router mode (13) |
| Basic reachability | `ping -c 4 <ip>` | Try by IP before name (35) |
| Path and per-hop loss | `mtr -n -rwc 50 <host>` | Only loss to the end matters (15) |
| Firewall-friendly trace | `sudo traceroute -T -p 443 <host>` | (15) |
| Path MTU | `ping -4 -M do -s 1472 <host>` / `tracepath` | IPv4: 1472+28=1500; IPv6: `-6 -s 1452` (16) |

### Ports, Sockets and Apps
| Task | Command | Notes |
| :--- | :--- | :--- |
| What's listening? | `sudo ss -tulpn` | `127.0.0.1` = local only (18) |
| Open connections by state | `ss -tan` | `CLOSE-WAIT` = app bug (17) |
| Test a TCP port | `nc -zv -w 3 <host> <port>` | Refused vs timeout (17) |
| Walk the whole stack | `curl -v https://<host>` | DNS, TCP, TLS, HTTP (22) |
| Inspect a certificate | `openssl s_client -connect <host>:443 -servername <host>` | (22) |
| Throughput | `iperf3 -s` / `iperf3 -c <server> [-R]` | (5) |
| Discover *your own* hosts | `nmap -sn 10.10.10.0/24` | Own networks only (4) |

### DNS
| Task | Command | Notes |
| :--- | :--- | :--- |
| Look up a name | `dig <name>` / `dig +short <name> AAAA` | Note the TTL (21) |
| Ask a specific server | `dig @1.1.1.1 <name>` | Compare with your resolver (21) |
| Follow the delegation | `dig +trace <name>` | Root → TLD → authoritative (21) |
| Reverse lookup | `dig -x <ip>` | PTR record (21) |
| Local resolver status | `resolvectl status` / `resolvectl flush-caches` | systemd-resolved (21) |

### Firewalls, VPNs and Tunnels
| Task | Command | Notes |
| :--- | :--- | :--- |
| Show / check / load nftables | `nft list ruleset` / `nft -c -f f` / `nft -f f` | (24) |
| Simple host firewall | `ufw allow OpenSSH && ufw enable` | Allow SSH first (24) |
| WireGuard keys | `wg genkey > priv; wg pubkey < priv > pub` | `umask 077` first (26) |
| WireGuard up / status | `wg-quick up wg0` / `wg show` | Look for latest handshake (26) |
| Local port forward | `ssh -L 5433:db:5432 user@bastion` | (27) |
| Remote port forward | `ssh -R 8080:localhost:3000 user@server` | (27) |
| SOCKS proxy | `ssh -D 1080 user@bastion` | (27) |

---

## Appendix B: The "Pro Enough" Glossary

### A
- **AAAA record:** DNS record holding an IPv6 address.
- **Access point (AP):** The radio device Wi-Fi clients connect to.
- **Access port:** A switch port in one VLAN, sending untagged frames.
- **A record:** DNS record holding an IPv4 address.
- **ARP (Address Resolution Protocol):** Finds the MAC address for an IPv4 address on the local network.
- **ARPANET:** The 1969 US research network that grew into the internet.
- **arping:** Sends ARP requests to test a local host at Layer 2.
- **AS / ASN (Autonomous System / Number):** A network under one operator's routing policy, and its number in BGP.
- **Availability Zone:** An isolated data center group within a cloud region.

### B
- **Bastion (jump host):** A hardened server you SSH through to reach private machines (`ssh -J`).
- **BBR / CUBIC:** TCP congestion-control algorithms; CUBIC is Linux's default.
- **BGP (Border Gateway Protocol):** The path-vector protocol networks use to exchange routes across the internet.
- **BPDU (Bridge Protocol Data Unit):** The messages switches exchange for Spanning Tree.
- **BPF (Berkeley Packet Filter):** The filter syntax `tcpdump` uses (`host`, `port`, `and`).
- **Bridge:** A switch, often a software one in Linux.
- **Broadcast / broadcast domain:** A message to every device on a segment / the set of devices that receive it.
- **BSSID:** The MAC address of one access-point radio.

### C
- **CAA record:** DNS record listing which CAs may issue certificates for a domain.
- **CA (Certificate Authority):** An organization trusted to sign TLS certificates.
- **Calico / Cilium / Flannel:** Kubernetes networking plugins; Calico and Cilium can speak BGP, Flannel can use VXLAN.
- **CGNAT (Carrier-Grade NAT):** ISP-level NAT that puts many customers behind shared public addresses.
- **CIDR (Classless Inter-Domain Routing):** Prefix-length notation such as `/24`, replacing address classes.
- **Cloudflare Tunnel (`cloudflared`):** A reverse-tunnel agent that publishes local services through Cloudflare.
- **CNAME:** DNS alias pointing one name at another.
- **Congestion control:** How TCP slows down when the network is overloaded (CUBIC, BBR).
- **conntrack:** Linux connection tracking, the basis of stateful firewalls and NAT.
- **Containerlab / GNS3 / Packet Tracer:** Tools for simulating multi-device networks on one computer.

### D
- **dBm:** Signal strength in decibel-milliwatts; closer to zero is stronger (-50 great, -80 poor).
- **Default gateway / default route:** Where a host sends packets for any non-local destination (`0.0.0.0/0`).
- **DFS (Dynamic Frequency Selection):** 5 GHz channels shared with radar.
- **DHCP (Dynamic Host Configuration Protocol):** Hands out addresses and settings automatically (DORA).
- **DHCP snooping / Dynamic ARP Inspection:** Managed-switch features that block rogue DHCP servers and forged ARP.
- **DHCPv6 / Prefix Delegation:** IPv6's DHCP, and how ISPs give routers whole prefixes.
- **`dig`:** Command-line DNS query tool.
- **Dijkstra's algorithm:** Shortest-path algorithm OSPF uses.
- **DNAT / port forwarding:** Rewriting a packet's destination so outside traffic reaches an inside host.
- **DNS (Domain Name System):** The distributed system that maps names to addresses and more.
- **dnsmasq:** Lightweight DHCP and DNS server.
- **DoH / DoT:** DNS over HTTPS / DNS over TLS, encrypted DNS.
- **DORA:** Discover, Offer, Request, Acknowledge: the DHCP exchange.
- **Dual-stack:** Running IPv4 and IPv6 together.
- **Duplicate Address Detection (DAD):** IPv6 check that no one else uses an address.

### E
- **EIGRP / RIP:** Older interior routing protocols (EIGRP is Cisco's).
- **Encapsulation:** Wrapping data in each layer's header; the basis of tunnels.
- **Ephemeral port:** Temporary source port chosen by the OS for outgoing connections.
- **ESP (Encapsulating Security Payload):** The IPsec protocol that carries encrypted packets.
- **Ethernet:** The dominant wired LAN technology (IEEE 802.3).
- **EtherType:** Frame field naming the payload protocol.
- **`ethtool`:** Shows and sets NIC speed, duplex and driver details.

### F
- **FCS (Frame Check Sequence):** Ethernet's checksum trailer.
- **Firewall:** Device or software that allows or blocks traffic by rules.
- **firewalld:** Zone-based firewall manager on Fedora and RHEL.
- **Five-tuple:** Protocol plus source and destination IP and port; identifies a connection.
- **Fragmentation:** Splitting a packet too large for a link.
- **FRRouting (FRR):** Open-source routing suite for Linux (OSPF, BGP and more).

### G
- **Gratuitous ARP:** An unsolicited ARP announcement, used in failover.
- **GRE (Generic Routing Encapsulation):** Simple unencrypted tunneling protocol.

### H
- **Hairpin NAT:** Letting inside clients reach an inside server via the public address.
- **Happy Eyeballs:** Trying IPv6 and IPv4 in parallel and using the first to connect.
- **Head-of-line blocking:** One lost packet delaying everything queued behind it; QUIC avoids it across streams.
- **Headscale:** Self-hosted open-source Tailscale coordination server.
- **Hop Limit:** IPv6's name for TTL.
- **HTTP/2, HTTP/3:** Multiplexed HTTP over TCP / over QUIC.
- **HTTP / HTTPS:** The web's request/response protocol / the same over TLS.

### I
- **IANA (Internet Assigned Numbers Authority):** Coordinates global IP addresses, ports and protocol numbers.
- **ICMP / ICMPv6:** IP's error and diagnostic messages (`ping`, unreachable, time exceeded).
- **IKEv2 (Internet Key Exchange v2):** Negotiates keys and settings for IPsec.
- **Internet gateway / NAT gateway (cloud):** VPC components for public internet access / outbound-only NAT for private subnets.
- **Interior routing protocol:** Routing within one organization (OSPF, IS-IS).
- **`ipcalc`:** Calculator for subnet ranges.
- **`iperf3`:** Bandwidth testing tool.
- **IP-in-IP:** Tunneling an IP packet inside another IP header.
- **IPsec:** Standard suite for encrypting IP traffic, common for site-to-site VPNs.
- **`ip`:** The Linux iproute2 command for links, addresses, routes and neighbors.
- **IPv4 / IPv6:** Internet Protocol with 32-bit / 128-bit addresses.
- **IS-IS:** Link-state interior routing protocol popular with ISPs.
- **`iw` / `nmcli`:** Linux tools for Wi-Fi details / NetworkManager control.

### J
- **Jumbo frame:** Ethernet frame with an MTU above 1500, typically 9000.

### K
- **keepalived:** Linux tool for floating virtual IPs using VRRP.

### L
- **Latency:** Delay for data to travel; round-trip time (RTT) is there and back.
- **Layer 2 / 3 / 4 / 7:** Data link, network, transport and application layers.
- **Layer-3 switch:** A switch that also routes between VLANs.
- **Lease:** How long a DHCP address is yours.
- **Let's Encrypt:** Free, automated certificate authority.
- **Link-local address:** Address valid only on one link (`169.254.0.0/16`, `fe80::/10`).
- **Longest-prefix match:** The most specific matching route wins.
- **Loopback:** The interface that talks to the machine itself (`127.0.0.1`, `::1`).

### M
- **MAC address (Media Access Control):** 48-bit hardware address used on the local link.
- **MAC table (CAM table, FDB):** A switch's map of which MAC lives on which port.
- **Masquerade:** Source NAT to the outgoing interface's address.
- **Mesh VPN:** VPN where every device connects directly to every other (Tailscale, ZeroTier).
- **Metric:** Route preference used to break ties.
- **MIMO / OFDMA / MLO:** Wi-Fi techniques: multiple antennas / sharing a channel among clients / using several bands at once (Wi-Fi 7).
- **MSS (Maximum Segment Size):** Largest TCP payload per packet.
- **`mtr`:** Combined traceroute and ping with per-hop statistics.
- **MTU (Maximum Transmission Unit):** Largest packet a link carries.
- **Multicast:** One-to-many delivery to subscribed hosts.

### N
- **Namespace (network):** A Linux feature giving processes their own network stack.
- **Native VLAN:** The VLAN carried untagged on a trunk.
- **NAT / PAT:** Network / Port Address Translation; sharing addresses by rewriting them.
- **`nc` (netcat):** Swiss-army tool for raw TCP/UDP connections.
- **NDP (Neighbor Discovery Protocol):** IPv6's ARP and router discovery, over ICMPv6.
- **Netplan:** Ubuntu's YAML network configuration layer.
- **Network ACL:** Stateless, subnet-level cloud firewall (AWS).
- **nftables (`nft`):** The modern Linux packet-filtering framework.
- **ngrok:** Commercial reverse-tunnel service for exposing local apps.
- **`nmap`:** Network scanner for discovering hosts and ports on networks you own.

### O
- **OpenVPN:** TLS-based user-space VPN.
- **OSI model:** Seven-layer reference model of networking.
- **OSPF (Open Shortest Path First):** Link-state interior routing protocol.
- **OUI (Organizationally Unique Identifier):** Manufacturer prefix of a MAC address.
- **Overlay / underlay:** Virtual network built on top of a physical routed network.
- **OWE (Enhanced Open):** Encrypts open Wi-Fi without a password.

### P
- **Packet / frame / segment / datagram:** The data unit at L3 / L2 / L4 (TCP) / L4 (UDP).
- **Packet switching:** Splitting data into independently routed packets.
- **Path MTU Discovery (PMTUD):** Learning the smallest MTU on a path via ICMP.
- **PersistentKeepalive:** WireGuard setting that keeps NAT mappings open.
- **Port:** 16-bit number identifying a program endpoint.
- **PortFast / edge port:** Switch port that skips STP delays because it connects a host.
- **PPPoE:** Protocol some ISPs use on the WAN, lowering MTU to 1492.
- **Prefix length / subnet mask:** How many bits name the network.
- **Private address (RFC 1918):** Non-internet-routable IPv4 ranges.
- **Proxmox:** Open-source virtualization platform often used in home labs.
- **PTR record:** Reverse DNS, IP to name.

### Q
- **`qrencode`:** Turns text (such as a WireGuard config) into a QR code.
- **QUIC:** Encrypted, multiplexed transport over UDP, basis of HTTP/3.

### R
- **Recursive resolver:** DNS server that chases answers for clients.
- **Responsible disclosure:** Privately reporting a vulnerability to its owner.
- **Reverse tunnel:** Outbound connection used to publish an inside service.
- **RFC 5737:** Reserves the documentation IPv4 ranges used in examples.
- **RFC (Request for Comments):** The documents that define internet standards.
- **Router Advertisement (RA):** IPv6 router announcement of prefix and gateway.
- **Router-on-a-stick:** One trunk to a router with a subinterface per VLAN.
- **Router / routing table:** Device forwarding between networks / its list of routes.
- **RPKI:** Cryptographic validation of who may announce which BGP prefixes.
- **RST:** TCP reset; behind "connection refused."

### S
- **SAE:** WPA3's password handshake, resistant to offline guessing.
- **Security group:** Cloud stateful firewall attached to instances.
- **SLAAC:** IPv6 hosts configuring their own addresses from RAs.
- **SNI (Server Name Indication):** TLS field naming the requested site.
- **Socket:** OS endpoint for network I/O.
- **SOCKS proxy:** Generic proxy protocol; `ssh -D` creates one.
- **SPF:** TXT record listing which servers may send mail for a domain.
- **Split tunnel / full tunnel:** VPN carrying only some / all traffic.
- **SSH tunnel:** Port forwarding through SSH (`-L`, `-R`, `-D`).
- **SSID:** A Wi-Fi network's name.
- **`ss`:** Linux tool listing sockets and connections.
- **Stateful firewall:** Firewall that tracks connections and allows replies.
- **Static route:** Manually configured route.
- **STP / RSTP:** (Rapid) Spanning Tree Protocol; prevents L2 loops.
- **strongSwan:** IPsec implementation for Linux.
- **Subnet / subnetting:** A slice of address space / dividing it.
- **SVI (Switched Virtual Interface):** A VLAN's routed interface on a layer-3 switch.
- **Switch:** L2 device forwarding frames by MAC address.
- **SYN / SYN-ACK / ACK:** The TCP three-way handshake.
- **systemd-resolved / systemd-networkd / NetworkManager:** Linux services for DNS resolution / network configuration / desktop networking.

### T
- **Tailscale:** WireGuard-based mesh VPN service.
- **`tcpdump` / Wireshark:** Packet capture on the CLI / with a GUI decoder.
- **TCP/IP model:** Four-layer model the internet actually uses.
- **TCP (Transmission Control Protocol):** Reliable, ordered byte-stream transport.
- **TCP window (receive / congestion):** How much unacknowledged data may be in flight.
- **TIME-WAIT / CLOSE-WAIT:** TCP states after close; the latter piling up means an app bug.
- **TLD (Top-Level Domain):** `.com`, `.org`, `.uk` and so on.
- **TLS (Transport Layer Security):** Encryption and server authentication for connections.
- **`tracepath`:** Traceroute-like tool that also reports path MTU.
- **`traceroute`:** Lists routers on a path using TTL expiry.
- **Trunk port:** Switch port carrying several tagged VLANs.
- **TTL (Time To Live):** Hop counter on IP packets; also how long DNS answers may be cached.
- **Tunnel:** Carrying packets inside other packets.

### U
- **UDP (User Datagram Protocol):** Minimal connectionless transport.
- **ufw:** Ubuntu's simple firewall front end.
- **ULA (Unique Local Address):** Private IPv6 (`fd00::/8`).
- **UPnP:** Lets devices open router ports automatically; best disabled.

### V
- **VLAN / 802.1Q:** Virtual LAN / the standard for tagging frames with a VLAN ID.
- **VLSM:** Variable-length subnet masks, sizing each subnet to need.
- **VPC (Virtual Private Cloud):** A private network in a cloud provider.
- **VPN (Virtual Private Network):** Encrypted tunnel joining networks or devices.
- **VRRP:** Protocol for sharing a virtual gateway IP between routers.
- **VXLAN:** Ethernet frames tunneled over UDP for overlays.

### W
- **Wi-Fi 4/5/6/6E/7/8:** Generations of IEEE 802.11 wireless.
- **WireGuard:** Modern, minimal, fast VPN built into Linux.
- **WPA2 / WPA3:** Wi-Fi security standards; prefer WPA3.
- **WPS:** Push-button Wi-Fi pairing with a weak history; turn it off.

### Z
- **ZeroTier:** Mesh VPN presenting a virtual Layer 2 network.
- **Zone:** A group of networks with the same trust level in a firewall policy.

---

## Appendix C: Where to Learn More

### Books
- ***Computer Networking: A Top-Down Approach* (Kurose and Ross, Pearson):** The classic textbook, starting from applications, as this guide's Part 4 does.
- ***TCP/IP Illustrated, Volume 1* (Stevens, Fall; Addison-Wesley):** Protocols explained through real packet traces.
- ***Networking for Systems Administrators* (Michael W. Lucas):** Short, practical and funny; exactly the "pro enough" level.
- ***Practical Packet Analysis* (Chris Sanders, No Starch Press):** The friendliest way to get good at Wireshark.
- ***The Linux Command Line* (William Shotts, No Starch Press):** If the shell itself still slows you down.
- ***DNS and BIND* (Liu and Albitz, O'Reilly):** The deep reference on how DNS really works.

### Official Docs and References
- **RFC Editor (`rfc-editor.org`):** The source documents; RFC 1918, 791 (IPv4), 8200 (IPv6), 9000 (QUIC) are readable.
- **WireGuard (`wireguard.com`):** Quick start and the protocol paper.
- **nftables wiki (`wiki.nftables.org`):** Syntax and worked examples.
- **Arch Wiki (`wiki.archlinux.org`):** Excellent pages on networking, nftables, WireGuard and dnsmasq, useful on any distro.
- **Tailscale blog, "How NAT traversal works":** The clearest explanation of NAT you'll read.

### Sites and Tools
- **`bgp.he.net`:** Explore ASNs, prefixes and peering.
- **`test-ipv6.com`:** Check your IPv6 setup.
- **Cloudflare Learning Center (`cloudflare.com/learning`):** Clear short articles on DNS, TLS, BGP and DDoS.
- **Julia Evans's zines (`wizardzines.com`):** Delightful illustrated guides, including networking and DNS.

### YouTube
- **Practical Networking (Ed Harmoush):** Superb, clear explanations of subnetting, ARP and packet flow.
- **NetworkChuck:** High-energy home-lab and networking projects.
- **Jeremy's IT Lab:** A complete free CCNA course.
- **Lawrence Systems:** Real-world firewall, VLAN and small-business network builds.

### Communities and Labs
- **r/networking and r/homelab:** Professionals and hobbyists answering real questions.
- **Containerlab and GNS3:** Build multi-router topologies on your own machine.
- **Cisco Packet Tracer (via Cisco Networking Academy):** Free simulator used in many courses.
- **TryHackMe and Hack The Box:** Legal, purpose-built practice networks for security skills.

---

### One Final Rule of Being "Pro Enough"
Every network engineer has taken down a network: a mistyped firewall rule, a VLAN on the wrong port, a route that sent everything into the void. **That's how you learn.** Break things in your lab, prove each layer from the bottom up, and keep notes. Soon you'll be the calm person on the call who says, "Let's check the route table."

---

*© 2026 Sam Posten, ProEnough LLC. This guide is free to read, print, share, and adapt under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0): credit "Sam Posten, ProEnough LLC (proenough.com)" and share any adapted versions under the same license.*
