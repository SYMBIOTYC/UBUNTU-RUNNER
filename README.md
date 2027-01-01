# SYMBIOTYC Ubuntu Browser Runner

Organization-owned GitHub Actions runner template for disposable Ubuntu 24.04 desktop sessions. This repository is the canonical non-fork replacement for the prototype in `vladleopold/ci-cd`.

## Runtime

- GitHub-hosted ephemeral `ubuntu-24.04` VM
- Xvfb display `:99` at 1440×900
- XFCE desktop
- Playwright-managed headed Chromium
- x11vnc/RFB bound to `127.0.0.1:5900`
- noVNC/websockify bound to `127.0.0.1:6080`
- Screenshots and startup logs uploaded as a short-retention Actions artifact

Each job gets a disposable VM. This is not a persistent self-hosted runner.

## Workflows

### Linux Browser Desktop

[`.github/workflows/linux-browser-desktop.yml`](.github/workflows/linux-browser-desktop.yml)

Triggers:
- `push` when the runner workflow or `runner-trigger.md` changes
- `schedule` every five minutes: `4-59/5 * * * *`
- `workflow_dispatch` for manual smoke, OIDC probe, or bounded test-session lifecycle

Scheduled runs request a short-lived GitHub OIDC JWT and claim one queued session from the Browser Session Broker. An empty queue is a successful no-op. Do not promise a five-minute start time until an actual `schedule` run has been observed.

### PR Smoke (no OIDC)

[`.github/workflows/linux-browser-desktop-pr.yml`](.github/workflows/linux-browser-desktop-pr.yml)

Validates XFCE, Chromium, screenshots and loopback-only VNC/noVNC. This workflow has `contents: read` only and must never receive `id-token: write`.

## Browser Session Broker

Endpoint: `https://symbiotyc-browser-session-broker.vladyslavchaplygin.workers.dev`

The production Broker verifies GitHub OIDC signature, issuer, audience, repository, immutable subject, branch and workflow reference. Its trust is pinned to this repository:

- Repository: `SYMBIOTYC/UBUNTU-RUNNER`
- Repository ID: `1520372582`
- Organization ID: `312847722`
- Branch: `refs/heads/main`
- Workflow ref: `SYMBIOTYC/UBUNTU-RUNNER/.github/workflows/linux-browser-desktop.yml@refs/heads/main`
- Audience: `symbiotyc-browser-session-broker`
- Subject: `repo:SYMBIOTYC@312847722/UBUNTU-RUNNER@1520372582:ref:refs/heads/main`

No static Broker token, PAT, or GitHub dispatch token is stored in this repository. Broker endpoint is public configuration; `SESSION_BROKER_URL` can be set as a repository variable, otherwise the workflow uses the canonical workers.dev URL.

Public session creation remains disabled until the website has authenticated identity and server-side admission/abuse controls. The test-seed gate is disabled by default and only used for bounded integration tests.

## Network and isolation

- VNC and noVNC listeners bind to loopback only.
- Never expose raw VNC or no-password noVNC via a public tunnel.
- Public viewing requires a separate authenticated outbound transport and Access-protected gateway.
- Do not store browser cookies, access tokens, customer secrets or user uploads in logs/artifacts.
- PR smoke has no OIDC permission.
- Do not run untrusted PR code on persistent or shared self-hosted machines.

## Tests

The main workflow runs the Node.js built-in test suite:

```bash
node --test tests/session-lifecycle.test.cjs
```

The tests cover session polling, explicit stop requests, terminal states and fail-closed handling of unknown states.

## Source and integration records

- Prototype source: [vladleopold/ci-cd](https://github.com/vladleopold/ci-cd)
- Broker implementation and deployment notes: [SYMBIOTYC/CLOUD-COMPUTE](https://github.com/SYMBIOTYC/CLOUD-COMPUTE/tree/main/services/browser-session)
- Broker API and current gates: [browser-session-broker.md](https://github.com/SYMBIOTYC/CLOUD-COMPUTE/blob/main/docs/browser-session-broker.md)
- Ubuntu desktop session architecture: [ubuntu-browser-desktop-sessions.md](https://github.com/SYMBIOTYC/CLOUD-COMPUTE/blob/main/docs/ubuntu-browser-desktop-sessions.md)

## Acceptance status

- [x] Organization-owned, non-fork repository created.
- [x] Canonical desktop workflow and lifecycle tests copied from the verified prototype.
- [x] Separate PR smoke workflow without OIDC.
- [x] Push-triggered desktop smoke passed: [run #53120393660](https://github.com/SYMBIOTYC/UBUNTU-RUNNER/actions/runs/53120393660).
- [x] No-OIDC PR smoke passed: [run #53120393665](https://github.com/SYMBIOTYC/UBUNTU-RUNNER/actions/runs/53120393665).
- [x] Broker accepted this exact repository/workflow OIDC identity; claim, CORS and public-create-disabled checks passed in [run #53120545622](https://github.com/SYMBIOTYC/UBUNTU-RUNNER/actions/runs/53120545622).
- [ ] First real `schedule` event observed on default branch.
- [ ] Five-minute queue polling cadence observed over multiple intervals.
- [ ] Website-to-session create/view/stop E2E completed after public admission controls are implemented.


## Persistent Ubuntu host boundary

This repository's GitHub-hosted Ubuntu 24.04 desktop is **ephemeral**. Its XFCE, Chromium, VNC/noVNC and process tree exist only for the duration of a workflow job. The job artifacts are diagnostics, not a resumable desktop.

A user's persistent Ubuntu server/desktop is a different machine and lifecycle, managed by [SYMBIOTYC/UBUNTU-TIME](https://github.com/SYMBIOTYC/UBUNTU-TIME) and the Cloud-Compute Worker Registry. The Runner only executes CI and bounded control-plane work.

**Runner A → B → C replacement must not touch the user's Ubuntu host:** no reboot, process kill, desktop restart, profile/volume deletion, database/container restart, Tunnel change or user integration reset. The host owns those services through systemd/container orchestration. Its heartbeat/lease health never authorizes a Runner to stop user workloads.

Current Runner workflow does not yet dispatch authenticated host tasks. Do not use the ephemeral desktop as a customer persistent VM and do not expose its loopback VNC/noVNC endpoint publicly. See the [UBUNTU-TIME continuity architecture](https://github.com/SYMBIOTYC/UBUNTU-TIME/blob/feature/ubuntu-time-host-agent/docs/session-continuity-architecture.md).
