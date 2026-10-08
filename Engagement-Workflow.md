# Engagement Workflow

An end-to-end example of running an internal + external assessment in Atlas. Adapt it to your own methodology.

## 1. Create the project

From **Projects**, click **Create Project**, then enter the engagement name and dates. Add teammates under **Settings** so they can see the project.

On the **Exports** page, add an export tag for the client or engagement ID (for example `ACME-2026Q4`). It is used later for PlexTrac.

## 2. Ingest discovery scans, tagged by origin

Tag each scan with where it came from as you upload it. Tags apply only to hosts the upload *creates*, so the first scan to find a host determines its origin tag.

| Upload | Tag new hosts | Color new hosts |
|--------|---------------|-----------------|
| `external_tcp_full.xml` (Nmap) | `external` | Auto |
| `internal_sweep.xml` (Nmap) | `internal` | Auto |
| `internal_auth.nessus` | `internal, credentialed` | Auto |

Then upload supplemental data (`httpx.jsonl`, `nuclei.jsonl`, BBOT output). These enrich the existing hosts and do not create new ones.

## 3. Triage by segment

On **Hosts**:

1. Filter the tag dropdown to `internal`.
2. Select all, then **Tags: + Add** `wave-1` to mark the first batch you are working.
3. Cycle host colors as you work (for example blue = in progress, green = done, red = compromised).

Add role tags as you identify systems: `dc`, `sql`, `adcs`, `jenkins`. Use the [Host Detail](Host-Detail) info panel for one-offs, or bulk tags for groups.

## 4. Feed tools with port host lists

On **Services**, click **IPs** on a row to download `hosts_port_<port>.txt`:

```bash
# SMB signing / relay targets
nxc smb hosts_port_445.txt --gen-relay-list relay.txt

# RDP spray
nxc rdp hosts_port_3389.txt -u users.txt -p 'Season2026!' --continue-on-success

# MSSQL
nxc mssql hosts_port_1433.txt -u sa -p sa

# Web
httpx -l hosts_port_8080.txt -title -tech-detect -json -o httpx_8080.jsonl
```

Upload any new tool output back into Atlas to keep the dataset current.

For a segment-specific list (for example only `dmz` hosts), filter **Hosts** by tag, select all, and **Export IPs** to get `hosts_tag_dmz.txt`.

## 5. Record findings and credentials

- Nessus and Nuclei findings arrive automatically. Add manual findings from **Findings**, then fill in description, remediation, evidence, CVEs, and affected hosts on the finding detail page.
- Log credentials on **Credentials** as you obtain them. They appear on each matching host's Credentials tab.
- Add enumerated usernames on **Discovered Users** (bulk paste or `.txt` upload).

## 6. Hand off or report

- **PlexTrac** - one button generates the Assets and Findings CSVs. Pick the export tag. Host tags appear in the assets `tags` column.
- **Lair** - full JSON for Lair-based workflows, tags included.
- **Generate Raw** - hand the entire project, tags included, to another tester. They upload it on their own Atlas instance.
