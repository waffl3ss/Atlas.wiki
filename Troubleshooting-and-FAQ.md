# Troubleshooting and FAQ

## My upload tag was not applied to some hosts

Upload-time tags and colors only apply to hosts **created** by that upload. If a host already existed, for example from an earlier scan, it is left unchanged. Use **Tags: + Add** on the Hosts page to tag existing hosts in bulk. See [Host Tagging](Host-Tagging).

## Uploading HTTPX / BBOT / Nuclei data added nothing

These parsers only enrich hosts that already exist. Upload Nmap, Nessus, Lair, or Atlas Raw data first so the hosts are there.

## "Unsupported or unrecognized file type"

Atlas detects files by content. Check that the file is the tool's native output format, for example Nmap `-oX` XML, a Nessus `.nessus` export, or JSON/JSONL from Nuclei/HTTPX/BBOT. HTML or plain-text reports are not supported.

## The port export button says "No hosts found"

No host in the project has that port recorded. The panel download in the Services slide-out is stricter: it only includes hosts in that exact port/protocol/service/banner group.

## The browser shows a certificate warning

The auto-generated certificate is self-signed. Accept the warning, or install your own certificate (see [Installation](Installation#tls-certificates)).

## Docker data is not where I expected

The compose file mounts `/home/${SUDO_USER}/.atlas`. Without `sudo`, `SUDO_USER` is empty. Edit the volume path as described in [Installation](Installation#data-directory).

## I upgraded and my host tags look different

v1.1.0 introduced multi-tag support. A legacy tag like `web, dmz` was split into two tags, `web` and `dmz`. This is expected.

## Where are the logs?

- Docker: `sudo docker compose logs -f`
- systemd: `journalctl -u atlas -f`
- Binary: stdout/stderr of the process

Migration messages (`Migration applied: ...`) and parse warnings are printed there.

## How do I check which version I am running?

The version is shown at the bottom of the project sidebar and printed at startup (`Starting Atlas v1.1.0 ...`).
