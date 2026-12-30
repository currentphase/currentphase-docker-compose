# Maintenance

Run commands in the directory containing compose.yaml. Keep the directory name and Compose project name stable so Docker reuses the same volume.

| Action | Command |
| --- | --- |
| Start in background | `docker compose up -d` |
| Show status | `docker compose ps` |
| Follow logs, exit with Ctrl+C | `docker compose logs -f` |
| Stop | `docker compose stop` |
| Pull configured images | `docker compose pull` |
| Apply changes | `docker compose up -d` |
| Remove containers and network, retain volumes | `docker compose down` |

## Backup

Choose a maintenance window away from scheduled sends. Stop writes before archiving SQLite. Store the archive and a separate copy of currentphase.env on encrypted storage. Both are sensitive.

```sh
umask 077
backup="$HOME/currentphase-$(date -u +%Y%m%dT%H%M%SZ).tar"
docker compose stop worker mcp &&
docker compose run --rm -T --no-deps mcp tar -C /data -cf - . > "$backup" &&
tar -tf "$backup" | grep -E '^\./(community.sqlite|credentials.key)$'
docker compose up -d
```

Check for **both** community.sqlite and credentials.key and a successful archive command. Test a restore before relying on the backup. Caddy certificates use a separate volume and can be reissued.

## Restore

Use a fresh deployment with an empty volume, the original env file and matching image version. Stop the old worker first. Verify the archive is trusted. Replace BACKUP.tar with its path.

```sh
docker compose run --rm -T --no-deps mcp sh -ec 'test -z "$(ls -A /data)" && tar -C /data -xf -' < BACKUP.tar
```

Continue only if this exits successfully. Start just MCP and the proxy.

```sh
docker compose up -d mcp caddy
docker compose ps
```

Verify accounts and drafts from your assistant. Check queued posts against actual deliveries before running `docker compose up -d worker`. Restoring an old queue can send posts again.

## Updates

Back up first and record your current revision with `git rev-parse HEAD`. Review the release notes and compare currentphase.env.example with your settings. Load the matching release archive using the updated [Quickstart](README.md#3-start-current-phase) after pulling the repository and before stopping the worker. Skip the Caddy pull if using an external proxy. The image tag is pinned. Pulling alone does not select a new version.

```sh
git pull --ff-only
docker compose config -q
```

Load the new image now. After Docker confirms the image tag, run the following commands.

```sh
docker compose pull caddy
docker compose stop worker
docker compose up -d
docker compose ps
docker compose logs --tail 30 mcp worker
```

Verify /health and list drafts. If a database migration fails, stop the deployment and restore the pre-update backup to a fresh volume using the previous version.

## Troubleshooting

| Symptom | Next step |
| --- | --- |
| mcp restarts | Run `docker compose logs --tail 30 mcp`. Check the three required values, then recreate containers |
| Caddy cannot obtain a certificate | Check DNS, firewall, port conflicts and `docker compose logs caddy` |
| /health works but sign-in fails | Check discovery, assistant callback registration, JWT audience including /mcp, issuer, scopes and clock |
| Browser shows 405 at /mcp | The MCP endpoint accepts POST. Test /health in a browser |
| Account missing | Compare the issuer and exact subject used by the CLI and assistant |
| Scheduled post overdue | Check worker logs and Delivery Report before retrying |
| Image pull denied | Check that the release tag exists and the package is accessible to your Docker account |

Redact personal data from logs before sharing. Never share credentials.key, tokens, backups or a full environment dump.
