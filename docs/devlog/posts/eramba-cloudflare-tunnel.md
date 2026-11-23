---
title: "Publishing a Local Eramba Docker Instance with Cloudflare Tunnel"
date: 2026-11-23
tags: [eramba, docker, cloudflare, tunnel, self-hosting, devlog]
summary: "Starting from a working local Eramba stack: publish it through Cloudflare Tunnel, why that beats pointing a domain at a port-forwarded web service, and the gotchas I hit along the way."
---

# Publishing a Local Eramba Docker Instance with Cloudflare Tunnel

I already had Eramba running locally in Docker. The application was healthy, the database was up, and I could reach it at `https://localhost:8443`. The remaining problem was exposure: I wanted a normal public URL — `https://eramba.example.com`
— without turning my home server into a publicly reachable web host.

This devlog starts **after** the Eramba install. If you need the installation itself, use the [official Eramba Docker guide][eramba-guide]. Here I only cover putting an existing stack behind an existing Cloudflare Tunnel, why I chose that over the usual "point a domain at my web service" setup, and what I learned while doing it.

---

## 1. Scope

**In scope**

- Attaching Eramba's public edge container to the shared Docker network used by the tunnel.
- Creating the DNS route and the public hostname for `eramba.example.com`.
- Setting Eramba's public origin so generated URLs and OAuth/MCP metadata match   the real URL.
- Verifying the route and describing the update path.

**Out of scope**

- Installing Eramba, creating its database, or applying a licence.
- Deep OAuth/MCP internals. I only cover the one environment variable that   matters for this setup.
- Full backup/restore and recovery procedures — those live in the operational runbook in the server repo.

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

Everything else — MySQL, Redis, `eramba`, `cron`, and the trigger runner — stays on private Compose networks. Only Caddy is reachable from the tunnel.

> 📷 Screenshot placeholder — architecture overview or `docker network inspect tunnel-net`
> showing `cloudflared` and `public_proxy` attached to the same network.
> Save as `docs/public/images/devlog/eramba-cloudflare-tunnel/tunnel-network.png`.
![Eramba and cloudflared on the shared tunnel network](/images/devlog/eramba-cloudflare-tunnel/tunnel-network.png)

---

## 2. Why a tunnel instead of a regular domain pointing at a web service?

The conventional approach is: point an `A` record at your server's public IP, forward ports 80/443 on the router, run Nginx/Caddy/Traefik as a reverse proxy, and renew certificates. That works, but it makes the origin itself part of the public attack surface.

Cloudflare Tunnel flips the direction. `cloudflared` opens an **outbound** connection to Cloudflare, and Cloudflare routes the hostname back over that connection. No inbound port has to be opened on the server or router.

| Concern | Domain → public IP + reverse proxy | Cloudflare Tunnel |
| --- | --- | --- |
| Inbound firewall | Must open 80/443 and keep them reachable | Block ingress; allow `cloudflared` egress on `7844` |
| Origin IP | Visible in DNS and directly scannable | Hidden; DNS is a CNAME to `<tunnel-id>.cfargotunnel.com` |
| TLS at the edge | You manage public certificates | Cloudflare terminates public TLS for the hostname |
| Origin TLS | You manage the reverse proxy certificate too | Still needed on the internal hop; can use a local cert |
| Dynamic/home IP | Needs DDNS and stable port forwarding | Works behind NAT and changing IPs |
| Extra exposure | Every published port is an entry point | Only hostnames listed in the tunnel config are reachable |

The tradeoffs are real, though. You are adding a dependency on Cloudflare's control plane and edge network; DNS for the hostname effectively needs to live in Cloudflare; and you still need to think about the *internal* TLS hop between `cloudflared` and Caddy. For a home lab with several stacks behind one domain, those tradeoffs were acceptable to me.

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

This is the same pattern used by the other stacks: cloudflared only needs to reach the edge service. It should not be able to dial MySQL or Redis by service name just because they happen to be in the same project.

> 📷 Screenshot placeholder — the `public_proxy` section of `docker-compose.yml`
> with `tunnel-net` highlighted.
> Save as `docs/public/images/devlog/eramba-cloudflare-tunnel/compose-network.png`.
![public_proxy attached to tunnel-net](/images/devlog/eramba-cloudflare-tunnel/compose-network.png)

### 3.2 Create the DNS route

With the account certificate available locally, the CLI can create the CNAME:

```bash
cloudflared tunnel route dns srv eramba.example.com
```

That creates a record equivalent to:

```text
eramba.example.com.   CNAME   <tunnel-id>.cfargotunnel.com
```

An important detail: **the DNS record and the ingress route are independent**. The CNAME alone only tells Cloudflare which tunnel to use; the tunnel still needs a public hostname/ingress rule that says which local service to contact. Skipping the second step gives you a 404 from the tunnel rather than a working app.

> 📷 Screenshot placeholder — Cloudflare DNS record list showing the CNAME.
> Redact the tunnel UUID before publishing.
> Save as `docs/public/images/devlog/eramba-cloudflare-tunnel/dns-cname.png`.
![DNS CNAME pointing at the tunnel](/images/devlog/eramba-cloudflare-tunnel/dns-cname.png)

### 3.3 Add the public hostname

Here is the part that surprised me. My tunnel is **remotely managed** from the Cloudflare Zero Trust dashboard. Even though the repo has a `docker/cloudflared/config.yml`, the connector logs showed:

