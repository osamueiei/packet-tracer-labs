# 4.1.1.8 – Using Traceroute to Discover the Network

**Lab ID:** 1.1.1.8 (Cisco activity file: 4.1.1.8)\
**Course:** CCNA 2 – Routing and Switching Essentials\
**Category:** Network Fundamentals\
**Tool:** Cisco Packet Tracer\
**Status:** Completed

### Overview

This lab discovers the routed path from a Branch PC to a remote server behind the Internet cloud. The path is traced with `tracert` and IOS `traceroute`, and routers on the path are accessed with Telnet and identified with `show` commands. EIGRP routing is examined on ISP-Tier3b.

- **Source:** Sales PC, `172.16.0.5/24`, default gateway `172.16.0.1`
- **Destination:** `b2server.pt.pka`, resolved by DNS server `172.16.0.3` to `128.107.64.254`

All details come from screenshots of the running simulation. The `.pka` file is encrypted and was not inspected directly.

**How traceroute works**

- The source sends probes with TTL = 1, 2, 3, and so on. Each router that decrements the TTL to 0 drops the probe and returns ICMP Time Exceeded, revealing its address.
- The displayed hop address is the source IP address of the ICMP response. It identifies the responding Layer 3 device, but the address should not always be assumed to represent a specific ingress or egress interface. Correlate it with interface and routing-table evidence.
- PC `tracert` sends ICMP Echo Requests and stops at the Echo Reply. IOS `traceroute` sends UDP probes and stops at ICMP Port Unreachable; abort it with `Ctrl+Shift+6`.
- `*` means no reply arrived within the timeout for that probe.

### Objectives

The official activity instructions have not been captured, so these objectives are derived from the activity title and the work performed.

- Resolve a server name to an IP address with `nslookup`
- Discover each Layer 3 hop with `tracert` (PC) and `traceroute` (IOS)
- Log into discovered hops with Telnet and identify them
- Relate traceroute hops to router interfaces and routing table entries
- Document a previously unknown network path

### Network Topology

```text
Sales PC              172.16.0.5/24
   │                  172.16.0.0/24 (prefix inferred)
R4                    Gi0/0 172.16.0.1  |  S0/0/0 64.100.150.1
   │                  64.100.150.0/30
Hop 2 (unidentified)  64.100.150.2  (likely also 64.104.222.1, inferred)
   │                  64.104.222.0/30
ISP-Tier3b            Gi0/1 64.104.222.2  |  Fa0/2 64.104.222.5
   │                  64.104.222.4/30
Hop 4 (unidentified)  64.104.222.6
   │                  128.107.64.0/24
b2server.pt.pka       128.107.64.254
```

| Network | Link | Notes |
|---|---|---|
| `172.16.0.0/24` | Sales PC ↔ R4 Gi0/0 | Prefix inferred from the Sales PC mask |
| `64.100.150.0/30` | R4 S0/0/0 ↔ hop 2 | Route seen on ISP-Tier3b; far-end device unidentified |
| `64.104.222.0/30` | ISP-Tier3b Gi0/1 ↔ `64.104.222.1` | Connected route on ISP-Tier3b |
| `64.104.222.4/30` | ISP-Tier3b Fa0/2 ↔ hop 4 | Connected route; far-end device unidentified |
| `128.107.64.0/24` | Server network behind hop 4 | EIGRP route on ISP-Tier3b |

The full activity topology (Branch, Central, Home Office, Internet, and Intranet) is shown in [`01-network-topology-overview.png`](screenshot/01-network-topology-overview.png). The routers at hops 2–4 do not appear as individual devices in that view.

### Commands Used

| Command | Device | Purpose |
|---|---|---|
| `ipconfig` | Sales PC | Show IPv4 address, mask, and default gateway |
| `nslookup b2server.pt.pka` | Sales PC | Resolve the server name via DNS |
| `tracert b2server.pt.pka` | Sales PC | Discover every hop to the server |
| `telnet 172.16.0.1` | Sales PC | Log into the hop 1 router (R4) |
| `enable` | R4 | Enter privileged EXEC mode |
| `traceroute 128.107.64.254` | R4, ISP-Tier3b | Trace the path from the router's position |
| `show ip interface brief` | R4, ISP-Tier3b | Interface addresses and status |
| `show running-config` | R4 | Current configuration (first page captured) |
| `show ip route` | ISP-Tier3b | Full routing table |
| `show ip route 128.107.64.254` | ISP-Tier3b | Route used to reach the server |
| `show ip route connected` | ISP-Tier3b | Directly connected networks |
| `show ip protocols` | ISP-Tier3b | Routing protocol settings and neighbours |
| `telnet 64.104.222.6` | ISP-Tier3b | Attempted login to hop 4 (outcome not captured) |
| `exit` | ISP-Tier3b, R4 | Close the Telnet session |

Example output from Sales PC:

