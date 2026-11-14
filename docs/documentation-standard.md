# Documentation Standard

Every lab in this repository follows these rules so the portfolio stays consistent, accurate, and easy to review.

## 1. Evidence First

- A result is documented only when a screenshot or captured command output supports it.
- Every claim links to the screenshot that supports it.
- Missing information is marked **PENDING** and left unfilled. It is never guessed.
- Information reasoned from evidence, but not directly confirmed on the device concerned, is marked *(inferred)* and kept separate from verified results.
- Passwords and encrypted password strings are never recorded.

## 2. Evidence Status Labels

Use exactly these four labels in every lab README and screenshot index:

| Label | Use when |
|-------|----------|
| **VERIFIED** | Evidence is visible and readable in a screenshot |
| **PARTIAL** | Evidence exists but does not fully demonstrate the required information (for example, truncated output or a missing hostname) |
| **PENDING** | Evidence has not been collected yet |
| **NEEDS REVIEW** | The available evidence is ambiguous |

Lab-level status (used in the root README index and in each lab's Completion Status) is one of **PLANNED**, **IN PROGRESS**, or **COMPLETED**.

## 3. Lab Directory Structure

Every lab uses exactly this structure:

```text
<activity-id>-<activity-name>/
├── README.md          # Required – the complete lab write-up
├── source/            # Required – original Packet Tracer file
│   ├── <original Cisco filename>.pka
│   └── README.md      # Optional – file metadata and hashes
└── screenshots/       # Required – real Packet Tracer screenshots
    ├── NN-<device>-<evidence-description>.png
    └── README.md      # Optional – screenshot inventory
```

| Path | Purpose |
|------|---------|
| `README.md` | The single, complete write-up for the lab. All documentation lives here. |
| `source/` | The original activity file exactly as downloaded. It is never edited and keeps its original Cisco filename. |
| `source/README.md` | *Optional.* Filename, format, size, and SHA-256/MD5 hashes of the source file. |
| `screenshots/` | Real screenshots captured from Packet Tracer, renamed to describe their actual content. Image contents are never edited. |
| `screenshots/README.md` | *Optional.* Inventory table: No., Filename, Evidence Description, Device, Status. |

**Do not create additional directories or documentation files** such as `configs/`, `documentation/`, evidence logs, or checklists. Instead, put that material in the main lab README:

| Content | Where it goes in the lab README |
|---------|---------------------------------|
| Evidence log (transcribed command output) | Observed Results, in collapsible `<details>` blocks |
| Device configurations | Observed Results, as transcribed output taken from screenshots (never typed by hand) |
| Screenshot checklist (captured and still required) | Evidence and Screenshots |
| Addressing scheme | Network Addressing Scheme |
| Topology notes and diagrams | Network Topology |
| Activity answers | Activity Questions and Answers |

## 4. Required Lab README Sections

1. Lab Overview
2. Learning Objectives
3. Network Scenario
4. Lab Requirements
5. Lab Procedure
6. Commands Used
7. Observed Results
8. Network Addressing Scheme
9. Network Topology
10. Evidence and Screenshots
11. Activity Questions and Answers
12. Pending Tasks
13. Completion Status

Where the official activity instructions have not been captured, sections derived from them (objectives, requirements, questions) must say so and be marked PENDING.

## 5. Screenshot Rules

- Name each file after what the image actually shows: `NN-<device>-<evidence-description>.png`, in lowercase kebab-case.
- Number files in lab workflow order.
- Include the router hostname in the filename only when it is visible in the image.
- Keep the device prompt (hostname) visible in CLI captures so each image identifies its device on its own.
- Never delete, overwrite, or alter screenshots. Unclear images get a neutral name and the **NEEDS REVIEW** status.
- In the README, cite a screenshot only as evidence for what it actually shows.

## 6. Source File Integrity

- Copy the original Packet Tracer file into `source/` without modifying it.
- Record its SHA-256 hash in the lab README or in `source/README.md`.
- Work on a separate copy saved outside the repository so the original stays intact.
- Never rename `.pka` to `.pkt`.
- `.pka` files are encrypted. Do not attempt to decrypt or extract them.

## 7. Completion Status

A lab is marked **🟢 COMPLETED** only when:

- [ ] All activity parts have been performed in Packet Tracer
- [ ] Required screenshots are saved in `screenshots/`
- [ ] Relevant command output is transcribed into the lab README
- [ ] Activity questions are answered and checked against the evidence
- [ ] Every PENDING, PARTIAL, and NEEDS REVIEW item is resolved or explicitly explained

Until then the lab stays **🟡 IN PROGRESS**, and its README lists the outstanding tasks.
