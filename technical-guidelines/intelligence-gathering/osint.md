# OSINT Process

**Activity ID:** `ig.osint`
**Phase:** Intelligence Gathering
**Domain:** OSINT (organization and people)

## Overview

Open-source intelligence collects **public** information about the organization and the people around it. The output is context: legal entities, locations, relationships, published technologies, names, and contact patterns. That context feeds technical recon (extra domains, cloud clues, vendor portals) and later social-engineering or phishing *only when those activities are in the rules of engagement*.

This page is the process for company and people research. Mapping computers — WHOIS on netblocks, DNS, port scans — lives in the [technical recon](README.md) pages. Do not mix a job-posting review into a port-scan report, and do not treat a LinkedIn scrape as host discovery.

See [Intelligence Gathering](../../intelligence_gathering.md) for levels (compliance-driven vs deep manual work) and for the distinction among passive, semi-passive, and active collection.

## Prerequisites

- Written authorization. Confirm whether people-focused collection, paid databases, and contact with employees are allowed.
- A named legal entity (or list of brands/subsidiaries) from pre-engagement. Do not invent extra companies into scope.
- Agreement on privacy: public does not mean “fair game for harassment.” Collection for the test is not a background check business.
- Time budget. Level 1 is mostly automated/public search. Level 2–3 is corroboration and people mapping and will consume calendar if unconstrained.

Covert on-site work, dumpster diving, and HUMINT under pretext are **not** this process. They are physical/social-engineering activities with their own authorization.

## Methodology

### 1. Frame the questions

Write down what the engagement actually needs. Typical questions:

- What legal names, brands, and subsidiaries exist, and which are in scope?
- Where does the organization say it operates (offices, brands, cloud regions)?
- What technologies do they advertise (careers, vendor case studies, status pages)?
- Which public domains, email patterns, and remote-access portals should technical recon verify?
- For people: which roles matter (admins, executives, help desk), and what is *publicly* attributed to them?

If the test is a narrow external assessment of three IPs, stop after enough OSINT to confirm those IPs and related names. Do not produce a full org chart because the template has a heading for one.

### 2. Collect at the agreed intensity

| Level | Typical OSINT |
|-------|----------------|
| Level 1 | Entity name, primary website, careers/tech hints, obvious domains, published contact/email pattern |
| Level 2 | Subsidiaries, filings, partners, document metadata from *published* files, public professional profiles for key roles |
| Level 3 | Deep relationship mapping, long-running social presence analysis, paid sources if contracted |

Stay **passive or semi-passive** unless the RoE allows active interaction with people or properties. Querying public websites, registries, and archives is expected. Creating fake social profiles to befriend staff is not this activity unless explicitly authorized as social engineering.

### 3. Organization

Work the public record, then the organization’s own publishing.

- **Legal entity:** search the filing jurisdiction (secretary of state or equivalent). Record officers and addresses only as they appear. Do not maintain a 50-state URL table; jurisdictions change. International entities need the local company register, not a US-only habit.
- **Locations and pervasiveness:** HQ vs branches vs shared buildings. Remote sites often have weaker physical and network practice; note them for later physical or internal work, do not scan them without scope.
- **Relationships:** advertised partners, suppliers, “powered by” vendors, charity and conference ties. Use these as *leads* (SSO, VPN, shared ticketing), then confirm with the customer before treating third parties as targets.
- **Communications:** press, blogs, RFPs/RFQs, status pages, GitHub/GitLab orgs that are clearly theirs. Job openings are one of the most reliable **technology** clues (Solaris admin, CCNA, specific SaaS).
- **Filings and finance (when relevant):** annual/quarterly reports, procurement, professional licenses. Useful for key names and risk language; not useful as a network map by themselves.
- **Published documents:** PDFs and office files on the public site often carry metadata (authors, paths, printers, software). Extract metadata from files the organization chose to publish. Do not treat that as a license to brute-force file shares.

### 4. People

People OSINT supports targeting *roles*, not stalking.

