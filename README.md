# Engram Helm Chart

Self-hosted spaced repetition flashcard service [Engram](https://github.com/bestnite/engram) — FSRS v6 scheduling, Anki `.apkg` compatibility, and a native MCP server.

## Features

- **FSRS v6** scheduling algorithm (better retention modeling than legacy SM-2)
- **Anki compatible** — import/export `.apkg` decks with full fidelity
- **Native MCP server** — connect Claude Desktop, Cursor, or any MCP client at `/mcp`
- **PostgreSQL backed** with SQLite option for single-user setups
- **OIDC/SSO** support for multi-user access
- **Optional autoscaling** and PVC media storage

## Prerequisites

- Kubernetes 1.24+ (or k3s)
- Helm 3.20+
- PostgreSQL for production (SQLite works for single-user)

## Installation

### Default (SQLite, single user)

```bash
helm install engram murphygargantua-agent/helm-engram --create-namespace
```

### With PostgreSQL

```bash
helm install engram \
  --set db.driver=postgres \
  --set db.dsn="postgres://user:pass@host:5432/engram?sslmode=disable" \
  murphygargantua-agent/helm-engram --create-namespace
```

### With a reverse proxy and ingress

```yaml
# values.yaml
ingress:
  enabled: true
  className: nginx
  hosts:
    - host: engram.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: engram-tls
      hosts:
        - engram.example.com
```

## Configuration

| Parameter | Description | Default |
|---|---|---|
| `image.repository` | Engram Docker image | `nite07/engram` |
| `image.tag` | Image tag | `latest` |
| `db.driver` | Database driver (`postgres`/`sqlite`) | `postgres` |
| `db.dsn` | Database connection string | `postgres://engram:engram@db:5432/engram?sslmode=disable` |
| `base.baseUrl` | Public URL for email/OIDC | `https://engram.example.com` |
| `media.storageClass` | Storage class for media (emptyDir if unset) | `""` |
| `secret.existing` | Existing secret name (auto-generates if unset) | `""` |

See `.env.example` in the [Engram repo](https://github.com/bestnite/engram/blob/main/.env.example) for all available env vars.

## Testing

### Without a cluster

```bash
helm lint .                    # chart structure validation
helm template my-release . | kubeconform -kubernetes-version 1.30.0 -summary   # schema validation
helm unittest .              # unit tests for templates
```

### With a cluster

```bash
helm install engram . --create-namespace   # deploy
helm test engram                           # e2e tests (if defined)
```

CI runs `helm lint`, `helm unittest`, and `kubeconform` on every push/PR to `main`.

## License

AGPL-3.0

Engram is developed by [bestnite](https://github.com/bestnite/engram). This chart is not affiliated with or endorsed by Engram.
