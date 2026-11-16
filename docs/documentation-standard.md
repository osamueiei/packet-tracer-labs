# Documentation Standard

Rules that keep every lab in this repository consistent, accurate, and easy to review.

## Evidence Rules

- Document a result only when a screenshot or captured command output supports it.
- Never guess missing information. State plainly what has not been verified.
- Mark information reasoned from evidence, but not confirmed on the device concerned, as *(inferred)*.
- Never record passwords or encrypted password strings.
- Never claim a lab is complete unless every activity part is backed by evidence.

## Lab Directory Structure

Labs are grouped by category under `ccna2-routing-switching/<NN-category>/`.

```text
<lab-id>-<lab-slug>/
├── README.md          # Lab write-up
├── screenshot/        # Real Packet Tracer screenshots
│   ├── NN-<device>-<evidence-description>.png
│   └── README.md      # Screenshot index
└── source/            # Original Packet Tracer file (excluded from Git)
    └── <original Cisco filename>.pka
```

- `<lab-id>` is the curriculum lab ID. When the Cisco activity file uses a different number, record it in the README **Lab ID** line, e.g. `1.1.1.8 (Cisco activity file: 4.1.1.8)`.
- Each lab folder contains exactly these three items. Device configurations, command output, addressing tables, and troubleshooting notes are documented in the lab README.
- Empty subdirectories contain a `.gitkeep` file so Git tracks them. Remove it from `screenshot/` once real content is added. Keep it in `source/`, because `.pka` and `.pkt` files are excluded from Git.
- Lab `4.1.1.8-using-traceroute-to-discover-the-network` predates the lab-ID naming and keeps its original folder name.

## Lab README Template

```markdown
# <Lab ID> – <Lab Title>

**Lab ID:** <lab id>\
**Course:** <course name>\
**Category:** <category>\
**Tool:** Cisco Packet Tracer\
**Status:** Not Started | In Progress | Completed

### Overview
### Learning Objectives
### Network Topology
### Addressing Table
### Devices and Interfaces
### Implementation Steps
### Verification and Testing
### Screenshots / Evidence
### Troubleshooting
### Key Concepts Learned
### References
```

End each header line except the last with a backslash (`\`) so GitHub renders each field on its own line. Do not use trailing spaces.

- Mark any section without verified content as `Pending.` Never fill it with assumed values.
- A lab may add a **Lab Files** section listing its folders and the SHA-256 of the source file.
- Lab 1.1.1.8 uses the earlier section set (Overview, Objectives, Network Topology, Commands Used, Key Findings, Screenshots, Lab Files). Its guidance is kept below.
- Lab 1.1.2.9 uses a documentation-focused section set: Lab Overview, Learning Objectives, Network Topology, Addressing Scheme, Device Connection Documentation, Commands Used, Evidence and Screenshots, Key Findings, Known Limitations and Pending Verification, Completion Status, Packet Tracer Activity File Availability, and References.

- **Overview:** what the lab investigates, the technologies used, and any concept that explains the results.
- **Objectives:** technical skills demonstrated. Say so if they are derived rather than quoted from the activity.
- **Network Topology:** a fenced `text` block of the relevant devices, interfaces, and networks; add a network table if it helps.
- **Commands Used:** a table of command, device, and purpose, with a short output example where useful.
- **Key Findings:** verified observations, with inferred items labelled and unverified items listed explicitly.
- **Screenshots:** a relative link to `screenshot/` and its index.
- **Lab Files:** a short description of each lab folder (`source/` and `screenshot/`), plus the recorded SHA-256 of the source file.

## Screenshot Index

`screenshot/README.md` contains one introductory sentence and a single table:

| No. | Screenshot | Description |
|---|---|---|

- List every screenshot in numbered order, linked by relative path.
- Keep descriptions short and accurate. Technical analysis belongs in the lab README.

## Screenshot Rules

- Name files after what the image shows: `NN-<device>-<evidence-description>.png`, in lowercase kebab-case.
- Number files in lab workflow order.
- Include a hostname in the filename only when it is visible in the image.
- Keep the device prompt visible in CLI captures.
- Never delete, overwrite, or edit screenshots.
- Cite a screenshot only as evidence for what it actually shows.
- If a screenshot shows a password or other secret, publish a copy with only the secret values blacked out, named with a `-redacted` suffix. Keep the unredacted original in a private location outside the repository. Never link to it or record its path in public documentation.

## Source File Integrity

- Keep the original Packet Tracer file in `source/` without modification, using its Cisco filename.
- `.pka` and `.pkt` files are excluded from Git by `.gitignore`; record the SHA-256 hash in the lab README.
- Work on a copy saved outside the repository.
- Never rename `.pka` to `.pkt`, and do not attempt to decrypt `.pka` files.

## Links and Markdown

- Use relative links only, and link only to files that exist.
- List every lab in the root README progress table with its current status. Set the status to Completed only when the evidence rules are met.
- Use short headings, concise paragraphs, and bullet points.
- Use tables only where they improve readability.
- Use inline code for commands, IP addresses, filenames, and paths.
- Use fenced code blocks for topology diagrams and CLI output.
- Do not use decorative badges, emojis, or escaped Markdown such as `\#`.
