# Platform Bootstrap Preflight (Draft)

Status: draft operational checklist. Items are derived from repository source and existing playbooks, not from a verified live deployment. See [evidence boundaries](../overview.md#evidence-boundaries).

Scope: run before the first bootstrap of the Toolbox platform on a host, or after a clean host/checkout. This checklist stops at "ready to start" plus a first-run confirmation. For verifying changes to an existing deployment, use the separate change-verification checklist.

## 1. Host Prerequisites

- [ ] Bash, GNU Make, Docker, and Compose are installed and usable by the invoking user. Source: [usage](../playbooks/usage.md).
- [ ] Host is Linux amd64. ARM and Docker Desktop portability are not established.
- [ ] `/dev/fuse` exists, or the `devices` mapping in [docker-compose.yml](../../deployments/docker-compose.yml) is intentionally removed. Source: [usage troubleshooting](../playbooks/usage.md#troubleshooting).
- [ ] The invoking user can reach the Docker daemon. Accept that Docker-daemon access is effectively root-equivalent on the host. Source: [runtime](../reference/runtime.md).

## 2. Checkout and Wrapper

- [ ] Checkout is complete and `make help` lists `start`, `start-local`, `pull`, `build`, `stop`, `host`, `test`, `install`, `cicd`. Source: [Makefile](../../Makefile).
- [ ] `./toolbox --help` prints usage. The wrapper requires a running container named `toolbox` (override with `TOOLBOX_CONTAINER`). Source: [toolbox](../../toolbox).

## 3. Environment Profile

- [ ] Confirm which file Make selects: `.env.$(ENV)` (`ENV=dev` by default), then `.env`, then [`.env.example`](../../.env.example). Check which of these files exist before starting. Source: [environment profile](../reference/runtime.md#environment-profile).
- [ ] Create local overrides with `cp .env.example .env`. Use only trusted profile files: Make sources the selected file as Bash code.
- [ ] Remember that only command-line `TOOLBOX_IMAGE` and `TOOLBOX_VERSION` are reapplied after sourcing; other command-line overrides may not replace profile values.

## 4. Image Selection

- [ ] Record the intended `TOOLBOX_IMAGE` and `TOOLBOX_VERSION`. The profile sets `ghcr.io/igor-sadza/toolbox:latest`; Compose falls back to `stable` when unset; the Makefile help lists tags `latest | X.Y.Z | weekly | edge`. Confirm the intended tag explicitly instead of relying on a default.
- [ ] Confirm registry reachability and any required `docker login` for the image. `pull_policy: always` is set in Compose, and `make start` pulls before creating the container.
- [ ] For a lasting pin, set `TOOLBOX_VERSION` in the environment file Make selects. Source: [usage](../playbooks/usage.md#update-roll-back-and-stop).

## 5. Compose Exposure Review

Review [docker-compose.yml](../../deployments/docker-compose.yml) and confirm each item is accepted for this host. Source: [runtime](../reference/runtime.md).

- [ ] Writable bind mount `/home:/home` (host home, no propagation configured).
- [ ] Host Docker socket mounted at `/var/run/docker.sock`.
- [ ] `network_mode: host` and `extra_hosts` entry `toolbox:127.0.1.1`.
- [ ] `cap_add: SYS_ADMIN` and `security_opt: apparmor:unconfined` (enable ad-hoc mounts inside the container).
- [ ] `group_add: "21003"` and `"21004"` (OpenCode Ledger groups).
- [ ] Relative mount `../../opencode:/opt/toolbox/config/opencode`: confirm the host directory exists relative to the checkout and is the intended OpenCode config source.
- [ ] `restart: unless-stopped`: confirm the container surviving host reboots is desired.

## 6. Identity and Shared-Use Trust

- [ ] Understand the session model: [toolbox.sh](../../build/rootfs/usr/bin/toolbox.sh) runs first as root, then drops to the caller's numeric UID/GID plus host groups, the shared group, and `sudo`. Source: [identity and trust](../reference/runtime.md#identity-and-trust).
- [ ] If multiple users share one container, accept that passwordless sudo and group-writable shared configuration let any user change tooling for other sessions.
- [ ] Default umask is `0002` (group-writable, world-readable new files). Plan restrictive permissions for secrets, including files under mounted home directories.

## 7. Storage and Host Access

- [ ] No NFS volume is active by default. If a declared NFS mount is required, adapt the commented service mount and top-level volume, prefer NFSv4, and accept the documented `soft` mount risk. Source: [storage](../playbooks/storage.md#declared-nfs-mount).
- [ ] Plan remounting of any ad-hoc NFS/FUSE attachments; they do not survive recreation.
- [ ] Treat `make host` / `./toolbox --host` as an approved-use-only escape hatch: it runs as host root via `chroot /host`. Source: [host access](../reference/runtime.md#host-access).

## 8. First-Run Confirmation

- [ ] Start the platform: `make start`. Expected: Compose creates a running `toolbox` container from the selected image.
- [ ] Confirm state: `docker inspect --format '{{.State.Status}}' toolbox` returns `running`.
- [ ] Confirm identity: `./toolbox id` reports numeric UID/GID matching the caller. Working directory falls back caller path → home → `/`.
- [ ] Optional image confidence: `make test IMAGE=<selected image>` runs the [smoke checks](../../.cicd/tests/smoke.sh). Note the limits: smoke checks do not validate Compose mounts, wrapper dispatch, Docker socket access, NFS/FUSE, clipboard, or cloud connectivity. Source: [image maintenance](../playbooks/image-maintenance.md#build-and-test).

## 9. Go / No-Go Record

- [ ] Record: host, checkout revision, selected environment file, image tag and digest, reviewer, date, and any accepted deviations (for example removed FUSE mapping or declined socket mount).
- [ ] Do not start when any item above is unresolved and the deviation is not recorded.
