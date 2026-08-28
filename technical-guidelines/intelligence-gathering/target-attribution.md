# Target Attribution

**Activity ID:** `ig.target-attrib`
**Related IDs:** `ig.external.target-attrib`
**Phase:** Intelligence Gathering
**Domain:** Network security

## Overview

Target attribution decides **which addresses, ASNs, and cloud accounts belong to the customer** before anyone scans them. The output is an in-scope network list plus an exclusion list (CDN, shared hosting, ISP infrastructure, partners).

OSINT may propose domains and brand names. This activity proves or rejects the network side of those leads. DNS names come next in [DNS enumeration](dns-enumeration.md); do not port-scan a WHOIS hit until it is attributed and in the RoE.

## Prerequisites

- Customer-supplied domains, CIDRs, and “do not touch” lists from pre-engagement.
- Authorization to query public WHOIS/RDAP, routing databases, and certificate/public-scan datasets. These queries are not a substitute for scanning the customer.
- A place to record why each range was included or excluded.

## Methodology

### 1. Start from names, not from “the whole ASN”

1. Take domains and legal names from the statement of work and from [OSINT](osint.md).
2. Resolve registration (RDAP/WHOIS) for those **domains**.
3. Look up netblocks registered to the same organization in the relevant RIR (ARIN, RIPE, APNIC, LACNIC, AFRINIC).
4. Treat RIR org names as clues. Holding companies, brand names, and “Acme Cloud LLC” often do not match the customer’s letterhead.

Ask the customer before adding a newly discovered /16.

### 2. Use routing as a check, not as scope

BGP looking glasses and IRR objects show which origin ASN announces a prefix. That helps when:

- The customer has PI space and a known ASN.
- A prefix in WHOIS is announced by someone else (typo, stale object, or hijack — all out of scan scope until explained).

Do not scan “everything AS64500 announces” because one customer prefix lives there. Cloud and hosting ASNs are shared.

### 3. Split owned vs borrowed infrastructure

| Observation | Usual handling |
|-------------|----------------|
| Prefix registered and announced by the customer | Candidate in-scope after customer confirm |
| Address on a CDN or WAF anycast | In-scope is often the **hostname** and origin, not the anycast PoP. Confirm provider policy. |
| IaaS public IP in the customer’s account | In-scope if the customer named the account/subscription; the provider’s scan rules still apply |
| SaaS (M365, Google Workspace, GitHub) | Usually **out of infrastructure scan scope**; test via agreed app/IdP scope instead |
| Co-lo or parent-company space | Confirm who holds the RoE |

Record cloud-provider scanning requirements in addition to the customer contract.

### 4. IPv6 is in scope if it exists

AAAA records, `ip6.arpa` delegations, and RIR inet6num objects are enough to ask “do you have v6?” Many external tests still ship v4-only lists. Attribution is the moment to fix that.

### 5. Produce two lists

- **Include:** CIDRs, discrete IPs, and notes (owned vs cloud elastic).
- **Exclude:** CDN, neighbors in a SWIP, previous owners, typosquatting domains that are not theirs.

Hand both lists to [host discovery](host-discovery.md) and [port scanning](port-scanning.md).

## Tools and techniques

Examples, not mandates.

### Example tools

- [ICANN Lookup](https://lookup.icann.org/) / [RDAP](https://about.rdap.org/) — domain and registrar records. Follow referrals to the authoritative RIR; keep the transcript for evidence.
- [Hurricane Electric BGP Toolkit](https://bgp.he.net/) — origin ASN, prefixes, and looking-glass style checks. One prefix in an ASN is not scope for the whole AS.
- [RIPE Stat](https://stat.ripe.net/) — prefix, ASN, and geolocation views that complement RIR WHOIS (useful beyond RIPE-served ranges as a cross-check).
- [Team Cymru IP to ASN](https://www.team-cymru.com/ip-asn-mapping) — bulk IP → ASN mapping when the list is already attributed.

Bulk “WHOIS websites” are fine for a first look. IRR (`aut-num`, `route`, `route6`) is a consistency check against WHOIS. Certificate transparency and public scan databases suggest *candidate* IPs; they do not prove current ownership. Verify with RDAP and the customer.

## Platform considerations

- **Privacy redaction** in domain WHOIS is normal. Use RDAP, historical sources, and the customer’s own list rather than social-engineering a registrar.
- **CGNAT and shared IPs** make reverse WHOIS on a single address misleading.
- **Mergers:** netblocks lag rebranding by years. Prefer the RoE list plus customer confirmation.

## Common issues

- **Scanning the CDN.** You tested Cloudflare, not the customer.
- **Parent ASN overreach.** One announced prefix is not a hunting license for the autonomous system.
- **Stale WHOIS.** Objects outlive contracts. Check announcement *and* customer.
- **Skipping IPv6** because the spreadsheet is v4.

## Related compliance

Activity IDs are the join key for [Issue #2](https://github.com/OpenSBK/ptes/issues/2). List control IDs only. Do not paste control text.

| Framework | Control IDs | Notes |
|-----------|-------------|-------|
| *(populated in Issue #2)* | | Supports scoping, asset inventory, and “external presence” evidence |

## References

- [PTES Intelligence Gathering](../../intelligence_gathering.md) — External footprinting, WHOIS, BGP
- [ICANN](https://www.icann.org/), [IANA](https://www.iana.org/), RIR RDAP endpoints
- Prior material: `PTES_technical_guidelines.md` (Identifying IP Ranges, WHOIS, BGP looking glasses)

## Contributors

Rewritten from the PTES technical guidelines IP-range and WHOIS sections as technical recon (not OSINT).
