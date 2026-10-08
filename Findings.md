# Findings

## Findings List

Each finding shows severity, CVSS score, title, and the number of affected hosts.

- **Severity levels** - critical, high, medium, low, informational
- **Color markers** - the same color cycle as hosts, for tracking review status
- **Filter bar** - text search plus color filtering
- **Add Finding** - manual creation with title, severity, CVSS, synopsis, description, and solution
- **Bulk actions** - select findings to change color or delete in bulk

Findings are created automatically from Nessus, Nuclei, Lair, and Atlas Raw uploads.

## Finding Detail

Click a finding title to open its detail view. The arrows move between findings.

| Tab | Contents |
|-----|----------|
| **Description** | Synopsis and detailed description, both editable |
| **Remediation** | Solution text, editable |
| **Evidence** | Proof-of-concept notes and supporting detail |
| **CVEs** | Associated CVE IDs. Add or remove one at a time or in bulk |
| **Affected Hosts** | Hosts impacted by the finding. Includes a searchable host picker that loads the selected host's services |
| **Delete** | Permanently delete the finding |

### Bulk-adding affected hosts

The Affected Hosts tab accepts one entry per line in `host:port/protocol` format:

```
10.0.0.5:445/tcp
10.0.0.20:3389/tcp
dc01.corp.local:88/tcp
```

### Info panel

Pinned at the bottom: severity badge, CVSS score, editable title, source, color, and last modified by.
