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

**On your VPS** — Wait for SSH to sign you in. Run the rest of the installation in that session. If you see `Connection closed` or your Mac prompt returns, reconnect before continuing.

**First installation only** — Download the Compose files on the server.

```sh
git clone https://github.com/currentphase/currentphase-docker-compose.git "$HOME/currentphase-docker-compose" &&
cd "$HOME/currentphase-docker-compose" &&
pwd
```

Save the path printed by `pwd`. After reconnecting, return to that folder with `cd "$HOME/currentphase-docker-compose"`. If you installed in `/opt/current-phase/deployment`, use `cd /opt/current-phase/deployment` instead. Keep using the same folder so Compose finds your existing data.

## 2. Configure your server

If you already filled in `currentphase.env` on this VPS, skip to step 3. If you uploaded it to the parent directory, run `cp -n ../currentphase.env . && chmod 600 currentphase.env` first.

For a new configuration, run these commands.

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

**Check your folder first**

```sh
pwd
ls compose.yaml currentphase.env
docker compose config --services
```

Expect **mcp**, **worker** and **caddy** in any order. This lists available services. They haven’t started yet. With an existing proxy override, only **mcp** and **worker** may appear.

If you see `no configuration file provided`, return to the folder from step 1 and repeat this check. If the file is missing, make sure you cloned the repository on the VPS.

**Load the image once** — If Docker already printed `Loaded image: ghcr.io/currentphase/currentphase:0.1.0-rc.1` on this VPS, skip the download. Otherwise run this block on the VPS. Stop if the checksum fails.

```sh
base=https://github.com/currentphase/current-test/releases/download/v0.1.0-rc.1
curl -fsSLO "$base/currentphase-amd64.tar.gz" &&
echo "817841602dd6103dd38d196039094c09d41170f30aec2a3d379f4e09c4a904bc  currentphase-amd64.tar.gz" | sha256sum -c - &&
docker load -i currentphase-amd64.tar.gz
```

**Choose one startup option**

**A · New VPS with ports 80 and 443 free** — Start all three services, including Caddy for HTTPS.

```sh
docker compose up -d --wait
```

**B · Existing site with Caddy, Nginx or Traefik** — Keep your current proxy running. Start only the MCP server and publishing worker.

```sh
docker compose up -d --wait mcp worker
```

**Check both services** — Run this after either option.

```sh
docker compose ps
docker compose logs --tail 30 mcp worker
```

Look for **healthy** next to mcp and **Publishing worker started** in the logs.

For option B, [connect your existing proxy](configuration.md#reverse-proxies) before testing the public address. Keep using `mcp worker` on startup until the bundled Caddy is disabled. The server can be healthy inside Docker while the public address is still unavailable.

Open the **/health** address printed in the logs. When you see `{"status":"ok"}`, copy the address ending in **/mcp** for your assistant.

## 4. Connect your AI assistant

Copy the **MCP** address from the logs. It ends in `/mcp`.

- **ChatGPT** — Open Plugins → + → Add custom MCP server. Name it Current Phase. Choose Server URL, paste the address, select OAuth, create the plugin and sign in.
- **Claude** — Open Connectors, add a custom connector with the same address, then sign in.
- **Codex CLI** — On your own computer run `codex mcp add current-phase --url https://YOUR_HOST/mcp`, then `codex mcp login current-phase`. Replace YOUR_HOST with your hostname.

Enable Current Phase in a new chat. Ask **List my connected social accounts**. An empty list is expected the first time. If you see a sign-in error, [check authentication](maintenance.md#troubleshooting).

## 5. Connect your social accounts

**Find your sign-in ID**

Use the same account you used to sign in to Current Phase in step 4. The server uses the `sub` (subject) in your MCP access token to match social accounts to your chat.

- **Keycloak with default user IDs** — In the admin console, select the realm used by Current Phase. Open **Users**, search for your email, open your account and copy **ID**.
- **Other providers or custom IDs** — Ask your sign-in administrator for the exact `sub` issued to your account for this MCP server. It can differ between clients.

**Enter your ID once per SSH session**

In the Compose folder on your VPS, run the two lines below. Paste only the ID when prompted and press Enter. Never paste an access token.

```sh
printf 'Your sign-in ID (sub) > '
IFS= read -r CP_OIDC_SUBJECT
```

**Choose a platform**

Click an icon and run its command in the same terminal. Enter your social account key, app password or webhook URL only at the hidden prompt. You can add more accounts later.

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

Back in chat, ask **List my connected social accounts**. If the account is missing, [check the sign-in ID and connection](./providers.md#verify-your-account). Once it appears, try your first draft.

> Show my connected accounts and draft a launch announcement for one of them. Let me review it before publishing

To schedule a real post, review the text, pick a future time and time zone, then confirm. Check the Publishing Calendar for **Scheduled** and the Delivery Report after the scheduled time. You can close SSH. Keep the VPS running.

[Update or back up your installation](maintenance.md) · [Current Phase Cloud](https://currentphase.app/)
