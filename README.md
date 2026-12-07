# IP Toolkit

**CyberJay Field Notes · free network tools**

A single-page, browser-based toolkit for network and security engineers. No install, no account, no backend: open the page and go.

Live page (once GitHub Pages is on): https://realcyberjay-crypto.github.io/IP_Toolkit/

## Tools

| Tool | What it does |
|---|---|
| **IP Lookup** | Paste up to 50 public IPs (or any text containing them). For each IP: open ports and detected product, known CVEs sorted by KEV/CVSS/EPSS, BGP prefix, origin AS and RPKI status, reverse DNS, location, owner and abuse contact. Flags exposed management ports. CSV export. |
| **Route Check** | Source and destination IP: forward and return BGP AS paths, symmetric/asymmetric verdict, optional hop-by-hop traceroutes both ways with automatic detour, latency-jump and loop detection. |
| **Subnet Calculator** | Network, mask, wildcard, usable range for IPv4 and IPv6, ready-to-paste lines for Cisco, FortiGate, Palo Alto and Check Point, split into smaller subnets, summarize a list and find overlaps. Works offline. |
| **IOC Extractor** | Pulls IPs, domains, URLs, emails, hashes and CVE IDs out of alerts, emails or logs. Understands defanged input, can defang output, exports CSV and sends public IPs to IP Lookup. Works offline. |
| **Global Ping** | Ping, MTR or HTTP from probes around the world, with the IP each location resolved the target to. |

The top bar shows your own public IP, and a 3D globe plots IPs, routes and probes.

## Shareable links

- `…/IP_Toolkit/#203.0.113.10,198.51.100.7` runs IP Lookup for those IPs
- `…/IP_Toolkit/#route=SRC,DST` runs Route Check
- `#home`, `#lookup`, `#route`, `#subnet`, `#ioc`, `#ping` open a tool

## Data sources

All free, no API key, called directly from the visitor's browser:

- Ports, hostnames, products, CVEs: [Shodan InternetDB](https://internetdb.shodan.io) and [CVEDB](https://cvedb.shodan.io)
- BGP, RPKI, AS paths: [RIPEstat](https://stat.ripe.net)
- Owner and abuse contact: [RDAP](https://about.rdap.org)
- Reverse DNS: [Google Public DNS](https://dns.google)
- Location: [ipwho.is](https://ipwho.is), fallback [IP.SB](https://ip.sb/api/)
- Traceroute, ping, MTR, HTTP: [Globalping](https://globalping.io) (optionally [RIPE Atlas](https://atlas.ripe.net) with your own key)
- Globe: [globe.gl](https://github.com/vasturiano/globe.gl)

## Good to know

- **Lookups are passive.** IP Lookup never sends packets to the IPs you enter; it reads what public scanners and registries already know. Port data is what Shodan last saw, not a live scan.
- **Route Check and Global Ping send test traffic** (ping, traceroute, HTTP) from public probes, not from your machine.
- **IP Lookup, Route Check and Global Ping send the IPs you enter to the services above.** For customer data that must stay local, use the offline [Where Am I · Field Toolkit](https://realcyberjay-crypto.github.io/Where_Am_I_Field_Toolkit/). Subnet Calculator and IOC Extractor run entirely in the browser.
- CVEs are matched by product version: treat them as leads to verify on the device.
