# Configuration

[Quickstart](README.md) · [Social accounts](providers.md) · [Operations](maintenance.md)

## Architecture

One VPS runs three containers. Caddy accepts HTTPS on 443 and handles HTTP on 80. It forwards requests to `mcp:3080` on the Compose network. Only Caddy publishes ports. The MCP server verifies access tokens, provides tools and saves drafts. One worker reads due posts from SQLite and sends them to the selected providers.

Both application containers run as the image's node user. Keep the two services on the same host and use a local Docker volume with SQLite locking. Avoid network filesystems and multiple workers.

## Environment

Compose reads `currentphase.env` via `env_file`. Run `docker compose up -d --force-recreate` after changing it. Keep the file private.

| Name | Purpose |
| --- | --- |
| CP_DOMAIN | Lowercase DNS name, no protocol, path or port. Sets Caddy's host and derives CP_PUBLIC_URL as `https://HOST/mcp` |
| CP_OIDC_ISSUER | Exact HTTPS issuer. Changing it changes the user identity namespace |
| CP_JWKS_URL | HTTPS endpoint serving the issuer's public signing keys |
| CP_MASTODON_HOSTS | Optional comma-separated trusted instance hosts |
| CP_OIDC_SUBJECT | Only for individual account and media CLI calls. Pass via exec for the intended user |
| CP_CONTAINER | Image default 1. Enables container networking and the startup report |
| CP_DATA_DIR | Image default /data. Must match the persistent mount |
| CP_PORT | Default 3080. Leave unchanged for the bundled proxy and health check |

## Authentication

Set up an OAuth resource in your identity provider for the full URL `https://HOST/mcp`. Register the assistant's callback URI and use a client registration method the provider and assistant both support. Enable authorization code with PKCE and OAuth discovery. Obtain the provider's discovery URL from its admin console. Open the document and copy the exact `issuer` and `jwks_uri` values.

Issue **JWT access tokens** signed with RS256 or ES256. Set `aud` to the resource URL, `iss` to the configured issuer and `sub` to a stable user ID. Include `iat`, `exp` and a space-separated `scope` string. Grant `mcp:read` for viewing, `mcp:write` for drafts and `mcp:publish` for publishing. Grant all three to the publishing owner. An ID token or opaque token won't work.

Check `https://HOST/.well-known/oauth-protected-resource/mcp`. Its resource and authorization server must match the provider configuration. A successful sign-in followed by an account listing tests the token exchange. Never put tokens into URLs or chat.

## Storage and encryption

The current-phase-data volume contains community.sqlite, SQLite journal files, media and credentials.key. The first start generates a random 32-byte key. Losing it prevents decryption. Keep it with the database in an encrypted backup. Anyone who obtains both can read stored credentials. Caddy uses separate volumes for certificates and configuration.

## Reverse proxies

**Caddy** is included. Ensure port 80 and 443 are free. Its Caddyfile forwards all paths including discovery. To use an existing proxy instead, disable the bundled caddy service with a profile or remove it and choose one route below. Keep CP_DOMAIN identical to the externally visible host.

**Existing Caddy in Docker** — Keep the existing proxy on ports 80 and 443. Save this as `compose.override.yaml` in the deployment directory. Replace PROXY_NETWORK with the existing proxy network name from `docker inspect --format '{{json .NetworkSettings.Networks}}' YOUR_CADDY_CONTAINER`. Prefer a dedicated proxy network. The profile keeps the bundled Caddy stopped.

```yaml
services:
  caddy:
    profiles: [bundled]
  mcp:
    networks:
      default: {}
      proxy:
        aliases: [currentphase-ce]
networks:
  proxy:
    external: true
    name: PROXY_NETWORK
```

Check that `docker compose config --services` lists only mcp and worker. Start the stack and add the following site to the existing proxy configuration using the hostname from CP_DOMAIN. Validate the complete configuration before applying it using your normal deployment process.

```caddyfile
ce.yourdomain.com {
    reverse_proxy currentphase-ce:3080
}
```

**Nginx on the host** — Add `ports: ["127.0.0.1:3080:3080"]` under mcp. In the TLS virtual host with your certificate use this location.

```nginx
location / {
    proxy_pass http://127.0.0.1:3080;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto https;
    proxy_buffering off;
}
```

**Traefik** — Attach mcp to the existing proxy network. Route the full hostname to port 3080. Example labels for an existing Docker provider with a websecure entry point and configured certificate resolver named letsencrypt.

```yaml
labels:
  traefik.enable: "true"
  traefik.http.routers.cp.rule: "Host(`mcp.yourdomain.com`)"
  traefik.http.routers.cp.entrypoints: websecure
  traefik.http.routers.cp.tls.certresolver: letsencrypt
  traefik.http.services.cp.loadbalancer.server.port: "3080"
```

## Standalone Docker

For an existing host TLS proxy, run the two application processes directly. Use the same env file as Compose and a new volume. Load the [release image](README.md#3-start-current-phase) before starting. These commands create a separate installation.

```sh
image=ghcr.io/currentphase/currentphase:0.1.0-rc.1
docker volume create cp-data
docker run -d --name cp-mcp --restart unless-stopped --env-file currentphase.env -v cp-data:/data -p 127.0.0.1:3080:3080 "$image"
docker logs cp-mcp
docker run -d --name cp-worker --restart unless-stopped --env-file currentphase.env -v cp-data:/data "$image" node mcp-server/dist/worker.js
```

Use `docker exec -it -e CP_OIDC_SUBJECT='YOUR_USER_ID' cp-mcp node mcp-server/dist/accounts.js connect` to connect Bluesky.

## Development

In the [source repository](https://github.com/currentphase/current-test), use Node.js 24+ and run `npm run setup`, then `npm --prefix mcp-server test`. The source Compose file is for local development. Use the deployment repository for a VPS.
