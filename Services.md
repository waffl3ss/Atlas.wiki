# Services

The Services page aggregates services across every host in the project. Rows are grouped by **port + protocol + service name + banner**, and each row shows how many hosts run that exact service.

## Viewing Hosts for a Service

Click a row to open the slide-out panel listing every host IP for that service group.

- **Clipboard** button - copies the IP list to the clipboard
- **Download .txt** button - downloads exactly the IPs shown as `hosts_port_<port>.txt`

## Port Host Lists

*Added in v1.1.0.*

Each row has an **IPs** button that downloads `hosts_port_<port>.txt`, a plain-text file with one IP per line, sorted numerically.

| Button | What it exports |
|--------|-----------------|
| **IPs** on a row | **Every** host with that port open, across all protocols, service names, and banners. One file per port |
| **.txt** in the slide-out panel | **Only** the hosts in that specific service group (same port, protocol, service name, and banner) |

The difference matters when a port has several service rows. For example, port 445 could have one row for `SMB` with no banner and another for `SMB` with a `Samba` banner. The row button gives you all of them, while the panel button gives you only the group you clicked.

If no hosts match, Atlas shows an error instead of downloading an empty file.

These files drop straight into other tools:

```bash
nxc smb hosts_port_445.txt --gen-relay-list relay_targets.txt
nxc rdp hosts_port_3389.txt -u users.txt -p 'Winter2026!'
nuclei -l hosts_port_443.txt -t http/
```

## Filtering

Filter by port, protocol, service name, or banner text. The filters combine.

## Merging Services

Different tools name the same service differently (for example `http` vs `www`, or differing banners). To consolidate:

1. Select two or more rows.
2. Click **Merge Selected**.
3. Pick which row's service name and banner to keep.

Every selected row is rewritten to the chosen name and banner across all hosts.

## Deleting

- The **x** on a row removes that service group from every host
- **Delete Selected** removes all selected groups
