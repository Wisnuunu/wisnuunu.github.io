---
title: "Publishing a Local Eramba Docker Instance with Cloudflare Tunnel"
date: 2026-11-23
tags: [eramba, docker, cloudflare, tunnel, self-hosting, devlog]
summary: "Putting an existing Eramba Docker stack behind a remotely-managed Cloudflare Tunnel: shared Docker network, DNS route, origin TLS, and the one env var that matters."
---

# Publishing a Local Eramba Docker Instance with Cloudflare Tunnel

I already had Eramba running locally in Docker. The application was healthy, the database was up, and I could reach it at `https://localhost:8443`. The remaining problem was exposure: I wanted a normal public URL, `https://eramba.example.com`, without opening inbound ports or advertising my home IP. The same origin also has to serve Eramba's MCP endpoint, so pointing the tunnel straight at the app was not going to be enough.

This devlog starts **after** the Eramba install. If you need the installation itself, use the [official Eramba Docker guide](https://www.eramba.org/learning/courses/12/episodes/274). Here I only cover putting an existing stack behind an existing Cloudflare Tunnel, why I chose that over port forwarding, and what I learned while doing it.

---

## 1. Scope

**In scope**

- Attaching Eramba's edge container to the shared Docker network used by the tunnel.
- Creating the route and public hostname for `eramba.example.com`.
- Setting Eramba's public origin so generated URLs and OAuth/MCP metadata match the real URL.
- Verifying the route and describing the update path.

**Out of scope**

- Installing Eramba, creating its database, or applying a licence.
- Deep OAuth/MCP internals. I only cover the one environment variable that matters here.
- Backup, restore, and recovery procedures; those live in the operational runbook in the server repo.
- Cloudflare Access/WAF policy design. The tunnel publishes the app; it does not authenticate anyone.

The end state is:

```text
Browser
   │  https://eramba.example.com
   ▼
Cloudflare edge (public hostname, edge TLS, optional Access/WAF)
   │  outbound-only tunnel connection
   ▼
cloudflared container  ── tunnel-net ──▶ public_proxy (Caddy)
                                          ├── Eramba UI
                                          └── MCP endpoints
```

Everything else — MySQL, Redis, `eramba`, `cron`, `triggers_caddy`, and `mcp_server` — stays on private Compose networks. Only `public_proxy` (Caddy) is reachable from the tunnel.

![Eramba and cloudflared on the shared tunnel network](/images/devlog/eramba-cloudflare-tunnel/tunnel-network.png)

---

## 2. Why a tunnel instead of port forwarding?

The conventional approach is: point an `A` record at your server's public IP, forward ports 80/443 on the router, run Nginx/Caddy/Traefik as a reverse proxy, and renew certificates. That works, but it makes the origin part of the public attack surface, and it assumes an address that a home connection does not have.

Cloudflare Tunnel flips the direction. `cloudflared` opens an **outbound** connection to Cloudflare, and Cloudflare routes the hostname back over that connection. No inbound port is opened on the server or router; the only network requirement is outbound UDP `7844`.

That gives me a stable public hostname without port forwarding or DDNS, and my home IP is never advertised. It is not a free lunch, though:

- **Cloudflare sees the traffic.** Public TLS terminates at Cloudflare's edge, so Cloudflare can read request contents in plaintext. TLS on the `cloudflared → Caddy` hop protects the LAN, not the traffic from Cloudflare.
- **You depend on their control plane.** If the tunnel or the Cloudflare account is unavailable, so is the app.
- **Dashboard routes are HTTP-centric.** The connector handles TCP and SSH fine, but a published web app stays on HTTP hostnames.
- **DNS has to live on Cloudflare**, and throughput is bounded by the tunnel and your plan.

---

## 3. Setting up the tunnel

### 3.1 Make sure the shared network exists

All of my self-hosted stacks share one external bridge network called
`tunnel-net`:

```bash
docker network inspect tunnel-net >/dev/null 2>&1 \
  || docker network create tunnel-net
```

Then I attached **only Eramba's Caddy service** to it. The rest of the stack
stays on `app_internal`, `triggers_net`, or `host_access`:

```yaml
services:
  public_proxy:
    image: caddy:2.8-alpine
    ports:
      - "8443:443"   # local access at https://localhost:8443; not needed for the tunnel
    # ...
    networks:
      - app_internal
      - host_access
      - tunnel-net

networks:
  app_internal:
    internal: true
  triggers_net:
  host_access:
  tunnel-net:
    external: true
```

This is the same pattern used by the other stacks: cloudflared only needs to reach the edge service. It should not be able to dial MySQL, Redis, or `mcp_server` by service name just because they happen to be in the same project.

![public_proxy attached to tunnel-net](/images/devlog/eramba-cloudflare-tunnel/compose-network.png)

### 3.2 Add the route (DNS and public hostname in one step)

I skipped `cloudflared tunnel route dns` because it wants a local login that pulls an account certificate (`cert.pem`). Because my tunnel is **remotely managed** from the Cloudflare Zero Trust dashboard, adding a public hostname there does both halves of the job: it provisions the proxied DNS record *and* maps the hostname to a service.

In **Zero Trust → Networks → Tunnels**, select the tunnel, open the **Routes** tab (some dashboards still label it **Public Hostname**), and choose **Add route**:

- Subdomain: `eramba`
- Domain: `example.com`
- Path: empty
- Service type: `HTTPS`
- URL: `public_proxy:443`
- Additional application settings → TLS → **Disable TLS certificate verification: On**

Under the hood, that creates a DNS record equivalent to:

```text
eramba.example.com.   CNAME   <tunnel-id>.cfargotunnel.com
```

The TLS setting is needed because the bundled Eramba/Caddy certificate is a local development certificate. It is valid for names like `localhost` and `eramba`, not `eramba.example.com`. This only disables verification for the internal `cloudflared → Caddy` hop; the public browser-to-Cloudflare leg still uses a normal public certificate.

If your tunnel is locally managed instead, the equivalent ingress rule is:

```yaml
ingress:
  - hostname: eramba.example.com
    service: https://public_proxy:443
    noTLSVerify: true
  - service: http_status:404
```

The dashboard is authoritative for this tunnel. Even though the repo has a `docker/cloudflared/config.yml`, the connector logs showed which configuration actually won:

```text
INF Updated to new configuration config="..." version=6
```

With remote management the local YAML is not read at all — it is documentation, not a fallback.

![Cloudflare public hostname route](/images/devlog/eramba-cloudflare-tunnel/public-hostname.png)

### 3.3 Tell Eramba its public origin

Eramba derives OAuth issuer/resource URLs and MCP metadata from `PUBLIC_ADDRESS`. Left at `https://localhost:8443`, OAuth redirects and the MCP metadata kept pointing at an address users could not reach, so I changed `docker/eramba/.env`:

```dotenv
PUBLIC_ADDRESS=https://eramba.example.com
```

Environment variables are read when containers start, so I recreated the stack:

```bash
cd docker/eramba
docker compose up -d
```

Compose recreates containers whose environment changed; add `--force-recreate` if you want to be certain.

---

## 4. Verification

I checked four things: container connectivity, config validity, connector reload, and the public URL.

```bash
# 1. cloudflared and public_proxy should both appear
docker network inspect tunnel-net --format '{{range .Containers}}{{.Name}} {{end}}'

# 2. Compose config should still validate before restarting anything
docker compose -f docker/eramba/docker-compose.yml config --quiet

# 3. The connector should have picked up the dashboard route
docker logs cloudflared | tail -20
```

Then from outside the network:

```bash
# Expect a 200 or 302 from the public hostname
curl -fsS -o /dev/null -w '%{http_code}\n' https://eramba.example.com/

# Expect JSON whose "resource" is your public origin
curl -fsS https://eramba.example.com/.well-known/oauth-protected-resource/mcp
```

Finally I opened the hostname in a browser and logged in. The UI and `/mcp` share the same origin because both go through Caddy. Pointing the tunnel straight at `https://eramba:8443` bypasses Caddy: the UI would load, but `/mcp` would not be on that origin and MCP discovery would break.

The tunnel only publishes the app. Authentication is still Eramba's own login; if you want SSO in front of it, add a Cloudflare Access application at this point (out of scope here).

![Eramba login through the tunnel hostname](/images/devlog/eramba-cloudflare-tunnel/eramba-login-via-tunnel.png)

---

## 5. Update path

The update procedure is intentionally boring:

```bash
cd docker/eramba

# 1. Back up the db-data, app, and data volumes first (commands in the server runbook)
docker compose down

# 2. Pull new images and recreate containers
docker compose pull
docker compose up -d

# 3. Watch startup; database migrations run from the entrypoint on boot
docker compose logs -f eramba cron public_proxy mcp_server
```

For routine updates this is enough. For major **image-switch** releases, follow Eramba's release notes: apply each intermediate release in order instead of jumping straight to `latest`.

Tunnel-side changes are different: dashboard routes are applied automatically, while local `config.yml` changes need the connector recreated:

```bash
docker compose -f docker/cloudflared/docker-compose.yml up -d --force-recreate
```

---

## 6. Lessons learned

- **Check who owns the tunnel config first.** I assumed the YAML in the repo was authoritative. It was not; the connector was remotely managed and the dashboard won. The `Updated to new configuration` log line was the clue.
- **DNS and ingress are two halves of one route.** One creates the CNAME; the other maps the hostname to a service. A public hostname in the dashboard does both; missing either half produces a confusing failure.
- **Edge TLS and origin TLS are different problems.** Cloudflare handles the public certificate. The internal hop still needs a certificate, or an explicit `noTLSVerify` / *Disable TLS certificate verification* setting.
- **`PUBLIC_ADDRESS` is not cosmetic.** It must match the URL users actually type; otherwise redirects and generated metadata point back to localhost.
- **Put only the edge container on the shared network.** `public_proxy` needs to be discoverable as `public_proxy`; MySQL and Redis do not need to be visible to every tunnel consumer.

---

## 7. References

1. Cloudflare — *Cloudflare Tunnel* (outbound-only connection model): <https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/>
2. Cloudflare — *DNS records* (CNAME to `<UUID>.cfargotunnel.com`): <https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/routing-to-tunnel/dns/>
3. Cloudflare — *Tunnel with firewall* (block ingress, allow egress on `7844`): <https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/configure-tunnels/tunnel-with-firewall/>
4. Cloudflare — *Origin parameters* (`noTLSVerify` / UI name *Disable TLS certificate verification*): <https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/configure-tunnels/origin-parameters/>
5. Cloudflare — *Local management configuration file* (ingress rules and catch-all): <https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/do-more-with-tunnels/local-management/configuration-file/>
6. Docker — *Networking in Compose* (external networks and service discovery): <https://docs.docker.com/compose/how-tos/networking/>
7. Eramba — *Docker Installation* guide: <https://www.eramba.org/learning/courses/12/episodes/274>
8. Eramba — Docker repository: <https://github.com/eramba/docker>
