<p align="center">
  <img src="https://raw.githubusercontent.com/waffl3ss/Atlas/main/static/img/logo.png" alt="Atlas Logo">
</p>

# Atlas Wiki

Atlas is a self-hosted web application for managing penetration testing engagements. It ingests scan output from common tools, tracks hosts and services, documents findings and credentials, and generates exports for reporting platforms.

This wiki covers installation, every page of the UI, the file formats Atlas reads and writes, and practical engagement workflows. The [README](https://github.com/waffl3ss/Atlas#readme) has a condensed overview.

**Current version:** v1.1.0

---

## Getting Started

- [Installation](Installation) - Docker, building from source, systemd, TLS certificates, default credentials
- [Engagement Workflow](Engagement-Workflow) - an end-to-end example of running an assessment in Atlas

## Using Atlas

- [Projects and Dashboard](Projects-and-Dashboard)
- [Hosts](Hosts) - host list, colors, filtering, bulk operations
- [Host Detail](Host-Detail) - per-host tabs and the info panel
- [Host Tagging](Host-Tagging) - tagging at upload time, in bulk, and per host
- [Services](Services) - aggregated services and port host list exports
- [Findings](Findings) - findings list and finding detail
- [Credentials and Users](Credentials-and-Users) - credentials and discovered usernames
- [Uploads and Parsers](Uploads-and-Parsers) - supported scan formats and how they are ingested
- [Exports](Exports) - PlexTrac, Lair, Atlas Raw, and text list exports

## Reference

- [Atlas Raw JSON Format](Atlas-Raw-JSON-Format)
- [Administration](Administration) - user management, ngrok tunnels, database reset
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
