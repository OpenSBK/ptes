# DNS Enumeration

**Activity ID:** `ig.dns-enum`
**Phase:** Intelligence Gathering
**Domain:** Network security

## Overview

DNS enumeration expands **names** that belong to in-scope domains into addresses, mail and name-server infrastructure, and extra hostnames the customer did not list. The output is a name inventory with record types and the IPs they resolve to, ready for attribution checks and [host discovery](host-discovery.md).

This is technical recon against DNS as a system. Collecting people’s personal domains or social handles belongs in [OSINT](osint.md).

## Prerequisites

- In-scope base domains (and permission to query public DNS for them).
- [Target attribution](target-attribution.md) in progress so newly found IPs can be kept or dropped.
- RoE on **brute-force** and **zone-transfer** attempts: AXFR is active recon against the nameserver; high-rate subdomain guessing can look like abuse.

## Methodology

### 1. Map the published zone, quietly first

From the registrar/NS set:

- `SOA`, `NS`, `MX`, `TXT` (SPF, DKIM, DMARC, verification tokens), `A`/`AAAA` for the apex and `www`.
- `SRV` and well-known names (`autodiscover`, `vpn`, `mail`, `sts`) as a short dictionary, not a 10-million-word list.

This semi-passive pass should look like ordinary Internet use. It already yields mail and IdP clues.

### 2. Attempt zone transfer only as a test of the nameserver

AXFR/IXFR against each NS is a misconfiguration check, not the primary discovery method.

- Use `dig`/`host` (or equivalent) against each NS, not only against a recursive resolver.
- Success is a finding **and** a complete name list. Copy it into evidence.
- Failure (refused) is the expected modern result. Continue with other methods.
- Do not AXFR a third-party DNS host against other customers’ zones.

### 3. Reverse DNS on attributed ranges

PTR records on in-scope CIDRs often name internal conventions (`fw1`, `dev-sql-02`) even when forward records were never published. No PTR is normal; it is not a failure of the activity.

### 4. Expand names without pretending you have the zone

Combine:

- Certificate transparency (SANs and CN) for the registered domains.
- Search and archive hints from OSINT (old hostnames on the public site).
- Wordlist or permutation guessing **at a rate the RoE allows**, aimed at the in-scope domains only.
- IPv6: AAAA and `ip6.arpa` where prefixes were attributed.

Every new name goes back through attribution: CNAME to `customer.cdn.net` is not “scan the CDN PoP.”

### 5. Record the inventory

For each name: record type, value, TTL if relevant, source (AXFR, CT, brute, PTR), and in-scope decision. This list is the input to host discovery and [web surface mapping](web-surface.md) (vhosts).

## Tools and techniques

Examples, not mandates. Prefer a resolver you control so you can explain the answers.

### Example tools

- [dig](https://bind9.readthedocs.io/en/latest/manpages.html#dig) (ISC BIND) — authoritative lookups, AXFR, and PTR. `host` and `drill` are equivalents for the same jobs.
- [Amass](https://github.com/owasp-amass/amass) — candidate generator (passive sources plus optional brute). Verify every hit with a logged lookup.
- [subfinder](https://github.com/projectdiscovery/subfinder) — fast passive candidate generator. Same verification rule.
- [dnsrecon](https://github.com/darkoperator/dnsrecon) — AXFR, reverse, and brute in one workflow when you want a single DNS-focused enumerator.

Older PTES names (Fierce, DNSEnum, dnsdict6) are the same methods. Prefer a maintained tool.

### Core lookups

```bash
dig NS example.com +noall +answer
dig AXFR example.com @ns1.example.com
dig -x 203.0.113.10
```

[crt.sh](https://crt.sh/) (and other CT APIs) is a source for historically issued names, not a DNS server.

Do not treat a search-engine scrape as authoritative DNS. Nmap DNS scripts are optional; they are not required to “do DNS.”

## Platform considerations

- **Split DNS:** external NS will not show internal names. That is expected on an external test; do not report “DNS is empty” as a hole if the corp zone is internal-only.
- **DNSSEC:** broken chains are a finding; they are not a zone dump.
- **Wildcard records:** `*.example.com` → same IP makes brute-force look huge. Detect wildcards before celebrating 50,000 hosts.
- **IPv6:** enumerate AAAA; PTR space is large — stick to attributed prefixes.

## Common issues

- **Bruting a CDN or parking wildcard** and calling it 10,000 assets.
- **Using Google as the SOA.** Recursion plus search ads are not zone data.
- **AXFR against the ISP’s NS** for a domain they host among thousands.
- **Skipping MX/TXT** and missing the actual mail and IdP estate.

## Related compliance

Activity IDs are the join key for [Issue #2](https://github.com/OpenSBK/ptes/issues/2). List control IDs only. Do not paste control text.

| Framework | Control IDs | Notes |
|-----------|-------------|-------|
| *(populated in Issue #2)* | | Often cited for attack-surface completeness and DNS hygiene (open AXFR) |

## References

- [PTES Intelligence Gathering](../../intelligence_gathering.md) — DNS discovery, forward/reverse, brute, zone transfers
- [RFC 1034 / 1035](https://www.rfc-editor.org/rfc/rfc1035) (DNS), [RFC 5936](https://www.rfc-editor.org/rfc/rfc5936) (AXFR)
- Prior material: `PTES_technical_guidelines.md` (Zone Transfers, Reverse DNS, DNS Bruting)

## Contributors

Rewritten from the PTES technical guidelines DNS sections; tool-specific Fierce2/DNSEnum walkthroughs not carried forward.
