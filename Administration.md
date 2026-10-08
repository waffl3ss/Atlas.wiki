# Administration

Admin features are in the user dropdown in the header. They are visible only to the `admin` account.

## User Management

- Create user accounts
- Delete accounts
- Change any user's password

Change the default `admin` / `admin` password immediately after installation.

## Ngrok Tunnels

Atlas can expose itself over the internet through ngrok, without port forwarding.

1. Save your ngrok **auth token**. This is not the API key. The token is stored encrypted with `~/.atlas/session.key`.
2. Start the tunnel. The public URL is displayed.
3. A status indicator in the header shows while the tunnel is active.
4. Stop the tunnel when finished.

The tunnel serves Atlas directly through its own handler. No separate port or forwarding is involved.

## Database Reset

**Reset Database** in the admin dropdown wipes **all** data (every project, user, upload record, and export record) and returns Atlas to a fresh state with the default admin account. It requires a double confirmation.

Back up `~/.atlas/` first if there is any chance you will need the data.
