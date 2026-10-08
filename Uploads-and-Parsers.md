# Uploads and Parsers

The Uploads page ingests scan files into the project. Drag files onto the drop zone or click it to browse. Multiple files can be uploaded at once.

## Upload Options

*Added in v1.1.0.*

Above the drop zone:

| Option | Effect |
|--------|--------|
| **Tag new hosts** | One or more comma-separated tags added to every host **created** by the upload |
| **Color new hosts** | A color applied to every host **created** by the upload. **Auto** keeps the default yellow-then-grey behavior |

Hosts that already existed in the project are **not** modified by these options. See [Host Tagging](Host-Tagging).

Invalid input (an unknown color, or a tag longer than 64 characters) rejects the upload with an error before anything is ingested.

## Supported Formats

Atlas detects the file type from its contents. The extension is only a hint.

| Format | Detection | Creates hosts? | Imports |
|--------|-----------|----------------|---------|
| Nmap XML | `.xml` with Nmap structure | Yes | Hosts (IP, hostnames, MAC, OS), open/tcpwrapped services (port, protocol, name, product+version banner) |
| Nessus | `.nessus` | Yes | Hosts, services, findings with severity, CVSS, description, solution, CVEs, plugin output, affected host mapping |
| Nuclei | Nuclei JSON/JSONL | No | Findings mapped to existing hosts |
| BBOT | BBOT JSON output | No | Enrichment for existing hosts |
| HTTPX | HTTPX JSONL | No | Web probes (status, title, server, tech, redirect) for existing hosts |
| Lair JSON | JSON with `longIpv4Addr` | Yes | Hosts (with tags), services, findings, credentials |
| Atlas Raw JSON | JSON with `_atlas_export: true` | Yes | Everything. See [Atlas Raw JSON Format](Atlas-Raw-JSON-Format) |

## Processing Order

When several files are dropped together, Atlas uploads them in this order so that supplemental data has hosts to attach to:

1. Nmap
2. Nessus
3. Nuclei
4. BBOT
5. HTTPX
6. Lair
7. Atlas Raw

The order is a best-effort guess from filenames. If you upload BBOT/HTTPX/Nuclei data on its own, upload the Nmap or Nessus data first.

## De-duplication

- Hosts are matched by IP within the project. Re-uploading a scan fills in missing OS/MAC data on existing hosts but never overwrites values you have set.
- Services are skipped when the same host already has the identical port/protocol/name/banner.
- Hostnames are de-duplicated per host.

## Errors and Warnings

If a file is unrecognized, fails to parse, or tags/colors cannot be applied, the upload dialog lists each problem with the file name. The page reloads after you acknowledge the message, so you can see which uploads did succeed.

## Managing Uploads

The table lists each upload's file name, detected tool, size, uploader, and time. Deleting an upload removes the stored file and its record. **Data already imported from it is kept.**
