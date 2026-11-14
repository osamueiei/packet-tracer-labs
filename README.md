# Packet Tracer Labs

Hands-on networking labs built in **Cisco Packet Tracer**, documented in the style of a professional network engineering portfolio.

Every lab records the original activity file, the commands used, the evidence I captured, and an honest completion status. Results appear only when I have screenshots or command output to back them up.

---

## Lab Index

### CCNA 2 – Routing and Switching Essentials

| ID | Activity | Topics | Status |
|----|----------|--------|--------|
| 4.1.1.8 | [Using Traceroute to Discover the Network](ccna2-routing-switching/4.1.1.8-using-traceroute-to-discover-the-network/README.md) | Traceroute, Telnet, path discovery, EIGRP routing tables, network documentation | 🟡 **IN PROGRESS** |

**4.1.1.8 progress:**

- **Done:** The end-to-end path from the Branch Sales PC to `b2server.pt.pka` has been traced from three vantage points (PC, R4, ISP-Tier3b). 3 of 5 hops are identified (R4, ISP-Tier3b, the destination server), and the evidence consists of 16 screenshots.
- **Outstanding:** Identify hops 2 and 4, capture the full R4 running-config, complete the addressing scheme and topology document, capture the activity instructions and answer its questions, and capture the final assessment.

**Lab status legend**

| Badge | Meaning |
|-------|---------|
| ⚪ PLANNED | Activity identified; no work started |
| 🟡 IN PROGRESS | Work and evidence started; required tasks remain outstanding |
| 🟢 COMPLETED | Every required task is done and backed by captured evidence |

---

## Repository Structure

```
packet-tracer-labs/
├── README.md                     # This file – portfolio overview and lab index
├── docs/
│   └── documentation-standard.md # Rules every lab follows
└── ccna2-routing-switching/
    └── <activity-id>-<activity-name>/
        ├── README.md             # Complete lab write-up (all documentation lives here)
        ├── source/               # Original, unmodified Packet Tracer file (+ optional README index)
        └── screenshots/          # Real Packet Tracer screenshots (+ optional README index)
```

### Naming Conventions

- **Course folders:** `ccnaN-<course-name>` in lowercase kebab-case
- **Activity folders:** `<curriculum-id>-<activity-title>` in lowercase kebab-case
- **Source files:** keep the original Cisco filename and extension. `.pka` files are never renamed to `.pkt`.
- **Screenshots:** `NN-<device>-<evidence-description>.png`, numbered in lab workflow order, for example `04-sales-pc-tracert-b2server.png`

---

## Documentation Standard

Every finding in a lab README carries an evidence status:

| Label | Meaning |
|-------|---------|
| **VERIFIED** | Evidence is visible and readable in a screenshot |
| **PARTIAL** | Evidence exists but does not fully demonstrate the required information |
| **PENDING** | Evidence has not been collected yet |
| **NEEDS REVIEW** | The available evidence is ambiguous |

Information reasoned from evidence, but not directly confirmed, is marked *(inferred)*.

See [docs/documentation-standard.md](docs/documentation-standard.md) for the full standard.

---

## Tools

- Cisco Packet Tracer (desktop application)
- Cisco IOS CLI (simulated)
- Git and Markdown for documentation

## Notes on Source Files

The `.pka` files are Cisco Networking Academy activity files, stored here unchanged as the source for each lab. Packet Tracer activity files are encrypted, so this repository makes no attempt to extract their contents. All configuration and output documented here was taken from the running simulation.

## Author

RBRU Routing & Switching coursework – network engineering portfolio.
