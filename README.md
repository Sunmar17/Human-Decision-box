# Human Decision Box

Deploys the hdxtib stack (web-app, py-backend, the STEP, Lean and ontology workers,
PocketBase and the nginx front door) to a Docker host with [Ansible](https://www.ansible.com/).
It contains no environment-specific values and no secrets. Hostnames, versions and the
environment file come from the config repository (`hd-config`), which runs this box from
a GitLab CI/CD pipeline.

## What the `hdxtib` role does

1. Checks out six repositories side by side below `hd_base_dir` (`web-app`, `backend`,
   `step-contact-matrix-extraction`, `knowledge-engineering`, `theorem-proving`,
   `neurosym-asp`). `web-app/compose.yml` builds from the parent directory, so this layout
   is required. The checkout fails if tracked files were edited by hand on the server.
2. Writes `web-app/.env.local` with mode `0600`, from the environment file of the config
   repository plus an optional secrets file that already exists on the host.
3. Builds the images, then recreates the containers with
   `docker compose -p <project> --env-file .env.local -f compose.yml -f compose.prod.yml up --force-recreate -d`.
   A failed build leaves the running containers alone.
4. Waits until `/` and `/pb/api/health` answer on the host.

## Variables

Set these in the inventory of the config repository.

| Variable | Required | Meaning |
|---|---|---|
| `hd_base_dir` | yes | Directory that holds the six repositories |
| `hd_project_name` | yes | Compose project name; must match the running stack so its data volumes are reused |
| `hd_env_src` | yes | Absolute path on the runner to the environment file |
| `hd_server_secrets_file` | no | File on the host with `KEY=value` secrets to append to the environment file |
| `hd_default_version` | no | Branch, tag or commit for repositories not listed below (default `main`) |
| `hd_repo_versions` | no | Map of repository name to branch, tag or commit |
| `hd_git_user`, `hd_git_token` | no | Read-only credentials for private repositories |
| `hd_compose_files` | no | Compose files, default `compose.yml` and `compose.prod.yml` |
| `hd_services` | no | Services to start, default all |
| `hd_build_services` | no | Services whose images are rebuilt, default all; others keep their existing image |
| `hd_http_port`, `hd_health_paths` | no | Health check target on the host |

All defaults are in `ansible/roles/hdxtib/defaults/main.yml`.

## Target host requirements

Python 3, git 2.31 or newer, Docker with the Compose plugin, and an SSH user that is in
the `docker` group.

## Local testing

The `Vagrantfile` and `inventory_vagrant.yml` are leftovers from the box template. They do
not set the required `hd_*` variables, so `vagrant up` fails at the first check of the
role and is not a supported way to test this box.

## Running it

See the `hd-config` repository: its `deploy production` job clones this repository and runs
`ansible/playbook.yml`.
