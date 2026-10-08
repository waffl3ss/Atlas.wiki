# Exports

Atlas produces two kinds of output: **generated exports**, which are saved on the Exports page and can be downloaded again later, and **instant downloads** of text lists from other pages.

## Generated Exports (Exports page)

| Export | Format | Contents |
|--------|--------|----------|
| **PlexTrac** (Assets) | CSV | One row per host: name, IP addresses, ports, tags, description, host FQDN, hostname, DNS name, MAC address, operating system, and the remaining PlexTrac asset template columns |
| **PlexTrac** (Findings) | CSV | One row per finding: title, severity, status, description, recommendations, references, affected assets, tags, CWE, CVE, category |
| **Lair** | JSON | Full project in [Lair framework](https://github.com/lair-framework) format, including host tags and colors (as `lair-<color>` status) |
| **Generate Raw** | JSON | Complete Atlas project data for moving it to another Atlas instance. See [Atlas Raw JSON Format](Atlas-Raw-JSON-Format) |

Generated files can be downloaded again or deleted from the list.

### Export tags (PlexTrac)

The **PlexTrac** button generates both CSVs in one go. It first asks you to pick an **export tag** from the project-level tag list in the Tags section of the Exports page (for example a client name or engagement ID). The tag you pick is written to the `tags` column of every row in both files.

For **PlexTrac Assets**, each row's `tags` column is the export tag followed by that host's own tags, comma-separated:

```
ACME-2026Q4,internal,dc
```

> Export tags are separate from host tags. An export tag labels the whole export, while a [host tag](Host-Tagging) labels an individual host.

## Instant Downloads

| Where | Button | File | Contents |
|-------|--------|------|----------|
| [Services](Services) row | **IPs** | `hosts_port_<port>.txt` | Every host with that port open |
| [Services](Services) slide-out panel | **.txt** | `hosts_port_<port>.txt` | Hosts in that exact service group |
| [Hosts](Hosts) selection bar | **Export IPs** | `hosts_selected.txt` or `hosts_tag_<tag>.txt` | Selected hosts |
| [Credentials](Credentials-and-Users) | **Export** | CSV | All credentials |
| [Discovered Users](Credentials-and-Users) | **Export** | `.txt` | All usernames |

All IP lists contain one IP per line, sorted numerically, with a trailing newline.
