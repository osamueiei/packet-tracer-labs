# Documentation Standard

Rules that keep every lab in this repository consistent, accurate, and easy to review.

## Evidence Rules

- Document a result only when a screenshot or captured command output supports it.
- Never guess missing information. State plainly what has not been verified.
- Mark information reasoned from evidence, but not confirmed on the device concerned, as *(inferred)*.
- Never record passwords or encrypted password strings.
- Never claim a lab is complete unless every activity part is backed by evidence.

## Lab Directory Structure

```text
<activity-id>-<activity-name>/
├── README.md          # Lab write-up
├── source/            # Original Packet Tracer file (excluded from Git)
│   └── <original Cisco filename>.pka
└── screenshots/       # Real Packet Tracer screenshots
    ├── NN-<device>-<evidence-description>.png
    └── README.md      # Screenshot index
```

Do not create additional directories such as `configs/` or `documentation/`.

## Lab README Template

```markdown
# <Lab ID> – <Lab Title>

**Course:** <course name>\
**Tool:** Cisco Packet Tracer

### Overview
### Objectives
### Network Topology
### Commands Used
### Key Findings
### Screenshots
### Lab Files
```

End the **Course** line with a backslash (`\`) so GitHub renders **Tool** on its own line. Do not use trailing spaces.

- **Overview:** what the lab investigates, the technologies used, and any concept that explains the results.
- **Objectives:** technical skills demonstrated. Say so if they are derived rather than quoted from the activity.
- **Network Topology:** a fenced `text` block of the relevant devices, interfaces, and networks; add a network table if it helps.
- **Commands Used:** a table of command, device, and purpose, with a short output example where useful.
- **Key Findings:** verified observations, with inferred items labelled and unverified items listed explicitly.
- **Screenshots:** a relative link to `screenshots/` and its index.
- **Lab Files:** a short description of `source/` and `screenshots/`, plus the recorded SHA-256 of the source file.

## Screenshot Index

`screenshots/README.md` contains one introductory sentence and a single table:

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

## Source File Integrity

- Keep the original Packet Tracer file in `source/` without modification, using its Cisco filename.
- `.pka` and `.pkt` files are excluded from Git by `.gitignore`; record the SHA-256 hash in the lab README.
- Work on a copy saved outside the repository.
- Never rename `.pka` to `.pkt`, and do not attempt to decrypt `.pka` files.

## Links and Markdown

- Use relative links only, and link only to files that exist.
- List a lab in the root README only once its README and screenshots are ready.
- Use short headings, concise paragraphs, and bullet points.
- Use tables only where they improve readability.
- Use inline code for commands, IP addresses, filenames, and paths.
- Use fenced code blocks for topology diagrams and CLI output.
- Do not use decorative badges, emojis, or escaped Markdown such as `\#`.
