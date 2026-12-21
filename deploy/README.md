# Deploying Libredesk on Coolify

`docker-compose.yml` here is a stack for [Coolify](https://coolify.io)'s Docker Compose build pack:

| Service | Image | Role | Limits (default) |
|---|---|---|---|
| `app` | `libredesk/libredesk:v2.10.0` | Libredesk, on port 9000 | 1.5 CPU, 1 GB |
| `db` | `postgres:17-alpine` | database | 1 CPU, 1 GB |
| `redis` | `redis:7-alpine` | sessions and queues, password-protected, persisted | 0.5 CPU, 256 MB |
| `email-bridge` | `ghcr.io/limus-apollo-labs/libredesk-email-bridge:0.1.0` | inbound email from Resend, Postmark or raw MIME, on port 3000 | 0.5 CPU, 256 MB |

- **Proxy:** Coolify's Traefik proxy handles domains and HTTPS, so the stack publishes no ports. [Tailnet-only access](#tailnet-only-access) locks the agent app to Tailscale and leaves only customer-facing paths public.
- **Secrets:** Coolify generates the database and Redis passwords through its magic variables (`SERVICE_PASSWORD_*`).
- **Logging:** every container logs to rotating JSON files, 10 MB × 5, compressed. Coolify's Logs tab shows them. Libredesk runs in `prod` mode at `info` level, and Postgres logs queries slower than one second.
- **Health and startup order:** each service has a health check, which Coolify uses for its status. Services start in order: database and Redis, then Libredesk, then the bridge.
- **Limits:** the defaults fit a 2 vCPU / 4 GB server next to Coolify. Change them with the variables in `.env.example`.

## Deploy

1. **Registry access.** The bridge image is private. On the Coolify server, log in to GHCR once with a GitHub token that has `read:packages`:
   ```sh
   echo "$GITHUB_TOKEN" | docker login ghcr.io -u <github-user> --password-stdin
   ```
2. **Create the resource.** Choose a new resource, then this Git repository (`Limus-Apollo-Labs/libredesk`, branch `main`), with build pack **Docker Compose** and compose file `/deploy/docker-compose.yml`.
3. **Domains.** In the resource's settings, give each service a domain, ending with the port the container listens on:
   - `app` → `https://desk.example.com:9000`
   - `email-bridge` → `https://bridge.example.com:3000`

   The port tells Coolify where to send traffic inside the container. Visitors still use `https://desk.example.com` on port 443, and nothing is published on 9000 or 3000.

   Point both DNS records at the server first, so Let's Encrypt can issue certificates.
4. **Variables.** In **Environment Variables**, set `LIBREDESK_ENCRYPTION_KEY` (exactly 32 characters: `openssl rand -hex 16`) and keep a copy of it. Set `LIBREDESK_SYSTEM_USER_PASSWORD` too: 10 or more characters with an uppercase letter, a lowercase letter, a number and a special character. A weaker password stops the install. Leave the bridge variables for later. `.env.example` lists every variable.
5. **Deploy.** The first start installs Libredesk's database. When all services are healthy, open `https://desk.example.com` and sign in with the email `System` (that word, not an address) and that password. If you left the password empty, Libredesk set a random one that it never shows: run `./libredesk --set-system-user-password` in the `app` container's terminal first.

## Connect the email bridge

The bridge stays up without its Libredesk credentials, but it can't import mail until they are set.

1. In Libredesk:
   - Set **Root URL** in the general settings to `https://desk.example.com`.
   - Create an **Email** inbox for each address, with outgoing SMTP through your provider and **plus addressing** on.
   - Create an agent for the bridge with the permissions in the [bridge README](https://github.com/Limus-Apollo-Labs/libredesk-email-bridge#2-libredesk-an-api-user-for-the-bridge), and generate its API key.
2. In Coolify, set:
   - `BRIDGE_LIBREDESK_API_KEY` and `BRIDGE_LIBREDESK_API_SECRET`
   - `BRIDGE_INBOX_MAP` (address → inbox ID)
   - one provider's credentials, e.g. `RESEND_API_KEY` and `RESEND_WEBHOOK_SECRET`

   Then redeploy.
3. Point your provider at `https://bridge.example.com/webhooks/<provider>`. The [bridge README](https://github.com/Limus-Apollo-Labs/libredesk-email-bridge#4-point-your-provider-at-the-bridge) has each provider's steps.
4. Send a test email and watch it arrive in the bridge's logs in Coolify.

Each webhook route checks its provider's signature, token or password, and `/admin` is off unless `BRIDGE_ADMIN_TOKEN` is set. With the tailnet lock below, `/admin` is also reachable only over Tailscale.

## Tailnet-only access

On a server whose Coolify proxy already locks internal tools to the Tailscale tailnet with a `tailnet-only` middleware, lock Libredesk the same way: the agent app and its login become tailnet-only, and the internet keeps only what customers and email providers need.

| Host | Public | Tailnet only |
|---|---|---|
| Libredesk | CSAT survey pages, signed attachment and image URLs, `/static/public/`; optionally the chat widget and help center | the agent app, its API and login |
| Bridge | `/webhooks/*`, `/healthz` | `/admin`, `/readyz` |

The bridge talks to Libredesk over the stack's own network (`http://app:9000`), so the lock doesn't affect it.

1. Deploy the stack and assign both domains first, so Coolify generates its Traefik services.
2. Find each service's Traefik service name from its container labels, in the server's terminal:
   ```sh
   for c in $(docker ps --format '{{.Names}}' | grep -E '^(app|email-bridge)-'); do
     echo "$c"; docker inspect "$c" --format '{{json .Config.Labels}}' | tr ',' '\n' | grep -o 'traefik.http.services.[^.]*' | sort -u
   done
   ```
3. Copy [`traefik/libredesk-tailnet-only.yaml`](traefik/libredesk-tailnet-only.yaml) to `/data/coolify/proxy/dynamic/` on the server. In it, replace `LIBREDESK_SERVICE` and `BRIDGE_SERVICE` with those names (keep the `@docker` suffix) and the two example hostnames with yours. Uncomment the widget router if the chat widget is on a public website, and the help center router if the help center is public. Traefik reloads the file on save; check for errors with `docker logs --since 1m coolify-proxy 2>&1 | grep -iE "error|not exist"`.
4. Verify from outside and over the tailnet (`SERVER_IP` and `TAILNET_IP` are the server's public and Tailscale addresses):
   ```sh
   curl -s -o /dev/null -w "%{http_code}\n" --resolve desk.example.com:443:SERVER_IP  https://desk.example.com/            # 403
   curl -s -o /dev/null -w "%{http_code}\n" --resolve desk.example.com:443:TAILNET_IP https://desk.example.com/            # 200
   curl -s -o /dev/null -w "%{http_code}\n" --resolve bridge.example.com:443:SERVER_IP https://bridge.example.com/healthz  # 200
   ```
5. Add the Libredesk hostname to the team's tailnet DNS: a line in CoreDNS's `internal.hosts` on the server, or in each device's hosts file where split DNS isn't set up yet. The bridge hostname needs no entry: nobody browses it.

If Coolify recreates a resource, its service name changes and Traefik logs "service does not exist" for these routers: update the names in the file. Delete the file to undo the lock.

Behind the lock, Libredesk sees agents' requests as coming from the Docker gateway rather than their own addresses, so its audit logs and login rate limits show one IP for everyone on the tailnet.

## Operations

- **Upgrades:** change `LIBREDESK_VERSION` or `BRIDGE_VERSION` and redeploy. Libredesk applies database upgrades on start.
- **Backups:** enable Coolify's scheduled backups for the `db` service, or dump the database by hand from the `db` container's terminal:
  ```sh
  pg_dump -U "$POSTGRES_USER" -Fc libredesk > /tmp/libredesk.dump
  ```
  Back up the `uploads` volume (attachments and avatars) too. The `bridge-data` volume holds the bridge's queue and Message-ID index.
- **System password:** to change it later, run `./libredesk --set-system-user-password` in the `app` container's terminal.

## Notes

- **Client IPs:** Libredesk takes client IPs from `X-Real-IP`, which Traefik sets and overwrites. They feed rate limits and audit logs.
- **Redis memory:** Redis never evicts (`noeviction`), because evicting would log agents out or drop queued work. Raise `REDIS_MAXMEMORY` and `REDIS_LIMIT_MEMORY` together if it fills up.
- **Attachment sizes:** keep the bridge's `BRIDGE_MAX_ATTACHMENT_MB` at or below Libredesk's upload limit in its settings.
- **Without Coolify:** the stack still runs. Copy `.env.example` to `.env`, set the `SERVICE_*` values yourself, and put your own reverse proxy in front of `app:9000` and `email-bridge:3000`. The proxy must overwrite `X-Real-IP` with the client address.
