---
name: cloudflare-tunnel
description: >-
  Create and route a Cloudflare Tunnel in the Cloudflare dashboard and run its
  connector with cloudflared. Use when publishing a local service on a public
  hostname through Cloudflare Tunnel, when looking for the Tunnels page, the
  route form or the tunnel token in the dashboard, when a tunnel hostname
  shows error 1033 or HTTP 530, when a WebSocket through a tunnel closes after
  about two minutes, or when driving the dashboard's Tunnels pages in a
  browser.
---

# Cloudflare Tunnel: dashboard and connector

Verified on 2026-11-29 with a free-plan account and cloudflared 2026.10.3 on
Linux, by driving the dashboard in a browser over the Chrome DevTools Protocol
(CDP). The checks created a test tunnel, connected it, opened its route form
and deleted it; the WebSocket timings under [Symptoms](#symptoms) are from the
same day. Lines marked *Unconfirmed* or *Not inspected* go beyond those
checks: treat them as untested. The dashboard changes often: re-check the
names.

## Dashboard paths

- Tunnel list: `https://dash.cloudflare.com/<account id>/tunnels`. In the
  sidebar it is *Networking* → *Tunnels*. *Networking* is a top-level item
  under the *Protect & connect* heading, right after *Zero Trust*. Look here
  rather than inside *Zero Trust*, where older guides put tunnels.
- Create: **Create Tunnel** → enter *Tunnel name* → **Create Tunnel**. There is
  no connector-type choice.
- The next page (`/tunnels/create`) has *Setup Environment* (Windows, macOS,
  Debian, Red Hat, Docker) and *Install and Run*. The commands were read for
  the Debian, macOS and Docker choices only; they include
  `sudo cloudflared service install <token>` and, under *Or, run tunnel
  (manual)*, `cloudflared tunnel run --token <token>`. *Not inspected* in
  detail: the Windows and Red Hat choices.
- The token is masked in the page text (`eyJhIjoi****…`). Each command's
  *Copy to clipboard* button copies the command with the real token.
- **Continue** stays disabled until a connector connects (*Connection Status:
  Waiting for your Tunnel to connect...*), so start the connector first (see
  [Running the connector](#running-the-connector)). **Continue** then returns
  to the tunnel list; the wizard has no route step.
- Routes: click the tunnel's name → **Add route** → *Published application*.
  Fields: *Subdomain* (optional), *Domain*, *Path* (optional regex, e.g.
  `^/api`), *Service URL* (e.g. `http://localhost:8080`).
- *Unconfirmed*, because the record of the checks shows the route form being
  opened, not a route being saved:
  - DNS is configured automatically when a route is saved.
  - Multi-level subdomains need Advanced Certificate Manager, so use
    `app-api.example.org`, not `api.app.example.org`.
  - Several routes for one hostname are matched in order: put the route with
    a path before the catch-all one.
  - Deleting a tunnel leaves its DNS records in place.
- Row menu (*More options*): *Configure*, *Delete*.

## Reading the token over CDP

This worked (alternatives are untested): replace
`navigator.clipboard.writeText` with a function that records its argument,
click the *Copy to clipboard* button next to the manual command, and restore
the original function. The captured text is the whole command: write only its
last word, the token, to a file, without printing it.

## Running the connector

- `cloudflared tunnel --no-autoupdate run --token-file <file>` reads a file
  that holds only the token. `TUNNEL_TOKEN` and `TUNNEL_TOKEN_FILE` in the
  environment work too. Avoid `--token` on the command line: it is visible in
  the process list.
- Connecting took 10 to 30 seconds. On a network without working IPv6 the
  first attempts fail with `Failed to dial a quic connection ... ip=2606:...`
  and cloudflared then connects over IPv4. Success is
  `Registered tunnel connection`.
- The log line `Updated to new configuration` prints the ingress rules the
  connector received.

## Symptoms

- **Error 1033 (HTTP 530) on the hostname:** no connector is connected. Check
  that a `cloudflared` process is running. If the binary is not installed,
  the only sign is `command not found` in the terminal that tried to start it.
- **WebSocket closed after about two minutes:** in one measurement, a
  WebSocket through the tunnel that sent nothing was closed after 125 seconds
  (close code 1006 at the client). With a server ping every 30 seconds a
  connection stayed open for 200 seconds. Send a ping or data every 30
  seconds, the interval that was measured to work.
- **Status in the list:** *Inactive* = never connected, *Down* = connector
  gone, *Degraded* was shown in the first seconds after connecting, *Healthy*
  is the steady state of a connected tunnel.