```text
C:\>tracert b2server.pt.pka

Tracing route to 128.107.64.254 over a maximum of 30 hops:

  1   0 ms      0 ms      0 ms      172.16.0.1
  2   1 ms      1 ms      1 ms      64.100.150.2
  3   0 ms      1 ms      1 ms      64.104.222.2
  4   1 ms      0 ms      1 ms      64.104.222.6
  5   *         1 ms      0 ms      128.107.64.254

Trace complete.
```

### Key Findings

**Discovered path**

| Hop | Address | Device | Evidence |
|---|---|---|---|
| 1 | `172.16.0.1` | R4 Gi0/0 (Branch default gateway) | `R4>` prompt after `telnet 172.16.0.1`; `show ip interface brief` |
| 2 | `64.100.150.2` | Unidentified; shares `64.100.150.0/30` with R4 S0/0/0 | Traceroute only |
| 3 | `64.104.222.2` | ISP-Tier3b Gi0/1 | `ISP-Tier3b#` prompt; `[Connection to 64.104.222.2 closed by foreign host]` |
| 4 | `64.104.222.6` | Unidentified; ISP-Tier3b neighbour on Fa0/2 | Routing table; Telnet outcome not captured |
| 5 | `128.107.64.254` | `b2server.pt.pka` (destination) | `nslookup`, `tracert` |

**Path discovery**

- Traces from Sales PC (5 hops), R4 (4 hops), and ISP-Tier3b (2 hops) agree. Each starts at the next hop downstream of its source, confirming one consistent path.
- The first trace shows `*` for one probe to hop 5. The repeat trace shows no timeouts, so this was a transient loss, not a path fault.
- All round-trip times are 0–11 ms, as expected in a simulated network.

**Routing on ISP-Tier3b**

- Routing protocol is EIGRP AS 1 (internal AD 90, external AD 170).
- EIGRP information sources: `64.104.222.1` and `64.104.222.6`.
- Gateway of last resort is `64.104.222.1` (`D*EX 0.0.0.0/0`, an EIGRP external default route).
- `128.107.64.0/24` is learned via `64.104.222.6` on Fa0/2 (metric 28416, 1 hop).
- `64.100.150.0/30` (the R4–hop 2 link) is learned via `64.104.222.1` on Gi0/1. This is why hop 2 is *inferred* to also own `64.104.222.1`.
- Automatic summarisation is in effect (`64.0.0.0/8` and `128.107.0.0/16` summaries to Null0).

**Interface addressing**

| Device | Interface | IP Address | Status |
|---|---|---|---|
| R4 | Gi0/0 | `172.16.0.1` (/24 inferred) | up/up |
| R4 | Gi0/1 | unassigned | administratively down |
| R4 | S0/0/0 | `64.100.150.1` (/30 inferred) | up/up |
| R4 | S0/0/1 | unassigned | up/up |
| R4 | S0/0/1.1 | `64.100.200.1` (/30 inferred) | up/up |
| ISP-Tier3b | Fa0/1 | `128.107.46.1/24` | up/up |
| ISP-Tier3b | Fa0/2 | `64.104.222.5/30` | up/up |
| ISP-Tier3b | Gi0/1 | `64.104.222.2/30` | up/up |
| ISP-Tier3b | Gi0/2 | `64.100.8.1/24` | up/up |

The ISP-Tier3b addresses and prefixes in this table come from `show ip interface brief` and `show ip route connected` with the `ISP-Tier3b#` prompt visible (screenshots 13 and 14). Screenshots 10 and 11 show running-config excerpts with the same interface names, addresses, and masks, but no hostname, so their association with ISP-Tier3b is *inferred*, not directly verified.

R4 prefixes are inferred from the Sales PC mask and from routes on ISP-Tier3b. The device hosting DNS server `172.16.0.3` has not been identified.

**Not yet verified**

- Hostnames and interfaces of hop 2 (`64.100.150.2`) and hop 4 (`64.104.222.6`)
- Outcome of the Telnet attempt to hop 4
- R4 running-config beyond the first page
- Hostname for the running-config excerpts in screenshots 10 and 11 (addresses match ISP-Tier3b)
- Official activity instructions, question answers, discovered-network topology document, and final assessment

### Screenshots

Evidence is stored in [`screenshot/`](screenshot/); see the [screenshot index](screenshot/README.md).

### Lab Files

| Path | Contents |
|---|---|
| `source/` | Original Cisco activity file `4.1.1.8 Packet Tracer - Using Traceroute to Discover the Network.pka`, unmodified. `.pka` files are excluded from Git by `.gitignore`. |
| [`screenshot/`](screenshot/) | 16 Packet Tracer screenshots, numbered in workflow order |

Recorded SHA-256 of the original `.pka`:

```text
d8a3ca8b5be44de1ad9215f1531894a9724ac2ea4a74de0273c0c44303c674db
```
