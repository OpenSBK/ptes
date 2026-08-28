# Port Scanning

**Activity ID:** `ig.port-scan`
**Related IDs:** `ig.external.port-scan`, `ig.internal.port-scan`
**Phase:** Intelligence Gathering
**Domain:** Network security

## Overview

Port scanning maps which hosts in scope answer, and which TCP/UDP ports on those hosts accept or reject traffic. The output is an evidence-backed inventory of reachable services. That inventory feeds vulnerability analysis; it is not itself a vulnerability assessment.

This activity covers both external and internal perspectives. Discovery technique and expected noise change with vantage point. Confirm live hosts first with [host discovery](host-discovery.md); after ports are mapped, name listeners with [service identification](service-identification.md). The work here is the port map: record results, and stop before turning reconnaissance into unscoped exploitation.

See [Intelligence Gathering](../../intelligence_gathering.md) for why this phase exists and how depth scales with testing level.

## Prerequisites

- Written authorization and a current in-scope address list (hostnames, IPs, CIDR blocks), including IPv6 when the client has it.
- Rules of engagement that state whether SYN, connect, UDP, and slow/evasive scans are allowed, and any rate or time-of-day limits.
- Agreement on whether service/version probes and default scripts are in scope for this phase, or deferred to vulnerability analysis.
- A place to store scanner output (`-oA` or equivalent) that will survive into reporting.
- For internal work: a sanctioned vantage point on the agreed network segment.

Out-of-scope networks, third-party ranges learned from WHOIS, and cloud-provider infrastructure must be excluded before the first packet.

## Methodology

### 1. Confirm scope and intensity

Coverage is a function of host count and remaining time, not of a single “full scan” command.

| Situation | Typical intensity |
|-----------|-------------------|
| Small set (on the order of tens of addresses) | Broader port coverage, including UDP where time allows |
| Large set (on the order of 100+ addresses) or short window | Top ports or phased scans; do not start with 1–65535 TCP+UDP+version detection on every host |
| Level 1 / compliance-driven | Repeatable, documented scans with saved output |
| Level 2+ | Same baseline, then follow-up on filtered edges, uncommon ports, and IPv6 |

The old technical guidelines used “greater than 100 IPs” as the point to drop an explicit 1–65535 range. Treat that as a planning heuristic, not a hard rule.

### 2. Discover live hosts

Do not assume ICMP echo is allowed. The full procedure is [host discovery](host-discovery.md). In short:

- **External:** ICMP is often filtered. Combine DNS, TCP probes to likely ports (for example 80/443/22), and “treat as online” only when discovery is clearly lying and the RoE allows it.
- **Internal:** ICMP, ARP (same L2), and TCP/UDP probes are usually more reliable. IPv6 needs neighbor discovery or an IPv6-capable scanner, not an IPv4 sweep copied onto a different address family.

Record both “host up” and “host did not respond.” Non-response is a finding about filtering, not proof of absence.

### 3. Map TCP ports

Default order:

1. SYN scan from a privileged scanner when RoE allows it (fewer completed handshakes, still clearly active recon).
2. Connect scan when raw sockets are unavailable (unprivileged user, some hosted jump boxes).
3. Full 1–65535 when the set is small enough or a high-value host has already been prioritized.
4. Top-ports or a documented port list on large sets, with a stated plan to deepen later.

Use ACK, Null, FIN, or Xmas scans only when you are investigating filtering behavior and the RoE permits them. They are not a substitute for a baseline SYN/connect map.

### 4. Map UDP ports

UDP is slow and easy to get wrong. A UDP miss is common; do not report “no UDP services” after a top-20 probe.

- On small or high-value sets, scan a documented UDP set (or 1–65535 if time is allocated).
- On large sets, scan high-value UDP services (DNS, SNMP, IKE, NTP, 443/QUIC, and whatever the client’s architecture implies) and say so in the notes.
- Wait for ICMP unreachable handling; “open|filtered” means you do not yet know.

### 5. Bound service identification

Version detection, default NSE, OS detection, and traceroute increase noise and dwell time. For this activity:

- Identify enough of the service to name it for the next phase (port 22 → SSH is often enough).
- Defer aggressive `-A`-style interrogation unless the engagement explicitly wants recon and vulnerability analysis collapsed, or the host set is tiny.
- Banners, TLS, SNMP, mail, and VPN discovery are [service identification](service-identification.md) (`ig.service-ident`). HTTP(S) vhosts and apps are [web surface mapping](web-surface.md).

### 6. Save evidence

Write normal, greppable, and XML (or equivalent) output for every scan that might be cited in the report. Name files by client, vantage point, and date. Resume aborted scans rather than starting a second undocumented pass.

### 7. External vs internal