- Start from the organization’s own staff directory, press pages, and professional listings the person or company made public.
- Record: name, role, public email or handle pattern, public technical talks or posts that name internal tools.
- Email addresses and handles are **inventory for later authorized use** (password-spray against an in-scope IdP, phishing if in RoE). Harvesting is not “send malware to the CEO.”
- Court records, political donations, and license registries appear in the older standard as Level 2–3 sources. Use them only when they answer an engagement question and the RoE allows it. They are easy to abuse and easy to get wrong.
- Location from photo metadata or check-ins is Level 2–3 and often out of scope for a network test. Skip it unless physical or social engineering is in scope.

Corroborate before treating a name as an employee. Homographs and outdated pages are common.

### 5. Hand off to technical recon

OSINT is done when you can give technical recon a list, not a novel:

- Candidate domains and sub-brands
- Email / username pattern
- Named SaaS, VPN, and mail products
- People/roles only if they affect the test (IT, security, executives for phishing)

Technical recon then proves or discards those leads with [target attribution](target-attribution.md) and [DNS enumeration](dns-enumeration.md). Items that are not the customer’s get written down as exclusions.

### 6. Record provenance

Every claim needs a source URL or registry snapshot and a date. OSINT goes stale. If two sources disagree, say so; do not pick the more interesting story.

## Tools and techniques

Tools are examples. Search engines, the organization’s site, and the correct registrar/RIR already cover Level 1.

### Example tools

- [Internet Archive Wayback Machine](https://web.archive.org/) — retired hostnames, old careers pages, and forgotten apps.
- [theHarvester](https://github.com/laramies/theHarvester) — first-pass names, emails, and hosts from public sources. Treat every hit as unconfirmed.
- [ExifTool](https://exiftool.org/) — metadata from files the organization published. GUI equivalents are fine.
- [Maltego](https://www.maltego.com/) — relationship graphs. Visualization is not evidence by itself.

### Search and archives

Site search and cached copies complement the Archive. Image search only when you are matching a logo or screenshot the org published (vendor case studies), not for tracking individuals.

### Entity and people directories

Company registers in the relevant country, professional networks, and conference programs for role confirmation. Paid aggregators (business databases, news archives) when the contract includes them. They are not more “true” than primary filings.

Do not copy vendor how-tos for scraping platforms that prohibit it. If the only way to get the data is to violate a site’s terms or the RoE, skip it.

## Platform considerations

- **Jurisdiction:** what is public in one country is protected in another. Follow the engagement’s legal advice, not a US-centric checklist.
- **Subsidiaries and M&A:** extra domains often appear here. Flag them; do not scan until the customer includes them.
- **Personal vs corporate accounts:** staff tweet from personal accounts. Attribution to the employer needs more than a bio emoji.

## Common issues

- **Scope creep by curiosity.** A fascinating lawsuit is still out of scope if it does not change the test.
- **Treating search hits as assets.** CDN, recruiting microsites, and agencies will appear in the same queries.
- **Stale people data.** Job posts and LinkedIn lag reality by months.
- **Mixing OSINT into the scan report** without a source. Auditors cannot replay a vibe.
- **Active contact with staff** under an OSINT label. That is social engineering.

## Related compliance

Activity IDs are the join key for [Issue #2](https://github.com/OpenSBK/ptes/issues/2). List control IDs only. Do not paste control text.

| Framework | Control IDs | Notes |
|-----------|-------------|-------|
| *(populated in Issue #2)* | | Often supports scoping, data-protection, and “know your attack surface” narratives; rarely a substitute for technical testing |

## References

- [PTES Intelligence Gathering](../../intelligence_gathering.md) — OSINT, corporate, individual, covert gathering (covert is out of this page)
- [Target attribution](target-attribution.md) — proving network ownership after OSINT names a domain
- Prior material: `PTES_technical_guidelines.md` (Intelligence Gathering → OSINT)

## Contributors

Rewritten as the Issue #1 OSINT process page (organization and people). State-by-state registry URL tables and tool walkthroughs from the monolith are not carried forward.
