# Host Tagging

*Added in v1.1.0.*

Tags are free-form labels on hosts. A host can have any number of tags. Use them to track scope segments, scan sources, test waves, or anything else you need to slice the host list by. Common examples:

- Network segment: `internal`, `external`, `dmz`, `pci`, `ot`
- Scan origin: `jumpbox-a`, `vpn`, `onsite`
- Test phase: `wave-1`, `wave-2`, `retest`
- Role: `dc`, `web`, `sql`, `jenkins`, `printer`

## Rules

- Tags are **case-insensitive** for matching and de-duplication. `DMZ` and `dmz` are the same tag, and the first spelling used is kept.
- Wherever you can enter tags, you can enter **several separated by commas** (`internal, dc, wave-2`).
- Leading/trailing whitespace is trimmed and runs of spaces are collapsed.
- Commas cannot be part of a tag, since they are the separator.
- A single tag can be at most **64 characters**. Longer input is rejected with an error. It is not silently truncated.

## Ways to Tag Hosts

### 1. At upload time

On the **Uploads** page, fill in **Tag new hosts** before dropping files. Optionally pick a **Color new hosts** value too.

- The tags (and color) are applied **only to hosts that the upload creates**. Hosts already in the project keep their existing tags and color.
- If you drop several files at once, the same tag and color apply to new hosts from each file.
- Supplemental parsers (Nuclei, BBOT, HTTPX) never create hosts, so a tag entered for those uploads has no effect.
- The field autocompletes with tags already used in the project.

This is the fastest way to label scan data by origin. For example, upload the external Nmap scan with tag `external`, then the internal Nessus scan with tag `internal`.

### 2. In bulk from the Hosts page

1. Select hosts with the checkboxes. Use the filters plus the header checkbox to select everything visible.
2. In the selection bar, click **+ Add** or **- Remove** next to **Tags**.
3. Enter one or more comma-separated tags and confirm.

Removing a tag that a selected host does not have is a no-op for that host.

### 3. Per host

On a host's detail page, the **Tags** field in the bottom info panel shows each tag as a chip.

- **Add** opens a prompt for one or more comma-separated tags.
- The **x** on a chip removes that tag.

## Filtering by Tag

The Hosts page filter bar has a tag dropdown:

- **All tags** - no tag filtering
- **Untagged** - only hosts with no tags
- **&lt;tag&gt; (count)** - only hosts carrying that tag

The text search box also matches tag text, so typing `wave` finds hosts tagged `wave-1` and `wave-2`.

Tag, text, and color filters combine. For example, "tag `internal` + only red hosts" shows internal hosts you have marked red.

## Exporting Tagged Hosts

- **IP list** - filter the Hosts page by tag, select all, and click **Export IPs**. The file is named `hosts_tag_<tag>.txt`.
- **PlexTrac Assets** - each host's tags are written to the `tags` column, after the optional export tag.
- **Lair** - written to each host's `tags` array.
- **Atlas Raw JSON** - written to each host's `tags` array. See [Atlas Raw JSON Format](Atlas-Raw-JSON-Format).

## Importing Tags

| Source | Behavior |
|--------|----------|
| Atlas Raw JSON (v1.1.0+) | `tags` array is merged into the host (new and existing hosts) |
| Atlas Raw JSON (pre-v1.1.0) | Legacy `tag` string is split on commas and merged |
| Lair JSON | Host `tags` array is merged into the host |
| Upload-time tag | Added to newly created hosts only |

Imported tags are always **merged**. Atlas never removes tags during an import.

## Upgrading from v1.0.x

Earlier versions had one free-text `tag` per host. On first start of v1.1.0, the `migrate_host_tags` migration copies every legacy value into the new tag table, splitting on commas, and then clears the old column. Nothing needs to be done by hand.
