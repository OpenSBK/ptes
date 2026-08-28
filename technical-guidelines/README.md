# PTES Technical Guidelines

These documents are the **how** companion to the PTES standard. Phase files at the repository root (`intelligence_gathering.md`, `vulnerability_analysis.md`, and the rest) remain the **why** and **what**. Do not duplicate that material here.

This directory is the start of [Issue #1](https://github.com/OpenSBK/ptes/issues/1): moving `PTES_technical_guidelines.md` out of a single file and into activity-sized pages. The original file stays until each phase is extracted.

The Issue #1 directory listing is a starting option, not a required layout. This tree follows PTES phases first, because that is how testers already work and how the current file is organized. Domain folders (network, application, cloud, wireless, and so on) can be added when there is enough content to justify them.

## Layout

```
technical-guidelines/
├── README.md
├── TEMPLATE.md
├── intelligence-gathering/
├── vulnerability-analysis/
├── exploitation/
├── post-exploitation/
├── reporting/
└── tools/
```

| Path | Role |
|------|------|
| [TEMPLATE.md](TEMPLATE.md) | Required headings for new activity pages |
| [intelligence-gathering/](intelligence-gathering/README.md) | Recon procedures (first extraction) |
| [vulnerability-analysis/](vulnerability-analysis/README.md) | Identification and validation procedures |
| [exploitation/](exploitation/README.md) | Exploitation procedures |
| [post-exploitation/](post-exploitation/README.md) | Post-exploitation procedures |
| [reporting/](reporting/README.md) | Technical reporting procedures |
| [tools/](tools/README.md) | Tool selection guidance; tools are examples, not the organizing principle |

## Activity pages

Each page describes **one activity** (for example, port scanning), not one tool. Tools appear as examples under that activity.

Every activity page must include:

1. A stable **Activity ID** (the join key for [Issue #2](https://github.com/OpenSBK/ptes/issues/2))
2. Methodology and decision points
3. At least three example tools when feasible, each hyperlinked to the project or docs, plus trade-offs
4. A **Related compliance** subsection that lists control IDs only

Do not paste framework control text onto activity pages. Issue #2 owns control narrative and the reverse index (control → activities).

### Activity ID format

```
{phase}.{activity}
```

Optional scope when external and internal (or similar) map to different controls:

```
{phase}.{scope}.{activity}
```

| Token | Values |
|-------|--------|
| `phase` | `ig`, `va`, `ex`, `pe`, `rp` |
| `scope` | `external`, `internal`, or omitted |
| `activity` | short kebab-case name |

Examples: `ig.port-scan`, `ig.external.port-scan`, `va.network.svc-enum`.

IDs are stable. Rename a heading if needed; do not silently change the ID.

## Current pages

See [intelligence-gathering/README.md](intelligence-gathering/README.md) for the full Intelligence Gathering set (OSINT process plus technical recon).

| Activity ID | Page |
|-------------|------|
| `ig.osint` | [intelligence-gathering/osint.md](intelligence-gathering/osint.md) |
| `ig.target-attrib` | [intelligence-gathering/target-attribution.md](intelligence-gathering/target-attribution.md) |
| `ig.dns-enum` | [intelligence-gathering/dns-enumeration.md](intelligence-gathering/dns-enumeration.md) |
| `ig.host-discovery` | [intelligence-gathering/host-discovery.md](intelligence-gathering/host-discovery.md) |
| `ig.port-scan` | [intelligence-gathering/port-scanning.md](intelligence-gathering/port-scanning.md) |
| `ig.service-ident` | [intelligence-gathering/service-identification.md](intelligence-gathering/service-identification.md) |
| `ig.web-surface` | [intelligence-gathering/web-surface.md](intelligence-gathering/web-surface.md) |

## Working rules

- Extract and rewrite; do not copy wiki markup, man pages, or dead screenshots.
- Prefer current techniques. Name superseded tools only when they still illustrate a method.
- Leave `PTES_technical_guidelines.md` in place until a phase is fully moved.
- Add domain or platform directories only when they have real pages, not empty stubs.
