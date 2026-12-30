# Connect social accounts

## Before you connect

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

The commands below use the ID you entered. Repeat this step after reconnecting over SSH or switching users. Enter social credentials only at the hidden prompt.

## Bluesky

**What you need** — [App password](https://bsky.app/settings/app-passwords) for a Bluesky-hosted account

Replace `yourhandle.bsky.social` with your own destination.

```sh
docker compose exec -e CP_OIDC_SUBJECT="${CP_OIDC_SUBJECT:-}" mcp node mcp-server/dist/accounts.js connect bluesky yourhandle.bsky.social
```

[Set your sign-in ID](#before-you-connect) · [Check the connection](#verify-your-account)

## X

**What you need** — User token with users.read, tweet.read and tweet.write from your developer application

```sh
docker compose exec -e CP_OIDC_SUBJECT="${CP_OIDC_SUBJECT:-}" mcp node mcp-server/dist/accounts.js connect x
```

[Set your sign-in ID](#before-you-connect) · [Check the connection](#verify-your-account)

## Telegram

**What you need** — Bot token. Give the bot permission to post in the channel. A numeric channel ID also works

Replace `@your_channel` with your own destination.

```sh
docker compose exec -e CP_OIDC_SUBJECT="${CP_OIDC_SUBJECT:-}" mcp node mcp-server/dist/accounts.js connect telegram @your_channel
```

[Set your sign-in ID](#before-you-connect) · [Check the connection](#verify-your-account)

## Discord

**What you need** — Incoming webhook URL for the channel

```sh
docker compose exec -e CP_OIDC_SUBJECT="${CP_OIDC_SUBJECT:-}" mcp node mcp-server/dist/accounts.js connect discord
```

[Set your sign-in ID](#before-you-connect) · [Check the connection](#verify-your-account)

## Slack

**What you need** — Channel webhook URL. The label identifies the connection, the webhook selects the channel

Replace `general` with your own destination.

```sh
docker compose exec -e CP_OIDC_SUBJECT="${CP_OIDC_SUBJECT:-}" mcp node mcp-server/dist/accounts.js connect slack general
```

[Set your sign-in ID](#before-you-connect) · [Check the connection](#verify-your-account)

## WordPress.com

**What you need** — WordPress.com OAuth token with publishing rights. Use the numeric site ID

Replace `SITE_ID` with your own destination.

```sh
docker compose exec -e CP_OIDC_SUBJECT="${CP_OIDC_SUBJECT:-}" mcp node mcp-server/dist/accounts.js connect wordpress SITE_ID
```

[Set your sign-in ID](#before-you-connect) · [Check the connection](#verify-your-account)

## Mastodon

**What you need** — User token for reading the account and writing statuses. Defaults include mastodon.social and mastodon.online

Replace `mastodon.social` with your own destination.

```sh
docker compose exec -e CP_OIDC_SUBJECT="${CP_OIDC_SUBJECT:-}" mcp node mcp-server/dist/accounts.js connect mastodon mastodon.social
```

[Set your sign-in ID](#before-you-connect) · [Check the connection](#verify-your-account)

## Dev.to

**What you need** — Dev.to personal API key

```sh
docker compose exec -e CP_OIDC_SUBJECT="${CP_OIDC_SUBJECT:-}" mcp node mcp-server/dist/accounts.js connect devto
```

[Set your sign-in ID](#before-you-connect) · [Check the connection](#verify-your-account)

## Hashnode

**What you need** — Personal token with publishing rights and an active Pro publication

Replace `PUBLICATION_ID` with your own destination.

```sh
docker compose exec -e CP_OIDC_SUBJECT="${CP_OIDC_SUBJECT:-}" mcp node mcp-server/dist/accounts.js connect hashnode PUBLICATION_ID
```

[Set your sign-in ID](#before-you-connect) · [Check the connection](#verify-your-account)

## Tumblr

**What you need** — User OAuth token with blog write access

Replace `BLOG_NAME` with your own destination.

```sh
docker compose exec -e CP_OIDC_SUBJECT="${CP_OIDC_SUBJECT:-}" mcp node mcp-server/dist/accounts.js connect tumblr BLOG_NAME
```

[Set your sign-in ID](#before-you-connect) · [Check the connection](#verify-your-account)

## Medium

**What you need** — Existing legacy integration token

```sh
docker compose exec -e CP_OIDC_SUBJECT="${CP_OIDC_SUBJECT:-}" mcp node mcp-server/dist/accounts.js connect medium
```

[Set your sign-in ID](#before-you-connect) · [Check the connection](#verify-your-account)

## Ghost

**What you need** — Ghost(Pro) Admin URL and Admin API key

Replace `https://YOUR_SITE.ghost.io` with your own destination.

```sh
docker compose exec -e CP_OIDC_SUBJECT="${CP_OIDC_SUBJECT:-}" mcp node mcp-server/dist/accounts.js connect ghost https://YOUR_SITE.ghost.io
```

[Set your sign-in ID](#before-you-connect) · [Check the connection](#verify-your-account)

## Verify your account

Run this in the same terminal. Ask your assistant to list your accounts and compare the results. If the CLI shows an account missing from chat, verify the issuer and exact subject with your administrator before connecting again. The social account ID in this list is for managing that connection. Keep using your sign-in ID for `CP_OIDC_SUBJECT`.

```sh
docker compose exec -e CP_OIDC_SUBJECT="${CP_OIDC_SUBJECT:-}" mcp node mcp-server/dist/accounts.js list
```

To rotate a credential replace `list` with `reconnect ACCOUNT_ID TARGET`, omitting TARGET for platforms without one. To remove an account, cancel pending jobs first, use `disconnect ACCOUNT_ID`, then revoke the credential at the provider.
