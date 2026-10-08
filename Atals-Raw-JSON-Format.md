# Atlas Raw JSON Format

The Atlas Raw export packages an entire project into one JSON file. Upload it to another Atlas instance (or another project) to recreate the data. Typical uses are handing an engagement to another tester, archiving it, or merging data from several testers.

> **Handle raw exports as sensitive.** They include credentials (usernames and passwords) in plaintext.

## Detection

Atlas recognizes the file on upload by the top-level marker:

```json
{ "_atlas_export": true }
```

## Top-Level Structure

| Key | Type | Description |
|-----|------|-------------|
| `_atlas_export` | bool | Always `true` |
| `_version` | string | Format version. `1.1` since Atlas v1.1.0 (adds host `tags`). Older files report `1.0` |
| `_exported_at` | string | RFC 3339 UTC timestamp |
| `project` | object | `id`, `name`, `description`, `start_date`, `end_date`, `created_at` |
| `hosts` | array | See below |
| `services` | array | `host_id`, `port`, `protocol`, `service_name`, `version` (banner), `color`, `source` |
| `hostnames` | array | `host_id`, `hostname`, `source` |
| `findings` | array | `id`, `title`, `severity`, `cvss_score`, `cvss_vector`, `description`, `synopsis`, `solution`, `evidence`, `plugin_id`, `plugin_source`, `color`, `source` |
| `finding_hosts` | array | `finding_id`, `host_id`, `port`, `protocol`, `plugin_output` |
| `finding_cves` | array | `finding_id`, `cve` |
| `credentials` | array | `username`, `password`, `host`, `service`, `credential_type`, `notes` |
| `discovered_users` | array of strings | Usernames |
| `web_directories` | array | `host_id`, `port`, `base_domain`, `path`, `source` |
| `web_probes` | array | `host_id`, `port`, `scheme`, `url`, `title`, `status_code`, `webserver`, `content_type`, `content_length`, `tech`, `location`, `response_time`, `source` |

`host_id` and `finding_id` values refer to the `id` fields **inside the file**. Atlas remaps them to new database IDs on import.

### Host object

```json
{
  "id": 12,
  "ip_address": "10.0.0.5",
  "hostname": "dc01.corp.local",
  "os": "Windows Server 2019",
  "notes": "",
  "color": "red",
  "source": "nmap",
  "mac_address": "00:50:56:AA:BB:CC",
  "tags": ["internal", "dc", "wave-2"]
}
```

## Import Behavior

- **Hosts** are matched by IP within the target project.
  - New hosts are created with all fields from the file.
  - Existing hosts only get **empty** fields filled in (hostname, OS, MAC). Values already set are not overwritten.
  - Tags from the file are **merged** into both new and existing hosts.
- **Findings** are de-duplicated, so importing the same file twice does not create duplicates.
- The optional upload-time tag/color (see [Uploads and Parsers](Uploads-and-Parsers)) applies only to hosts the import creates.

## Backward Compatibility

Files from Atlas before v1.1.0 have a single string `tag` on each host instead of a `tags` array:

```json
{ "ip_address": "10.0.0.5", "tag": "web-server, dmz" }
```

These still import. The string is split on commas, so the host gets the tags `web-server` and `dmz`. If a file has both `tag` and `tags`, both are merged.

Older Atlas versions can still import v1.1 files. They ignore the `tags` array, and everything else imports normally.
