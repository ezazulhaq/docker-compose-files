# Authelia (forward-auth for code-server)

Puts a login with a **15-minute inactivity logout** in front of code-server
via Traefik `forwardAuth`, without stopping the code-server container,
terminals, or processes.

## Required Dokploy environment variables

Set these in the Authelia service's Environment tab (never commit values):

- `DOMAIN_NAME` — shared base domain, e.g. `example.com`
  (Authelia at `auth.<domain>`, code-server at `code.<domain>`)
- `AUTHELIA_JWT_SECRET` — `openssl rand -hex 32`
- `AUTHELIA_SESSION_SECRET` — `openssl rand -hex 32`
- `AUTHELIA_STORAGE_ENCRYPTION_KEY` — `openssl rand -hex 32`

Also set `DOMAIN_NAME` in the code-server service's environment so its
Traefik labels resolve.

## Before deploying

1. DNS: `auth.<domain>` A record pointing at the VPS.
2. Replace the password hash in `config/users_database.yml`:
   `docker run --rm authelia/authelia:4.39 authelia crypto hash generate argon2`
   Prefer editing it on the server rather than committing the hash.
3. Deploy this Authelia stack first and confirm `https://auth.<domain>`
   loads and you can log in.

## Then switch code-server over

`codeserver/docker-compose.yaml` already carries manual Traefik labels with
the `authelia@docker` middleware. When you deploy that change:

- **Remove code-server's entry from Dokploy's Domains tab.** Otherwise
  Dokploy generates a second, unprotected router for the same host.
- Keep code-server's own `PASSWORD` as a second gate until Authelia is
  proven; remove it later if you want a single login.

## Test the idle logout

Temporarily set `session.inactivity: 1m` in `config/configuration.yml`,
redeploy Authelia, log in to code-server, wait a minute without requests,
then reload — you should be redirected to the Authelia login while your
terminals/processes keep running. Set it back to `15m` afterwards.

Note: an already-open websocket tab is not force-closed at minute 15;
the logout applies on the next HTTP request, reconnect, or reload.
