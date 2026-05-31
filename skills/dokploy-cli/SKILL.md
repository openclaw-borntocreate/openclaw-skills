---
name: dokploy-cli
description: "Manage Dokploy deployments via the official CLI. Use when creating, deploying, starting, stopping, or deleting Docker Compose applications on Dokploy. Also use when listing projects, environments, applications, or databases managed by Dokploy. Trigger keywords: deploy, dokploy, compose, container, create app on server, restart service, server deployment."
---

# Dokploy CLI

Manage the Dokploy server using the official `@dokploy/cli`.

## Prerequisites

CLI installed globally: `dokploy` command available.

## Authentication

```bash
dokploy auth -u <DOKPLOY_URL> -t <API_KEY>
```

Or set env vars: `DOKPLOY_URL`, `DOKPLOY_API_KEY`.

## Quick Reference

For the full command catalog, see [references/cli-commands.md](references/cli-commands.md).

### Compose (Docker Compose apps)

```bash
# Create
dokploy compose create --name <name> --environmentId <env_id> --composeFile <path>

# Deploy / Redeploy
dokploy compose deploy --composeId <id>
dokploy compose redeploy --composeId <id>

# Lifecycle
dokploy compose start --composeId <id>
dokploy compose stop --composeId <id>

# Inspect
dokploy compose search
dokploy compose one --composeId <id>
dokploy compose read-logs --composeId <id>

# Delete
dokploy compose delete --composeId <id> --deleteVolumes
```

### Projects

```bash
dokploy project search [--q <query>]
dokploy project create --name <name> [--description <desc>]
```

### Environments

```bash
dokploy environment search
dokploy environment by-project-id --projectId <id>
dokploy environment create --name <name> --projectId <id>
```

### Applications

```bash
dokploy application search [--projectId <id>]
dokploy application one --applicationId <id>
dokploy application deploy --applicationId <id>
```

### Databases (PostgreSQL)

```bash
dokploy postgres create --name <name> --databaseName <db> \
  --databaseUser <user> --databasePassword <pass> \
  --dockerImage postgres:latest --environmentId <env_id>
```

## Important Notes

- All commands support `--json` for machine-readable output
- Deployment is asynchronous — check status with `compose one`
- The CLI validates inputs before sending to the API
