# Sinduk GitHub Action

Run CI/CD steps with zero-knowledge secrets decrypted in memory via [`sinduk`](https://github.com/imShakil/sinduk) and `SINDUK_IDENTITY` — no `.env` files written to disk and no master password in CI.

## Usage

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run tests with production secrets
        uses: imShakil/sinduk-action@v1
        with:
          identity: ${{ secrets.SINDUK_IDENTITY }}
          server: ${{ vars.SINDUK_SYNC_SERVER }}
          token: ${{ secrets.SINDUK_SYNC_TOKEN }}
          project: app
          env: prod
          command: pytest
```

## Setup

1. Create a machine identity scoped to a single environment vault (defaults to `viewer` role):
   ```bash
   sinduk identity create --machine ci-prod --project app --env prod
   ```
2. Save the printed `SINDUK_IDENTITY` value as a repository/environment secret in GitHub (`SINDUK_IDENTITY`).
3. Set `SINDUK_SYNC_SERVER` (variable) and `SINDUK_SYNC_TOKEN` (secret) if pulling from a Sinduk Relay server.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `identity` | Yes | — | Machine identity token (`SINDUK_IDENTITY`). |
| `command` | Yes | — | Command to execute under `sinduk run`. |
| `project` | No | `""` | Project name (used with `env`). |
| `env` | No | `""` | Environment name (used with `project`). |
| `vault` | No | `""` | Vault name (alternative to `project` + `env`). |
| `server` | No | `""` | Sinduk Relay API URL (`SINDUK_SYNC_SERVER`). |
| `token` | No | `""` | Sinduk Relay API bearer token (`SINDUK_SYNC_TOKEN`). |
| `version` | No | `""` | Optional `sinduk` version (e.g. `3.2.0`) or pip specifier. |

## Security

- Secrets are fetched as signed Bundle v2 blobs, verified, and decrypted **in memory** using the machine identity's X25519 private key.
- No `.env` files or plaintext secrets are written to disk.
- Machine identities are typically granted `viewer` access to a single environment vault (`app/prod`), isolating environments cryptographically.