| | External (`ig.external.port-scan`) | Internal (`ig.internal.port-scan`) |
|--|------------------------------------|-------------------------------------|
| Goal | What the Internet (or agreed untrusted network) can reach | What is reachable from the agreed internal vantage |
| Discovery | Expect heavy filtering; do not trust ping-only | Ping/ARP plus TCP probes; expect more live hosts |
| Noise | ISPs, WAF, and SOC will see this | Internal IDS/NAC may still alert; stay in RoE |
| IPv6 | Scan advertised AAAA/prefixes, not only v4 | Link-local and unique-local ranges if in scope |

Use the related IDs when a report or compliance mapping must distinguish vantage point. Use `ig.port-scan` when the statement applies to both.

## Tools and techniques

### Example tools

- [Nmap](https://nmap.org/) — TCP and UDP, IPv6, multiple discovery probes, and stable output formats. Usual first choice for the authoritative map.
- [Masscan](https://github.com/robertdavidgraham/masscan) — first pass of open TCP ports on large address space. Poor UDP mapper; easy to aim too hot.
- [RustScan](https://github.com/bee-san/RustScan) — fast TCP port discovery, typically followed by Nmap for confirmation and service detail.

Faster scanners produce a candidate list. Confirm with Nmap (or equivalent) at a rate the RoE allows. Cap packets per second. Do not treat unconfirmed hits as reportable services.

### Nmap (usage notes)

Nmap is an example, not a requirement.

Illustrative shapes (replace targets with in-scope lists; tune timing to RoE):

Host discovery (internal-style sweep):

```bash
nmap -sn -oA ig-host-discovery_internal_YYYYMMDD 10.25.0.0/24
```

Thorough small-set map (TCP SYN + UDP, no kitchen-sink `-A`):

```bash
nmap -sS -sU -Pn -p T:1-65535,U:1-65535 -T2 -v \
  -oA ig-port-scan_full_YYYYMMDD <target>
```

Large-set baseline (default ports, OS/service detection only if agreed):

```bash
nmap -sS -sV --top-ports 1000 -Pn \
  -oA ig-port-scan_top1000_YYYYMMDD <targets>
```

IPv6 connect scan when raw/SYN is limited:

```bash
nmap -6 -sT -Pn -oA ig-port-scan_v6_YYYYMMDD <ipv6-target>
```

Notes carried forward from the prior guidelines, updated:

- `-Pn` is the current form of `-PN` / `-P0`.
- Modern Nmap treats IPv6 as a first-class target (`-6`); do not assume only connect/ping/list scans exist.
- `-A` enables OS detection, version detection, script scanning, and traceroute together. That is often more than this activity needs.
- Full TCP+UDP 1–65535 at `-T2` is thorough and slow. Allocate time or split the work.

### When not to use a port scanner

VPN concentrators and some UDP-only services will not show up on a TCP map and may not return ICMP unreachables. Specialized discovery (IKE, STUN, vendor VPN probes) is part of [service identification](service-identification.md).

## Platform considerations

- **Windows scanner host:** connect scans (`-sT`) if raw sockets are unavailable; still prefer a Unix-like scanner for SYN/UDP volume.
- **IPv4-only scope documents:** ask once whether IPv6 exists. Many “external” footprints are dual-stack.
- **Cloud ranges:** confirm the cloud provider’s scanning policy in addition to the customer RoE.
- **Filtered vs closed:** report the state the scanner gave you. Collapsing both to “not open” hides the firewall picture.

## Common issues

- **Ping-only discovery against filtered ICMP** yields an empty host list. Change probes or use `-Pn` on a *known* in-scope list, not against the whole Internet.
- **UDP reported as closed/filtered everywhere** usually means timeout and rate, not an empty UDP surface.
- **Two undocumented scans** of the same range produce conflicting evidence. Keep one authoritative output set per vantage point.
- **Scope creep from WHOIS/CDN** pulls in third-party addresses. Exclude them and record the exclusion.
- **Treating `-A` output as a completed vulnerability analysis** skips validation. Hand the service inventory to the next phase.

## Related compliance

Activity IDs are the join key for [Issue #2](https://github.com/OpenSBK/ptes/issues/2). List control IDs only. Do not paste control text.

This activity commonly supports controls that require network discovery, external/internal testing, or demonstration that unauthorized services are identified. Exact IDs will be filled when the compliance mappings exist.

| Framework | Control IDs | Notes |
|-----------|-------------|-------|
| *(populated in Issue #2)* | | Use `ig.external.port-scan` vs `ig.internal.port-scan` when the framework splits vantage point |

## References

- [PTES Intelligence Gathering](../../intelligence_gathering.md)
- [Host discovery](host-discovery.md), [Service identification](service-identification.md)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- Prior material: `PTES_technical_guidelines.md` (External Footprinting → Port Scanning; Internal Footprinting → Ping Sweeps and Port Scanning)

## Contributors

Rewritten from the PTES technical guidelines port-scanning sections as the Issue #1 pattern page.
