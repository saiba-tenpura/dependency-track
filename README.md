# Docker Dependency-Track

My Dependency Track docker compose setup incl. an external Traefik instance. Using CDXGEN & Renovate to monitor software dependencies via CI.

## Architecture

```
Browser => Traefik => DT frontend ( / ) and DT API server ( /api ) => PostgreSQL
Gitea (external) - repos => Renovate job (Gitea Actions, every 6 hours) => update PRs + Dependency Dashboard issue
Gitea (external) - repos => SBOM job (Gitea Actions, nightly) => cdxgen => DT API => findings, license policies
```

## Setup

## Traefik Reverse Proxy
As for how to set up Traefik, refer to this [repository](https://github.com/saiba-tenpura/traefik-compose).

### Dependency-Track

1. On the DT host: `cp .env.example .env`, set `DTRACK_DOMAIN` and `POSTGRES_PASSWORD`.
2. Make sure the Traefik stack has created the external `proxy-network`, DNS points at the Traefik host, and provides TLS.
3. `docker compose config` to check the interpolation, then `docker compose up -d`.
4. Open `https://<DTRACK_DOMAIN>`, sign in with `admin` / `admin` and change the password.
5. Under Administration → Access Management → Teams → Automation: give the team `BOM_UPLOAD` and `PROJECT_CREATION_UPLOAD`, create an API key, and store it as the Gitea secret `DT_API_KEY`.
6. Enable the vulnerability sources you want (NVD, GitHub Advisories, OSV). Some need tokens, which DT keeps in its secret store. The first mirror can take a while.
7. Create a license group and a license policy (allow-list or deny-list). Policies are evaluated on BOM upload, on scheduled analysis and on manual trigger; editing a policy does not re-run it immediately.

### Gitea
Can be setup using this [repository](https://github.com/saiba-tenpura/docker-gitea).

1. Create a bot user (for example `renovate-bot`) with a full name and an email address set.
2. Create a personal access token for it with:
  - issue read/write
  - organization read
  - repository read/write
  - user read
  - package read (if you use Gitea packages)

3. Give the bot write access to every repository in scope, for example through an organization team. Renovate skips repositories where the bot lacks push or pull permission, mirrors, and repositories with pull requests disabled.
4. Check that Actions are enabled on the instance and that a runner exists. The workflows use `runs-on: ubuntu-latest`, change that to your runner label. The SBOM job needs `git`, `curl`, `jq` and `sha256sum` on the runner image.
5. Create a [GitHub Token](https://github.com/settings/tokens/new) without any scopes for `GH_TOKEN`.
6. Create the repository, enable Actions for it, and add the secrets and variables.

| Secret          | Description                                            |
|-----------------|--------------------------------------------------------|
| `BOT_TOKEN`     | The Renovate bot's token.                              |
| `GH_TOKEN`      | A github.com token with no scopes.                     |
| `DT_API_KEY`    | The Dependency-Track API key.                          |

| Variable        | Description                                            |
|-----------------|--------------------------------------------------------|
| `REPO_FILTER`   | One glob such as `myorg/*`, used by both jobs.         |
| `DT_URL`        | `https://<DTRACK_DOMAIN>`.                             |
