# Credentials and Users

## Credentials

The Credentials page stores authentication material found during the engagement.

- **Add** - username, password, host, service, type (for example SSH, HTTP, NTLM), and notes
- **Bulk delete** - via checkbox selection
- **Export** - download every credential as CSV

A credential appears on a host's [Host Detail](Host-Detail) Credentials tab when its host field matches that host's IP or any of its hostnames.

> Credentials are stored in plaintext in the database and in Atlas Raw exports. Protect `~/.atlas/` and any exported files accordingly.

## Discovered Users

Track usernames found during testing that may not have passwords yet.

- **Add** - a single username
- **Bulk add** - paste usernames, one per line
- **Upload** - a `.txt` file with one username per line
- **Export** - download the full list as `.txt`
- **Bulk delete** - via checkbox selection

Usernames are de-duplicated per project.

User lists can be built with tools like [SpiSuite](https://github.com/waffl3ss/SpiSuite) (general user enumeration) and [GoKnock](https://github.com/waffl3ss/GoKnock) (validation via Microsoft Teams and OneDrive), then imported here.
