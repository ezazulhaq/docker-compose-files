# Authelia + code-server — Dokploy deploy checklist

One stack now: `codeserver/docker-compose.yaml` in `docker-compose-files`
has both `code-server` and `authelia`. No Dokploy/Traefik setup in the
compose file. Work top to bottom; the order avoids locking yourself out.

## Before deploying

- [ ] DNS: `auth.<your-domain>` A record pointing at the VPS.
- [ ] Password hash: `codeserver/authelia/config/users_database.yml` still
      has the placeholder hash — Authelia refuses to start with it.
      Generate one and edit it on the server / in Dokploy, don't commit it:

      docker run --rm authelia/authelia:4.39 authelia crypto hash generate argon2

- [ ] Dokploy environment for the codeserver service, exactly these names
      (from `codeserver/.env`): `DOMAIN_NAME`, `AUTHELIA_JWT_SECRET`,
      `AUTHELIA_SESSION_SECRET`, `AUTHELIA_STORAGE_ENCRYPTION_KEY`.
      Generate secrets with `openssl rand -hex 32`; set real values only
      in Dokploy, never in git.

## Deploy and confirm login first

- [ ] Deploy the codeserver stack in Dokploy.
- [ ] Add domain `auth.<your-domain>` → service `authelia`, port `9091`,
      HTTPS on.
- [ ] Open `https://auth.<your-domain>` and confirm you can log in.
      Don't attach the middleware until this works.

## Wire forward-auth to code-server

- [ ] Dokploy **Settings → Traefik**: merge into the dynamic config
      (`middlewares.yml`; add under existing `http.middlewares`, don't
      overwrite other entries):

      http:
        middlewares:
          authelia:
            forwardAuth:
              address: 'http://authelia:9091/api/authz/forward-auth'
              trustForwardHeader: true
              maxResponseBodySize: 8192
              authResponseHeaders:
                - 'Remote-User'
                - 'Remote-Groups'
                - 'Remote-Email'
                - 'Remote-Name'

      If Traefik logs a DNS/connection error for `authelia`, replace the
      host with the actual container name from `docker ps` on the VPS.

- [ ] In the codeserver service **Domains**, edit the `code.<domain>` row
      and add under **Middlewares**: `authelia@file`
      (the `@file` suffix = defined in the dynamic config file).
- [ ] Redeploy the codeserver stack — compose domains are Traefik labels
      injected at deploy time, so the middleware needs the redeploy.

## Test

- [ ] Private window: `code.<domain>` redirects to `auth.<domain>`;
      after login you land back on code-server (its own `PASSWORD`
      prompt is a second gate until you remove it).
- [ ] Idle test: temporarily set `session.inactivity: 1m` in
      `codeserver/authelia/config/configuration.yml`, redeploy, log in,
      wait a minute, reload — you should be sent back to the Authelia
      login while terminals/processes keep running. Set it back to
      `15m` after. (An already-open tab isn't force-closed; logout
      applies on the next request, reconnect, or reload.)

Verified 2026-12-23 against the live repo (commit `9e394c9`):
`configuration.yml` templates `code.{{ DOMAIN_NAME }}` /
`auth.{{ DOMAIN_NAME }}` with `session.inactivity: 15m`.
If the first start fails, the Authelia container log will pinpoint it.
