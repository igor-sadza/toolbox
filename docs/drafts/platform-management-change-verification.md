# Platform Management Change Verification (Draft)

Status: draft operational checklist. Items are derived from repository source and existing playbooks, not from a verified live deployment. See [evidence boundaries](../overview.md#evidence-boundaries).

Scope: run after a management change to the platform before accepting it. Covers runtime selection changes (image tag, environment profile, Compose), image source changes (Dockerfile, pins, bundled config), automation changes (workflows, release rules), and catalogue/documentation changes. This checklist is independent of the bootstrap preflight checklist.

## 1. Classify the Change and Record the Before State

- [ ] Identify the change class: runtime selection, image source, automation, or docs/catalogue. Sections below select the checks.
- [ ] Record the running image: `docker inspect --format '{{.Config.Image}}' toolbox` and the image digest via `docker image inspect`. Keep the previous tag available for rollback.
- [ ] Preserve [container-local data](../reference/runtime.md#persistence-boundaries) first: recreation replaces the writable filesystem.

## 2. Source-Level Checks (all change classes)

- [ ] Review the diff and confirm only intended files changed: `git diff` and `git status --short`.
- [ ] For environment/profile changes, confirm which profile Make selects and that only command-line `TOOLBOX_IMAGE`/`TOOLBOX_VERSION` are reliably reapplied after sourcing. Source: [environment profile](../reference/runtime.md#environment-profile).
- [ ] For tool pin or catalogue changes, validate the generator before running it: confirm the `<!-- tools:start -->` and `<!-- tools:end -->` marker lines exist in order in [tools.md](../reference/tools.md), then run `bash -n .cicd/docs/update-tools.sh` and `.cicd/docs/update-tools.sh`. A later generator failure can leave earlier incremental changes; review the file even after failure. Source: [image maintenance](../playbooks/image-maintenance.md#review-an-update).
- [ ] Emulate PR checks locally when Docker and `act` are available: `make cicd`. The [act entrypoint](../../.cicd/github/act.sh) runs `act pull_request` against [release.yml](../../.github/workflows/release.yml) and never publishes.
- [ ] On Renovate PRs, inspect the checksum/catalogue refresh on the final refreshed commit, and merge only when the build is green on that commit. Investigate unexpected binary asset changes before accepting replacement checksums.

## 3. Image Checks (image source changes)

- [ ] Build: `make build` (or `make start-local` to build and start).
- [ ] Smoke test: `make test` or `make test IMAGE=<image>`. The [smoke script](../../.cicd/tests/smoke.sh) verifies tool presence, Neovim plugins/Mason/parsers, language attach, session identity (UID/GID/groups/umask/PATH), and image hygiene (no secret-like values in history, no APT proxy).
- [ ] Accept the coverage gap: smoke checks do not validate Compose mounts, wrapper dispatch, Docker socket access, NFS/FUSE, clipboard, or cloud connectivity.
- [ ] On checksum mismatch, stop and verify the upstream asset and download integrity before refreshing checksums. Never bypass `NO_PUBKEY`/`EXPKEYSIG` verification. Source: [failure triage](../playbooks/image-maintenance.md#failure-triage).
- [ ] Do not run semantic-release locally as validation; the checked-in [configuration](../../.releaserc.yml) permits real writes.

## 4. Deployment Checks (runtime selection changes)

- [ ] Recreate: `make start` or `make start TOOLBOX_VERSION=<tag>`.
- [ ] Confirm the selected image: `docker inspect --format '{{.Config.Image}}' toolbox` reports the intended tag.
- [ ] Confirm the session: `./toolbox id` shows the caller's numeric UID/GID; a missing working directory falls back to home.
- [ ] Re-verify storage after recreation: declared NFS mounts are re-established subject to availability; check with `findmnt <destination>` and stop if source or contents differ. Ad-hoc attachments must be remounted. Source: [storage](../playbooks/storage.md).
- [ ] Where the change touches integrations, run the narrow checks owned by their references: `opencode mcp list` expects `atlassian` connected ([OpenCode](../reference/opencode.md#verification)); compare `lazy-lock.json` and the Mason registry pin ([Neovim](../reference/neovim-integration.md#updates-and-verification)).

## 5. Post-Merge and Registry Checks (automation changes)

- [ ] Inspect the workflow run for the merged commit. [release.yml](../../.github/workflows/release.yml) runs preflight (Gitleaks) → build (hadolint, build, push by digest) → release (semantic-release) → promote. The promote job always re-tags `develop`; on a release it tags the version and `latest`, and fails if the version tag already exists with a different digest.
- [ ] Confirm the registry tag maps to the expected digest before selecting the image, for example with `crane digest ghcr.io/igor-sadza/toolbox:<tag>` or `docker buildx imagetools inspect`.
- [ ] Confirm the release decision matches [.releaserc.yml](../../.releaserc.yml) rules for the commit types merged.
- [ ] Known documentation conflict: [automation](../reference/automation.md) describes `edge`/`edge-<sha>`/`weekly` tags, a freshness guard, and `checksums`/`nvim-lock` workflows that are not present in the current `.github/workflows/` directory (only `release.yml` and `cleanups.yml` exist). Verify against actual workflow runs and registry tags; do not rely on the document until reconciled.
- [ ] If versioned publication fails after a release, recover with a versioned digest from the exact failed run rather than a floating tag. Source: [failure recovery](../reference/automation.md#failure-recovery).

## 6. Rollback Verification

- [ ] Roll back with `make start TOOLBOX_VERSION=<older-tag>`; the older tag must still exist in the registry.
- [ ] Confirm the reported image, then confirm the session with `./toolbox id`.
- [ ] Accept the limit: rollback does not undo changes to host-mounted files.

## 7. Record the Outcome

- [ ] Record: change description, before/after image tag and digest, checks run with results, checks skipped with reasons, and the accept/rollback decision.
- [ ] File follow-up work in the [roadmap](../roadmap.md) when verification exposes a gap instead of leaving it implicit.