```text
INF Updated to new configuration config="..." version=6
```

That means the dashboard config is the source of truth; the local YAML is
effectively a reference/fallback. I added the route in
**Zero Trust → Networks → Tunnels → srv → Public Hostname**:

- Subdomain: `eramba`
- Domain: `example.com`
- Path: empty
- Service type: `HTTPS`
- URL: `public_proxy:443`
- Additional application settings → TLS → **Disable TLS certificate
  verification: On**

The last setting is needed because the bundled Eramba/Caddy certificate is a local development certificate. It is valid for names like `localhost` and `eramba`, not `eramba.example.com`. This only disables verification for the internal `cloudflared → Caddy` hop; the public browser-to-Cloudflare leg still uses a normal public certificate.

If your tunnel is locally managed instead, the equivalent ingress rule is:

```yaml
ingress:
  - hostname: eramba.example.com
    service: https://public_proxy:443
    noTLSVerify: true
  - service: http_status:404
```

Always keep the catch-all rule at the end.

> 📷 Screenshot placeholder — Cloudflare **Public Hostname** form with the values
> above, especially `HTTPS public_proxy:443` and TLS verification disabled.
> Save as `docs/public/images/devlog/eramba-cloudflare-tunnel/public-hostname.png`.
![Cloudflare public hostname route](/images/devlog/eramba-cloudflare-tunnel/public-hostname.png)

### 3.4 Tell Eramba its public origin

Eramba derives OAuth issuer/resource URLs and MCP metadata from `PUBLIC_ADDRESS`. Leaving it as `https://localhost:8443` produced incorrect redirects and brittle app behaviour, so I changed `docker/eramba/.env`:

```dotenv
PUBLIC_ADDRESS=https://eramba.example.com
```

Environment variables are read when containers start, so I recreated the stack:

```bash
cd docker/eramba
docker compose up -d
```

---

## 4. Verification

I checked three layers: Docker connectivity, tunnel reload, and the public URL.

```bash
# 1. Both containers should be on tunnel-net
docker network inspect tunnel-net \
  --format '{{range .Containers}}{{.Name}} {{end}}'

# 2. Compose config should validate before restarting anything
docker compose -f docker/eramba/docker-compose.yml config --quiet

# 3. Tunnel should have picked up the dashboard route
docker logs cloudflared | tail -20
```

Then from outside the network:

```bash
curl -fsSI https://eramba.example.com/
curl -fsS  https://eramba.example.com/.well-known/oauth-protected-resource/mcp
```

Finally I opened the hostname in a browser and logged in. The UI and `/mcp` share the same origin because both go through Caddy — pointing the tunnel straight at `https://eramba:8443` would have worked for the UI but made the MCP metadata inconsistent.

> 📷 Screenshot placeholder — Eramba login page loaded through
> `https://eramba.example.com`.
> Save as `docs/public/images/devlog/eramba-cloudflare-tunnel/eramba-login-via-tunnel.png`.
![Eramba login through the tunnel hostname](/images/devlog/eramba-cloudflare-tunnel/eramba-login-via-tunnel.png)

---

## 5. Update path

The update procedure is intentionally boring:

```bash
cd docker/eramba

# 1. Stop the stack and back up db-data / app / data volumes first
docker compose down

# 2. Pull new images and recreate containers
docker compose pull
docker compose up -d

# 3. Watch startup; database migrations run from the entrypoint on boot
docker compose logs -f eramba cron public_proxy mcp_server
```

For routine updates this is enough. For major **image-switch** releases, follow Eramba's own release notes — their guide warns that those upgrades must be applied sequentially rather than jumping straight to the latest image.

Tunnel-side changes are different: dashboard routes are applied automatically, while local `config.yml` changes need the connector recreated:

```bash
docker compose -f docker/cloudflared/docker-compose.yml up -d --force-recreate
```

---

## 6. Lessons learned

- **Check who owns the tunnel config first.** I assumed the YAML in the repo   was authoritative. It was not; the connector was remotely managed and the dashboard won. The `Updated to new configuration` log line was the clue. - **DNS and ingress are two halves of the route.** One creates the CNAME; the other maps the hostname to a service. Missing either produces a confusing
  failure.
- **Put only the edge container on the shared network.** `public_proxy` needs to be discoverable as `public_proxy`; MySQL and Redis do not need to be visible to every tunnel consumer.
- **Edge TLS and origin TLS are different problems.** Cloudflare handles the public certificate. The internal hop still needs a certificate, or an explicit `noTLSVerify` / *Disable TLS certificate verification* setting.
- **Caddy is the right ingress target here.** It already serves both the UI and `/mcp`, so one public origin keeps cookies, OAuth metadata, and MCP discovery consistent.
- **`PUBLIC_ADDRESS` is not cosmetic.** It must match the URL users actually type; otherwise redirects and generated metadata point back to localhost.
- **Compose file naming affects automation.** My helper scripts only glob `docker-compose.yml`, so I renamed the vendored `docker-compose.simple-install.yml` to match rather than silently leaving the stack unmanaged.
- **Service names are the hostnames across Compose projects.** Once both containers share `tunnel-net`, `public_proxy:443` resolves without IP addresses, hard-coded hosts, or extra DNS entries.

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
9. Caddy — `reverse_proxy` directive: <https://caddyserver.com/docs/caddyfile/directives/reverse_proxy>

[eramba-guide]: https://www.eramba.org/learning/courses/12/episodes/274
