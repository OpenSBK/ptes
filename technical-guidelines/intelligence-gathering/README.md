# Intelligence Gathering — Technical Guidelines

Procedures for the Intelligence Gathering phase. The standard (goals, levels, OSINT concepts) lives in [`intelligence_gathering.md`](../../intelligence_gathering.md). This directory is how those goals are executed.

This phase has **two categories**:

| Category | What it covers | What it is not |
|----------|----------------|----------------|
| **OSINT** | Public information about the **organization and people** | Packets aimed at their computers |
| **Technical recon** | Mapping **computer systems**: names, addresses, live hosts, ports, services | Vulnerability scanning, exploitation, or company/people research |

Wireless, physical, HUMINT, and covert on-site work stay out of this set. They belong in later domain pages. Internal-only topics (directory services, intranet apps, VoIP fabric) wait until internal testing is extracted.

Unextracted material remains in [`PTES_technical_guidelines.md`](../../PTES_technical_guidelines.md) under **Intelligence Gathering**.

## External engagement order

OSINT and technical recon run in parallel once scope is clear. Technical recon usually follows this pipeline:

1. [OSINT](osint.md) — domains, subsidiaries, people, tech hints (feeds the rest)
2. [Target attribution](target-attribution.md) — which IPs and ASNs are actually theirs
3. [DNS enumeration](dns-enumeration.md) — names that resolve into that space
4. [Host discovery](host-discovery.md) — which addresses answer
5. [Port scanning](port-scanning.md) — which ports are reachable
6. [Service identification](service-identification.md) — what is listening
7. [Web surface mapping](web-surface.md) — HTTP(S) hosts, vhosts, exposed apps as inventory

**Phase deliverable:** a documented target list (domains, hosts, services, people/org notes that matter to the test) with evidence files and a list of items that looked related but were excluded from scope.

## Pages

### OSINT

| Activity ID | Page |
|-------------|------|
| `ig.osint` | [OSINT process](osint.md) |

### Technical recon (computer systems)

| Activity ID | Page |
|-------------|------|
| `ig.target-attrib` | [Target attribution](target-attribution.md) |
| `ig.dns-enum` | [DNS enumeration](dns-enumeration.md) |
| `ig.host-discovery` | [Host discovery](host-discovery.md) |
| `ig.port-scan` | [Port scanning](port-scanning.md) |
| `ig.service-ident` | [Service identification](service-identification.md) |
| `ig.web-surface` | [Web surface mapping](web-surface.md) |

Related IDs (`ig.external.*` / `ig.internal.*`) appear on pages that split vantage point for later compliance mapping.

Each activity page lists at least three example tools with links. Tools illustrate the method; they are not required.

## Later (not this batch)

| Topic | Why it waits |
|-------|----------------|
| Wireless / RF recon | Separate domain; not general computer-system recon |
| Physical / covert on-site | Separate domain |
| Internal directory, ERP, VoIP mapping | Internal pentest extraction |
| Protection-mechanism fingerprinting in depth | Often overlaps vulnerability analysis |
