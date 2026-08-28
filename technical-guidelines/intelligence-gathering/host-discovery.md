# Host Discovery

**Activity ID:** `ig.host-discovery`
**Related IDs:** `ig.external.host-discovery`, `ig.internal.host-discovery`
**Phase:** Intelligence Gathering
**Domain:** Network security

## Overview

Host discovery determines **which addresses in an attributed set appear live** from the tester’s vantage point. The output is a live list, a no-response list, and notes on how liveness was decided (ICMP, TCP probe, ARP, DNS already resolved, and so on).

This activity is not a port map. [Port scanning](port-scanning.md) follows on the live set (and, when RoE requires it, on the “dark” set with `-Pn`-style treatment). Internal ping sweeps from the old guidelines live here; external work uses the same idea with different probes.

## Prerequisites

- Attributed, in-scope CIDRs and discrete IPs from [target attribution](target-attribution.md) and names from [DNS enumeration](dns-enumeration.md).
- RoE for ICMP, ARP, and TCP/UDP probes, including rate limits.
- For internal: a sanctioned segment. Do not discover “the rest of the campus” by following DHCP into out-of-scope VLANs.

## Methodology

### 1. Do not trust a single probe

Liveness is vantage-specific.

| Vantage | Typical probes | Failure mode |
|---------|----------------|--------------|
| External | TCP SYN/ACK to 443/80/22; ICMP if it happens to work; already-known DNS names | ICMP-only sweep returns nobody; firewall still forwards 443 |
| Internal same L2 | ARP / Neighbor Discovery, then ICMP and TCP | Wireless isolation, NAC |
| Internal routed | ICMP, TCP/UDP to likely ports, traceroute only if needed | ACL “deny ICMP” with open SMB |

Record the probe set in the evidence file so a second tester can reproduce “up.”

### 2. External: start from names, then fill the CIDR

1. Resolve in-scope names (already done in DNS). Those IPs are live *as names* even if ping fails.
2. Sweep attributed CIDRs with TCP probes to a short port list, not ping-only.
3. Use “treat as online” (`-Pn` or equivalent) only for addresses the customer listed or that DNS proved, when discovery is clearly filtered. Do not `-Pn` a borrowed /8.

### 3. Internal: identify the local picture first

From the old ping-sweep practice, kept as method:

1. Note the tester’s address, mask, gateway, DNS, and DHCP options (DNS/WINS often point at directory servers).
2. Sweep the local subnet (ARP plus ICMP/TCP).
3. Expand to additional **in-scope** subnets from the RoE or from routing/DHCP — not from guessing +1 on the third octet forever.

Passive observation (DHCP, mDNS, LLMNR, p0f-style SYN analysis) is allowed when the tester is already on the wire and the RoE permits sniffing. It supplements sweeps; it does not replace a documented live list.

### 4. IPv6

Copying an IPv4 ping sweep onto IPv6 is wrong.

- Link-local: Neighbor Discovery on the attached segment (the role Alive6 played in older kits).
- Global/ULA: sweep only **attributed** prefixes; there is no “ping the /64 because we can.”
- Use an IPv6-capable scanner (`nmap -6`, platform `ping`, ND tools).

### 5. Output

- Live addresses (and MAC/vendor on local L2 if collected).
- No-response addresses (still in scope; candidates for port scan with host-discovery off).
- Discovery method per address.

Then run [port scanning](port-scanning.md).

## Tools and techniques

### Example tools

- [Nmap](https://nmap.org/) — ICMP, TCP/UDP probes, ARP, and IPv6 discovery with saved `-oA` output. Usual first choice.
- [fping](https://fping.org/) — fast ICMP sweep on internal ranges where echo is allowed.
- [arp-scan](https://github.com/royhills/arp-scan) — Layer-2 live hosts on the attached segment (internal).
- [Masscan](https://github.com/robertdavidgraham/masscan) — coarse TCP “something is there” at scale. Confirm before calling a host up.

The THC “Alive6” example in the monolith is the method (find IPv6 neighbors), not a required binary. [tcpdump](https://www.tcpdump.org/) / [Wireshark](https://www.wireshark.org/) / [p0f](https://lcamtuf.coredump.cx/p0f3/) can supplement on internal assessments when sniffing is in the RoE.

### Nmap (usage notes)

Internal-style ICMP/ARP sweep:

```bash
nmap -sn -oA ig-host-discovery_internal_YYYYMMDD 10.25.0.0/24
```

External-style TCP probe discovery (adjust ports to RoE):

```bash
nmap -sn -PS80,443,22 -oA ig-host-discovery_external_YYYYMMDD <cidrs>
```

IPv6 prefix that is already attributed:

```bash
nmap -6 -sn -oA ig-host-discovery_v6_YYYYMMDD <ipv6-prefix>
```

## Platform considerations

- **Windows:** ICMP may work internally; raw ARP/ND may need privileges or a Linux scanner.
- **Cloud:** “live” public IPs change; label elastic addresses in the notes.
- **Firewalled ICMP:** never report “zero hosts” from `-sn` without a TCP follow-up.

## Common issues

- **Ping-only external discovery** against filtered ICMP.
- **Sweeping adjacent tenants** in a shared VLAN or cloud VPC.
- **Declaring the dark set empty** instead of passing it to a bounded port scan.
- **No saved output**, so the live list cannot be audited.

## Related compliance

Activity IDs are the join key for [Issue #2](https://github.com/OpenSBK/ptes/issues/2). List control IDs only. Do not paste control text.

| Framework | Control IDs | Notes |
|-----------|-------------|-------|
| *(populated in Issue #2)* | | Use `ig.external.host-discovery` vs `ig.internal.host-discovery` when the framework splits vantage point |

## References

- [PTES Intelligence Gathering](../../intelligence_gathering.md) — Internal ranges, active recon
- [Port scanning](port-scanning.md)
- [Nmap host discovery](https://nmap.org/book/man-host-discovery.html)
- Prior material: `PTES_technical_guidelines.md` (Internal Footprinting → Ping Sweeps)

## Contributors

Rewritten from the PTES ping-sweep and IPv6 neighbor sections; Nmap man-page dumps not carried forward.
