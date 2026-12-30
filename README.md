# Current Phase | Community Edition

Run your own MCP server on a VPS. Your assistant connects over HTTPS. The VPS sends scheduled posts even when your laptop is closed.

> **Release candidate 0.1.0-rc.1 · Linux amd64** · [Download the Docker image](https://github.com/currentphase/current-test/releases/tag/v0.1.0-rc.1)

[Requirements](#before-you-start) · [Configuration](configuration.md) · [Social accounts](providers.md) · [Maintenance](maintenance.md) · [Troubleshooting](maintenance.md#troubleshooting)

## Before you start

- A Linux VPS with SSH access, curl, Git and [Docker Engine with the Compose plugin](https://docs.docker.com/engine/install/ubuntu/). Run `docker compose version` on the VPS to check.
- A hostname such as `mcp.yourdomain.com`. Point its DNS A record at the VPS IP. Only add an AAAA record if IPv6 reaches this server. Allow TCP ports 80 and 443.
- An [OAuth provider](configuration.md#authentication) that supports your assistant. Have its issuer URL and signing key URL ready. Current Phase checks sign-ins. It does not host the sign-in page.

You can start with zero social accounts. No Node.js installation or Cloud account required. Hardware minimums are pending load tests.

## 1. Install Current Phase

Open Terminal. Replace USER and SERVER_IP with the SSH details from your VPS provider.

```sh
ssh USER@SERVER_IP
```

Run the remaining commands on the VPS.

```sh
git clone https://github.com/currentphase/currentphase-docker-compose.git
cd currentphase-docker-compose
```

## 2. Configure your server

```sh
cp -n currentphase.env.example currentphase.env
chmod 600 currentphase.env
nano currentphase.env
```

Fill in these three settings.

| Setting | Where to find it |
| --- | --- |
| CP_DOMAIN | Your MCP hostname without https:// or a path |
| CP_OIDC_ISSUER | Copy `issuer` from your OAuth discovery document, including any trailing slash |
| CP_JWKS_URL | Copy `jwks_uri` from the same document |

Save with **Ctrl+O**, **Enter**, then **Ctrl+X**. Use your own values. Leave social credentials out of this file.

## 3. Start Current Phase

> **Already hosting a site on this VPS?** The bundled Caddy needs ports 80 and 443. If another proxy uses them, follow the [existing proxy guide](configuration.md#reverse-proxies) before starting.

Download the prebuilt image on your VPS. This works without a GitHub login. Stop if the checksum fails.

```sh
base=https://github.com/currentphase/current-test/releases/download/v0.1.0-rc.1
curl -fsSLO "$base/currentphase-amd64.tar.gz" &&
echo "817841602dd6103dd38d196039094c09d41170f30aec2a3d379f4e09c4a904bc  currentphase-amd64.tar.gz" | sha256sum -c - &&
docker load -i currentphase-amd64.tar.gz
```

Once Docker prints **Loaded image**, start the services.

```sh
docker compose up -d
docker compose ps
docker compose logs mcp worker
```

The first start downloads Caddy if needed. Look for **healthy** next to mcp and **Publishing worker started** in the logs. Open the **/health** link printed by mcp. Once Caddy has a certificate you should see `{"status":"ok"}`. This checks the server. Sign-in is tested in the next step.

## 4. Connect your AI assistant

Copy the **MCP** address from the logs. It ends in `/mcp`.

- **ChatGPT** — Open Plugins → + → Add custom MCP server. Name it Current Phase. Choose Server URL, paste the address, select OAuth, create the plugin and sign in.
- **Claude** — Open Connectors, add a custom connector with the same address, then sign in.
- **Codex CLI** — On your own computer run `codex mcp add current-phase --url https://YOUR_HOST/mcp`, then `codex mcp login current-phase`. Replace YOUR_HOST with your hostname.

Enable Current Phase in a new chat. Ask **List my connected social accounts**. An empty list is expected the first time. If you see a sign-in error, [check authentication](maintenance.md#troubleshooting).

## 5. Connect your social accounts

Select a platform to open its setup guide. Connect only the accounts you want to use. You can also skip this step and come back later.

<p>
  <a href="./providers.md#bluesky"><img src="./icons/bluesky.png" width="36" height="36" alt="Bluesky" title="Bluesky"></a>
  <a href="./providers.md#mastodon"><img src="./icons/mastodon.png" width="36" height="36" alt="Mastodon" title="Mastodon"></a>
  <a href="./providers.md#tumblr"><img src="./icons/tumblr.png" width="36" height="36" alt="Tumblr" title="Tumblr"></a>
  <a href="./providers.md#x"><img src="./icons/x.png" width="36" height="36" alt="X" title="X"></a>
  <a href="./providers.md#discord"><img src="./icons/discord.png" width="36" height="36" alt="Discord" title="Discord"></a>
  <a href="./providers.md#slack"><img src="./icons/slack.png" width="36" height="36" alt="Slack" title="Slack"></a>
  <a href="./providers.md#telegram"><img src="./icons/telegram.png" width="36" height="36" alt="Telegram" title="Telegram"></a>
  <a href="./providers.md#devto"><img src="./icons/devdotto.png" width="36" height="36" alt="Dev.to" title="Dev.to"></a>
  <a href="./providers.md#ghost"><img src="./icons/ghost.png" width="36" height="36" alt="Ghost" title="Ghost"></a>
  <a href="./providers.md#hashnode"><img src="./icons/hashnode.png" width="36" height="36" alt="Hashnode" title="Hashnode"></a>
  <a href="./providers.md#medium"><img src="./icons/medium.png" width="36" height="36" alt="Medium" title="Medium"></a>
  <a href="./providers.md#wordpresscom"><img src="./icons/wordpress.png" width="36" height="36" alt="WordPress.com" title="WordPress.com"></a>
</p>

Once connected, try this in your chat.

> Show my connected accounts and draft a launch announcement for one of them. Let me review it before publishing

To schedule a real post, review the text, pick a future time and time zone, then confirm. Check the Publishing Calendar for **Scheduled** and the Delivery Report after the scheduled time. You can close SSH. Keep the VPS running.

[Update or back up your installation](maintenance.md) · [Current Phase Cloud](https://currentphase.app/)
