# Hosts

The Hosts page lists every target system discovered or manually added in the project. IPs sort numerically, so `192.168.1.18` comes before `192.168.1.168`.

## Columns

| Column | Description |
|--------|-------------|
| Checkbox | Selects the host for bulk operations |
| Color dot | Status marker. Click to cycle colors |
| IP Address | Links to [Host Detail](Host-Detail). The primary hostname is shown in parentheses |
| Tags | Every tag on the host, shown as chips. See [Host Tagging](Host-Tagging) |
| Source | The tool that created the host (`nmap`, `nessus`, `lair`, `manual`, and so on) |
| Last Modified By | The last user to change the host |

## Colors

Click a host's dot to cycle through **grey -> green -> blue -> yellow -> orange -> red**. Colors carry no fixed meaning, so pick a convention for your team. One common scheme:

| Color | Suggested meaning |
|-------|-------------------|
| Grey | Not yet reviewed |
| Yellow | New host with no services/findings yet (Atlas sets this automatically) |
| Blue | In progress |
| Green | Done / nothing found |
| Orange | Interesting, follow up |
| Red | Compromised / critical |

Automatic coloring: hosts created by an upload start **yellow** and switch to **grey** once they have services or findings. If you choose a color at upload time, that color is used instead (see [Uploads and Parsers](Uploads-and-Parsers)).

## Filtering

- **Search** - matches IP, hostname, or tag text
- **Tag dropdown** - All tags, Untagged, or one specific tag (with host counts)
- **Color dots** - toggle each color on or off
- **Clear** - resets all filters

Hidden rows are automatically unselected, so bulk actions only touch what you can see.

## Adding Hosts

The **+ Add Hosts** dropdown offers:

- **Add Host** - a single IP
- **Bulk Add** - paste IPs, one per line. Duplicates already in the project are skipped

Manually added hosts have source `manual` and start yellow.

## Bulk Operations

Select hosts to reveal the selection bar:

| Action | Description |
|--------|-------------|
| Color dots | Set every selected host to that color |
| Tags: + Add | Add one or more comma-separated tags to every selected host |
| Tags: - Remove | Remove one or more tags from every selected host |
| Export IPs | Download the selected IPs, one per line, as `hosts_selected.txt`. When a tag filter is active, the file is named `hosts_tag_<tag>.txt` |
| Delete Selected | Permanently delete the hosts and all their services, hostnames, and finding associations |

### Quick recipe: IP list for a tag

1. Choose the tag in the tag dropdown.
2. Tick the header checkbox to select all visible hosts.
3. Click **Export IPs** to get `hosts_tag_<tag>.txt`.

For IP lists by **port**, use the [Services](Services) page instead.
