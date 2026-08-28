# Service Identification

**Activity ID:** `ig.service-ident`
**Related IDs:** `ig.external.service-ident`, `ig.internal.service-ident`
**Phase:** Intelligence Gathering
**Domain:** Network security

## Overview

Service identification names **what is listening** on ports already found: protocol, product if it is obvious, and enough version data to plan vulnerability analysis. The output is an annotated service inventory, not a CVE list.

[Port scanning](port-scanning.md) says a port is open. This activity says it is SSH, SMTPS, IKE, or “TLS something on 8443.” Banner grabbing, SMTP bounce fingerprinting, SNMP community probes, and VPN discovery from the old guidelines belong here as techniques. Exploitation, default-credential attacks, and full vulnerability scans do not.

## Prerequisites

- Port/host inventory from [port scanning](port-scanning.md) (and [host discovery](host-discovery.md)).
- RoE on version probes, SNMP community guesses, IKE probes, and sending mail for bounce analysis.
- Agreement that banner/version work in this phase stays **shallow**. Deep plugin scans are vulnerability analysis.

## Methodology

### 1. Identify from the least extra traffic that still names the service

Order of effort:

1. Well-known port + TLS cert / banner already returned during the scan.
2. A single handshake or banner grab (SMTP, FTP, HTTP HEAD, SSH ident).
3. Bounded version detection (`-sV` or equivalent) on the interesting set, not `-A` on the whole CIDR.
4. Protocol-specific discovery only when TCP/UDP maps are the wrong tool (IKE, some VPNs).

Stop when the next phase can pick a test procedure. “Open 443, TLS, nginx, SAN=www.example.com” is enough. “Run the full NSE vuln category” is not this activity.

### 2. Banner grabbing

Classic targets: HTTP, FTP, SMTP, SSH, IMAP, POP, custom TCP banners.

- Prefer a client that logs the exchange (Nmap version detection, OpenSSL `s_client` for TLS, a one-shot TCP client). Interactive telnet is acceptable for a single host; it does not scale and is easy to mistype into a write command.
- HTTP: `HEAD` or `OPTIONS` is usually enough for Server/headers. Odd request lines (the old “JUNK / HTTP/1.0” probes) are for fingerprinting quirks; use them sparingly and only in scope.
- Record banners verbatim in evidence. Do not tidy them into a product name until you are sure.

### 3. TLS as identification

Certificates are recon gold: SANs feed [DNS enumeration](dns-enumeration.md), issuer hints at enterprise PKI vs public CA, and protocol/cipher support is inventory for later testing.

- Connect, save the cert, list SANs and validity.
- Do not start a full TLS crypto assessment unless that is scoped as its own test.

### 4. Mail: bounce and MX identity

SMTP banners and TLS on 25/465/587 identify the gateway. A **bounce** (NDR) to an invalid address at the customer domain can add product strings in headers.

- Use a mailbox you control and that the RoE allows.
- One or two probes; this is fingerprinting, not a mail-bomb.
- Header analysis happens on your copy of the NDR. Gmail-as-inbox was an old convenience example, not a requirement.

### 5. SNMP (usually internal, sometimes leaked external)

SNMP is UDP, stateless, and silent on a wrong community. “No response” means unreachable, not running, wrong community, or lost datagram — same caveats as the old guidelines.

- Probe only in-scope addresses, at a low rate, with communities the RoE allows (public/private as a misconfiguration check is common; spraying a 10,000-word list is a different activity).
- A responding agent is identification (and often a high-value finding). Walking the whole tree is optional and noisy; a sysName/sysDescr get is usually enough for recon.

### 6. Services port scans miss

IPsec IKE, some SSL VPNs, and similar listeners may not appear as ordinary TCP open ports. If remote access is in scope:

- Use a dedicated IKE/VPN discovery tool against **attributed IPs**, not the Internet.
- Record product fingerprints. Do not proceed to PSK attacks unless exploitation is in scope.

War dialing, SIP user brute force, and modem hunts are **not** default external recon. Include them only when telephony is in the RoE; they are easy to aim at the wrong people.

### 7. Hand off

Produce: host, port, protocol, banner/cert summary, confidence (certain vs guessed), and “defer to VA” notes. [Web surface mapping](web-surface.md) takes HTTP(S) further (vhosts, apps). Everything else waits for vulnerability analysis.

## Tools and techniques

### Example tools

- [Nmap](https://nmap.org/) — bounded `-sV` / safe scripts to name services without a full vuln scan.
- [OpenSSL](https://www.openssl.org/) `s_client` — TLS handshake, certificate, and SANs.
- [Ncat](https://nmap.org/ncat/) — one-shot TCP/UDP banner grabs (netcat equivalents are fine).
- [ike-scan](https://github.com/royhills/ike-scan) — IKE/IPsec VPN discovery on attributed addresses.
- [Net-SNMP](https://www.net-snmp.org/) (`snmpget` / `snmpwalk`) — SNMP identification when RoE allows a documented community list.

SNMPEnum from the monolith is the method (query, wait, log), not a required script.

### Nmap version detection (usage notes)

```bash
nmap -sV --version-intensity 2 -p <ports> \
  -oA ig-service-ident_YYYYMMDD <targets>
```

Keep intensity low in recon. Raise it on a short list of unknown ports.

### Manual banner / TLS

```bash
openssl s_client -connect host:443 -servername host </dev/null
```

Use an equivalent TCP client for plaintext banners. Mail fingerprinting is an ordinary MTA conversation plus NDR headers, not a special product.

## Platform considerations

- **IPv6:** identify on AAAA targets; banners do not care about address family, your scanner might.
- **Cloud load balancers:** the banner may be the LB, not the origin. Note that in the inventory.
- **Internal:** more SNMP, more named pipes/SMB; still identification first, not share enumeration storms unless that is scoped.

## Common issues

- **Calling `-A` a completed VA.** Scripts and OS detect belong in a later phase or a clearly scoped combo test.
- **Banner = version = vulnerable.** Banners lie; validation is vulnerability analysis.
- **SNMP “nothing found”** reported as “SNMP secure” after one timeout.
- **IKE against the wrong /16** because WHOIS was shared hosting.

## Related compliance

Activity IDs are the join key for [Issue #2](https://github.com/OpenSBK/ptes/issues/2). List control IDs only. Do not paste control text.

| Framework | Control IDs | Notes |
|-----------|-------------|-------|
| *(populated in Issue #2)* | | Supports service inventory, insecure-protocol identification, and evidence for later control tests |

## References

- [PTES Intelligence Gathering](../../intelligence_gathering.md) — Banner grabbing, SNMP, SMTP bounce, mapping versions
- [Port scanning](port-scanning.md)
- Prior material: `PTES_technical_guidelines.md` (Banner Grabbing, SNMP Sweeps, SMTP Bounce Back; VPN ike-scan under specialized scanners)

## Contributors

Rewritten from the PTES banner, SMTP, SNMP, and VPN-discovery notes as one recon activity.
