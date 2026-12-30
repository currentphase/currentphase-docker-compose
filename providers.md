# Connect social accounts

Run these commands from the Compose directory on your VPS. Replace `YOUR_USER_ID` with the user ID from your OAuth provider (the access token’s `sub`). Use the same identity you used to sign in with your assistant.

Enter credentials only at the hidden prompt. Keep them out of commands, configuration files and chat.

## Bluesky

**What you need** — [App password](https://bsky.app/settings/app-passwords) for a Bluesky-hosted account

Replace `yourhandle.bsky.social` with your own destination.

```sh
docker compose exec -e CP_OIDC_SUBJECT='YOUR_USER_ID' mcp node mcp-server/dist/accounts.js connect bluesky yourhandle.bsky.social
```

[Check the connection](#verify-your-account)

## X

**What you need** — User token with users.read, tweet.read and tweet.write from your developer application

```sh
docker compose exec -e CP_OIDC_SUBJECT='YOUR_USER_ID' mcp node mcp-server/dist/accounts.js connect x
```

[Check the connection](#verify-your-account)

## Telegram

**What you need** — Bot token. Give the bot permission to post in the channel. A numeric channel ID also works

Replace `@your_channel` with your own destination.

```sh
docker compose exec -e CP_OIDC_SUBJECT='YOUR_USER_ID' mcp node mcp-server/dist/accounts.js connect telegram @your_channel
```

[Check the connection](#verify-your-account)

## Discord

**What you need** — Incoming webhook URL for the channel

```sh
docker compose exec -e CP_OIDC_SUBJECT='YOUR_USER_ID' mcp node mcp-server/dist/accounts.js connect discord
```

[Check the connection](#verify-your-account)

## Slack

**What you need** — Channel webhook URL. The label identifies the connection, the webhook selects the channel

Replace `general` with your own destination.

```sh
docker compose exec -e CP_OIDC_SUBJECT='YOUR_USER_ID' mcp node mcp-server/dist/accounts.js connect slack general
```

[Check the connection](#verify-your-account)

## WordPress.com

**What you need** — WordPress.com OAuth token with publishing rights. Use the numeric site ID

Replace `SITE_ID` with your own destination.

```sh
docker compose exec -e CP_OIDC_SUBJECT='YOUR_USER_ID' mcp node mcp-server/dist/accounts.js connect wordpress SITE_ID
```

[Check the connection](#verify-your-account)

## Mastodon

**What you need** — User token for reading the account and writing statuses. Defaults include mastodon.social and mastodon.online

Replace `mastodon.social` with your own destination.

```sh
docker compose exec -e CP_OIDC_SUBJECT='YOUR_USER_ID' mcp node mcp-server/dist/accounts.js connect mastodon mastodon.social
```

[Check the connection](#verify-your-account)

## Dev.to

**What you need** — Dev.to personal API key

```sh
docker compose exec -e CP_OIDC_SUBJECT='YOUR_USER_ID' mcp node mcp-server/dist/accounts.js connect devto
```

[Check the connection](#verify-your-account)

## Hashnode

**What you need** — Personal token with publishing rights and an active Pro publication

Replace `PUBLICATION_ID` with your own destination.

```sh
docker compose exec -e CP_OIDC_SUBJECT='YOUR_USER_ID' mcp node mcp-server/dist/accounts.js connect hashnode PUBLICATION_ID
```

[Check the connection](#verify-your-account)

## Tumblr

**What you need** — User OAuth token with blog write access

Replace `BLOG_NAME` with your own destination.

```sh
docker compose exec -e CP_OIDC_SUBJECT='YOUR_USER_ID' mcp node mcp-server/dist/accounts.js connect tumblr BLOG_NAME
```

[Check the connection](#verify-your-account)

## Medium

**What you need** — Existing legacy integration token

```sh
docker compose exec -e CP_OIDC_SUBJECT='YOUR_USER_ID' mcp node mcp-server/dist/accounts.js connect medium
```

[Check the connection](#verify-your-account)

## Ghost

**What you need** — Ghost(Pro) Admin URL and Admin API key

Replace `https://YOUR_SITE.ghost.io` with your own destination.

```sh
docker compose exec -e CP_OIDC_SUBJECT='YOUR_USER_ID' mcp node mcp-server/dist/accounts.js connect ghost https://YOUR_SITE.ghost.io
```

[Check the connection](#verify-your-account)

## Verify your account

Verify with the same subject. Use the returned account ID for later operations.

```sh
docker compose exec -e CP_OIDC_SUBJECT='YOUR_USER_ID' mcp node mcp-server/dist/accounts.js list
```

To rotate a credential replace `list` with `reconnect ACCOUNT_ID TARGET`, omitting TARGET for platforms without one. To remove an account, cancel pending jobs first, use `disconnect ACCOUNT_ID`, then revoke the credential at the provider.
