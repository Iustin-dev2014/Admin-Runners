# UMN Admin Runners

This repository hosts ephemeral Personal Runner workflows. Each workflow run is an independent runner lifecycle; there is deliberately **no global concurrency group**, so multiple runners can start at the same time.

## Personal Runner workflow

The `UMN Personal Runner` workflow is started by Admin with four dispatch inputs:

- `tailscale_client_id` — Tailscale federated OIDC client ID (not a secret).
- `tailscale_audience` — OIDC audience (not a secret).
- `admin_tailscale_ip` — current Admin Node Tailscale IPv4 address.
- `run_minutes` — optional lifetime, 5–340 minutes.

The workflow stores no repository secrets or variables. It uses GitHub Actions OIDC (`id-token: write`) and `tailscale/github-action@v4` to create an ephemeral device tagged `tag:umn-personal-runner`, enables Tailscale SSH, verifies Docker and Admin reachability, and waits for Admin commands. Admin can retire the runner by connecting over Tailscale SSH and creating `/run/umn-personal-runner.stop`.

## One-time Tailnet prerequisites

Before the first dispatch, a Tailnet administrator must:

1. Create/authorize the tag `tag:umn-personal-runner`.
2. Configure Tailscale Workload Identity Federation to trust GitHub Actions for `Iustin-dev2014/Admin-Runners` (restrict the subject to this repository and the `main` ref/workflow).
3. Grant the federated identity only the `auth_keys` scope and the `tag:umn-personal-runner` tag.
4. Add a narrow Tailscale SSH policy allowing the Admin Node identity (for example `tag:umn-admin`) to connect as root to `tag:umn-personal-runner`. Do not grant the runner reciprocal access to Admin.
5. Ensure the Admin Node's Tailscale IP is passed at dispatch time.

The OIDC client ID and audience are non-secret identifiers; they are supplied as workflow-dispatch inputs so this repository needs no secrets or variables. Tailscale still must have an explicit federation trust rule for this repository. A workflow cannot create that trust or bypass Tailnet ACLs.

## Security model

- Every GitHub-hosted runner is ephemeral and disappears when its workflow ends.
- Tailscale SSH is the only intended remote-control path.
- Root access is confined to the ephemeral runner VM; it does not grant root access to Admin Node.
- The workflow has no concurrency lock, so independent runner jobs can coexist.
- The workflow does not claim that a runner is registered in the Admin scheduler until Admin discovers and validates its live Tailscale peer.
