# Authelia (forward-auth for code-server)

Puts a login with a **15-minute inactivity logout** in front of code-server
via Traefik `forwardAuth`, without stopping the code-server container,
terminals, or processes.

## Required Dokploy environment variables

Set these in the code-server service's Environment tab — Authelia now runs in the same compose file. Never commit values:

- `DOMAIN_NAME` — shared base domain, e.g. `example.com`
  (Authelia at `auth.<domain>`, code-server at `code.<domain>`)
- `AUTHELIA_JWT_SECRET` — `openssl rand -hex 32`
- `AUTHELIA_SESSION_SECRET` — `openssl rand -hex 32`
- `AUTHELIA_STORAGE_ENCRYPTION_KEY` — `openssl rand -hex 32`


## Before deploying

1. DNS: `auth.<domain>` A record pointing at the VPS.
2. Replace the password hash in `authelia/config/users_database.yml`:
   `docker run --rm authelia/authelia:4.39 authelia crypto hash generate argon2`
   Prefer editing it on the server rather than committing the hash.
3. Deploy the code-server stack (it now includes Authelia) and confirm `https://auth.<domain>` loads and you can log in, before attaching the middleware to code-server.

## Then switch code-server over

The compose file intentionally contains no Dokploy/Traefik networking or
label setup — Dokploy handles that internally. In Dokploy/Traefik, point
code-server's route at Authelia's forward-auth endpoint
(`http://authelia:9091/api/authz/forward-auth`, or the service address
Dokploy assigns) so every request is checked against the Authelia session.

Keep code-server's own `PASSWORD` as a second gate until Authelia is
proven; remove it later if you want a single login.

## Test the idle logout

Temporarily set `session.inactivity: 1m` in `authelia/config/configuration.yml`,
redeploy the stack, log in to code-server, wait a minute without requests,
then reload — you should be redirected to the Authelia login while your
terminals/processes keep running. Set it back to `15m` afterwards.

Note: an already-open websocket tab is not force-closed at minute 15;
the logout applies on the next HTTP request, reconnect, or reload.
