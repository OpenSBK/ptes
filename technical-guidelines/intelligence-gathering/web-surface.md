# Web Surface Mapping

**Activity ID:** `ig.web-surface`
**Phase:** Intelligence Gathering
**Domain:** Application security

## Overview

Web surface mapping inventories **HTTP(S) hosts, virtual hosts, and obvious applications** that the external (or agreed) vantage can reach. The output is a list of URLs/vhosts, a first-pass technology guess, and notes on what looks like origin vs CDN vs third-party.

This is recon of computer systems that speak HTTP. It is not a web application penetration test: no authenticated crawling for business-logic flaws, no full scanner policy, no exploit proof. Those belong in vulnerability analysis. Finding that `https://vpn.example.com` and `https://jira.example.com` exist *is* this activity.

## Prerequisites

- Names from [DNS enumeration](dns-enumeration.md) and HTTP(S) ports from [port scanning](port-scanning.md) / [service identification](service-identification.md).
- RoE for Host-header enumeration, directory wordlists, and touching staging hosts.
- Customer confirmation that third-party tickets/status/SaaS URLs found in OSINT are in or out of scope.

## Methodology

### 1. Build the candidate URL list

Sources, merged and de-duplicated:

- Every name that resolved in-scope with a web port open.
- Certificate SANs that still resolve to attributed IPs.
- `http://` vs `https://`, default and non-default ports (8000, 8443, 8080, 3000, …).
- Redirects: follow a bounded number and record the final host (may leave scope).

### 2. Enumerate virtual hosts

One IP often serves many names. For each web IP:

- Request with each known `Host` value from DNS/CT.
- If RoE allows, try a short vhost wordlist against that IP only.
- Search/OSINT (“IP to hostname”) is a lead, not proof.

Document: IP, Host header, HTTP status, `Server`/`Location`, whether TLS SAN matched.

### 3. Identify the application as inventory

For each live vhost, collect enough to name it:

- Title, redirects, login form presence, product headers or error pages.
- `robots.txt` and `sitemap.xml` as **published maps**, not as a crawl charter.
- Technology clues (platform headers, cookies, well-known paths) at fingerprint depth.

The older standard’s “weak OTS app / plugin” hunt is **prioritization for VA**, not a license to run a full web scanner in IG. Flag “looks like outdated WordPress” and move on.

### 4. Separate origin, edge, and neighbor

| What you see | Recon handling |
|--------------|----------------|
| Customer name, customer cert, attributed IP | In-scope origin or customer-controlled edge |
| Customer hostname, CDN IP | In-scope **hostname**; origin testing needs RoE/provider rules |
| Shared cookie domain or SSO to a vendor | Note vendor; do not scan the vendor estate |
| Parking page / domain for sale | Exclude; feed back to attribution |

### 5. Stop before vulnerability analysis

Out of this activity:

- Authenticated application testing
- SQL/XSS proof, crawler+scanner policies, fuzzing
- Password attacks against the login form (unless the engagement collapsed IG+VA on purpose and RoE says so)

Hand the URL inventory to vulnerability analysis with fingerprints and priority flags.

## Tools and techniques

Examples, not mandates.

### Example tools

- [curl](https://curl.se/) — saved request/response for evidence; Host-header checks; follows a bounded redirect chain.
- [httpx](https://github.com/projectdiscovery/httpx) — probe many candidate URLs/vhosts and keep status, title, and tech hints.
- [WhatWeb](https://github.com/urbanadventurer/WhatWeb) — application/platform fingerprint for inventory. Treat versions as hints (the older WAFP mention is the same idea).
- [ffuf](https://github.com/ffuf/ffuf) — short vhost or path wordlists when the RoE allows. Not a full crawler.

A browser plus [Nmap](https://nmap.org/) `http-*` scripts at **default/safe** depth is enough on a small set. Screenshot or HTML snapshot of the landing page is useful evidence; a 10,000-request spider is not recon.

## Platform considerations

- **HTTP/2 and HTTP/3:** clients must speak what the edge speaks or you will mis-report “down.”
- **IPv6-only vhosts** exist; map AAAA names, not only v4 scan results.
- **API hosts** (`api.`, `graphql`, `/v1`) are part of the surface. Record them; do not start API abuse testing here.
- **Mobile or thick-client backends** often appear only as hostnames in OSINT or certs — still this activity once they speak HTTP.

## Common issues

- **Testing the CDN PoP** and writing findings against Cloudflare.
- **One IP, one host** assumption missing the admin vhost.
- **Calling a tech fingerprint a CVE.**
- **Scope bleed** into Google, Okta, or GitHub because the login button linked there.

## Related compliance

Activity IDs are the join key for [Issue #2](https://github.com/OpenSBK/ptes/issues/2). List control IDs only. Do not paste control text.

| Framework | Control IDs | Notes |
|-----------|-------------|-------|
| *(populated in Issue #2)* | | Supports external attack-surface and “public applications identified” evidence; web *testing* maps later |

## References

- [PTES Intelligence Gathering](../../intelligence_gathering.md) — Web application discovery, virtual host detection
- [DNS enumeration](dns-enumeration.md), [Service identification](service-identification.md)
- Prior material: `PTES_technical_guidelines.md` (web discovery notes under External Footprinting)

## Contributors

Rewritten from PTES external footprinting web/vhost notes as recon inventory, not application VA.
