---
name: writing-compose-files
description: Write, review and fix Docker Compose files and repository layouts for OrcaCD, the GitOps tool for Docker. Use when creating or changing a compose.yaml in a repository deployed by OrcaCD, when adding a new service or application to such a repository, or when a compose file is rejected by the OrcaCD deployment policy.
---

# Writing compose files for OrcaCD

Requires OrcaCD ≥ 0.7.0.

OrcaCD deploys a compose file from a Git repository to an agent on a Docker host. Most compose files work unchanged, but OrcaCD differs from running `docker compose up` yourself in a few ways. Check every compose file you write or change against this skill.

## How OrcaCD deploys

- **One application is one compose file**: a repository, a branch and a path, deployed by one agent. Several applications can share a repository.
- **Only that file and the selected additional files reach the agent.** OrcaCD writes the compose file to `<DEPLOYMENTS_DIR>/<project>/compose.yaml` on the agent. Other files from the repository are only copied if the user selects them under **Additional files** in OrcaCD. A `.env` next to the compose file, Dockerfiles and override files are never used.
- **Relative paths resolve in the application's directory on the agent**, e.g. `./data` becomes `<DEPLOYMENTS_DIR>/<project>/data`. That works well for data directories. A relative bind mount of a config file only works if the file is selected as an additional file, otherwise Docker creates an empty directory in its place.
- **The project name comes from the application name**: lowercased, every character except `a-z`, `0-9` and `_` replaced by `-`.
- **A commit only deploys when the compose file or a selected additional file changed.** Commits that only touch other files are recorded but deploy nothing.
- **OrcaCD never builds images.** Build and push images in CI and reference them by tag.
- Services removed from the file are removed on the next deploy (`--remove-orphans`).

## Repository layout

Use one directory per application, so each compose file has room for its config files and docs next to it:

```text
apps/
  nextcloud/compose.yaml
  monitoring/compose.yaml
  monitoring/config/prometheus.yml
```

With several agents, group by agent instead, e.g. `production/nextcloud/compose.yaml`. The file name must end in `.yml` or `.yaml`.

## Rules the agent enforces

The agent rejects the whole deployment if the file breaks one of these rules. See [references/deployment-policy.md](references/deployment-policy.md) for the exact rules and error messages.

- No `include`, no `extends` with `file:`, no `label_file`, even if the other file is an additional file. Use `extends` only within the same file.
- No `privileged`, `use_api_socket`, `devices`, `device_cgroup_rules` or `volumes_from`.
- No host namespaces: `network_mode`, `pid`, `ipc`, `uts`, `userns_mode` and `cgroup` must not be `host` or `container:...`. `network_mode: service:<name>` is fine.
- No dangerous `cap_add`, e.g. `ALL`, `SYS_ADMIN`, `NET_ADMIN`, `SYS_PTRACE`. Harmless ones like `NET_BIND_SERVICE` or `CHOWN` are fine.
- `security_opt` only allows `no-new-privileges`.
- No `driver_opts` on volumes, so NFS or CIFS volumes defined that way are rejected.
- Bind mounts, `env_file` and file-based `secrets`/`configs` can't use system paths (`/`, `/etc`, `/usr`, `/var/lib/docker`, the Docker socket, ...), home directories themselves or credential paths below them (`.ssh`, `.aws`, `.docker`, ...), or another application's directory. If the agent sets `RESTRICT_VOLUMES_TO_DEPLOYMENTS_DIR=true`, every host path must be inside the application's own directory.

Don't work around a rejection by suggesting `ALLOWED_PRIVILEGED_APPS`. It turns off all checks for the application and is only meant for tools that really need host access, such as monitoring agents reading the Docker socket. If that's the case, tell the user and let them decide.

## Config files

In this order of preference:

1. Commit the config file next to the compose file or in a directory below it, and mount it with a relative path:

   ```yaml
   services:
     prometheus:
       image: prom/prometheus:v3.5.0
       volumes:
         - ./config/prometheus.yml:/etc/prometheus/prometheus.yml:ro
   ```

   The user has to select the file in OrcaCD under **Additional files**, when creating the application or later in **Settings → General**. Always tell them which files to select. For an existing application, first push the config file alone, let the user select and save it, and only then push the compose file with the mount. The other way round, the mount is deployed before the file is there. Up to 64 files with 8 MiB in total, see [Additional files](https://orcacd.dev/docs/guides/additional-files). Never put secrets in these files.

2. For a short config, put it inline with a `configs` entry using `content`. This needs no step in OrcaCD:

   ```yaml
   services:
     proxy:
       image: caddy:2.10.2
       configs:
         - source: caddyfile
           target: /etc/caddy/Caddyfile
   configs:
     caddyfile:
       content: |
         example.com {
           reverse_proxy app:8080
         }
   ```

3. Configure the service through environment variables.
4. Bake the config into an image built in CI.

## Environment variables and secrets

Never commit secrets to the compose file or the repository. Reference an env file instead:

```yaml
services:
  app:
    image: ghcr.io/example/app:1.4.2
    env_file: .env
```

- The file has to be inside the application's directory. The agent creates it empty on the first deployment, and the user fills in the values in OrcaCD under **Settings → Environment Variables** of the application. They are stored only on the agent.
- `${VAR}` interpolation in the compose file reads the same `.env` file on the agent.
- Entries are secrets unless the line above them is `# orcacd:public`. Secrets can only be replaced, never read back.

Tell the user which variables they need to set after the first deploy. With the OrcaCD MCP server connected, `list_env` shows which ones are set and `preview_env_update` with `update_env` sets them. Prefer that the user enters secrets in OrcaCD, so they don't end up in the chat. See [Environment Files](https://orcacd.dev/docs/advanced/architecture/environment).

## Images

- Pin a version tag (`postgres:17.6`) or a digest, so every update is a commit that can be reviewed.
- A Git deploy doesn't pull a moved tag again. To follow a mutable tag like `latest`, enable **Image Polling** or the **Image Pull Webhook** in the application's settings ([docs](https://orcacd.dev/docs/advanced/architecture/applications#image-updates)).
- Images from private registries need `docker login` on the agent host, as the user that starts the agent.

## Health

OrcaCD shows the application's health from the containers, and can roll back deployments that don't become healthy.

- Add a `healthcheck` to services where it makes sense. A running container without one counts as healthy.
- Containers that exit after their work, like migrations or init jobs, count as unhealthy. With automatic rollback on unhealthy deployments, every deploy would be rolled back. Run such tasks in the service's entrypoint instead, or tell the user.
- Set a `restart` policy on long-running services. OrcaCD warns if it's missing.
- Databases need a volume, or their data is lost on the next recreate. OrcaCD warns about this too.

## Other pitfalls

- Don't set the labels `managed_by` or `orca-cd.application-id`. OrcaCD sets them and overwrites yours.
- `profiles` are not activated, so services with a profile don't start.
- Avoid `container_name`, unless needed. It makes the deployment fail if a container with that name already exists on the host.

## Before you commit

1. Run `docker compose -f <file> config --quiet` to check the syntax, if Docker is available.
2. Check the file against the rules above.
3. Tell the user which additional files to select, which env variables to set, and which settings to enable (image polling, rollbacks). These settings can also be kept in the compose file with [`x-orcacd`](https://orcacd.dev/docs/advanced/architecture/compose-extension).
