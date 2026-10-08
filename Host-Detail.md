# Host Detail

Click any IP on the [Hosts](Hosts) page to open its detail view. The **left/right arrows** move to the previous/next host in IP order, and the current tab is kept while navigating.

## Tabs

| Tab | Contents |
|-----|----------|
| **Services** | Port, protocol, service name, and banner for this host. Add, delete, bulk delete, and color-code individual services |
| **Issues** | Findings associated with this host, with severity and port/protocol. Removing an issue here only unlinks the host. The finding itself stays |
| **Hostnames** | Every hostname seen for this host and the tool that reported it. Add, bulk delete, and set the default (display) hostname |
| **Credentials** | Credentials whose host matches this host's IP or any of its hostnames. Add and bulk delete |
| **Web Directories** | Discovered web paths, grouped by port |
| **Web Stats** | HTTPX probe results: status code (color-coded by class), title, web server, technologies, redirect location |
| **Delete** | Permanently remove the host and all associated data |

## Info Panel

The panel pinned to the bottom of the page shows:

| Field | Editable | Notes |
|-------|----------|-------|
| IP Address | No | |
| MAC Address | No | Filled from Nmap/Nessus/Lair when available |
| Hostname | Via Hostnames tab | The default hostname |
| Color | Yes | Click the dot to cycle |
| OS | Yes | **Edit** button |
| Tags | Yes | **Add** button adds comma-separated tags. The **x** on a chip removes that tag. See [Host Tagging](Host-Tagging) |
| Source | No | Tool that created the host |
| Updated By | No | Last user to modify the host (including tag changes) |
