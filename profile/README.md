**Repository maintenance and security, made accessible for small developers.**

Large organizations have teams for locked dependencies, guarded automation and signed releases. These projects package the same practices so that a solo maintainer can adopt them, including the infrastructure to run them at home.

## Workflows you can trust

| Project | What it does |
| --- | --- |
| [Actions Lock Bot](https://lock.actions.fyi) | GitHub App that keeps `.github/workflows/actions.lock` correct on every pull request, without a workflow in the repository. [Install](https://github.com/apps/actions-lock) · [Source](https://github.com/actions-fyi/actions-lock-app) |
| [actions-lock-ts](https://github.com/actions-fyi/actions-lock-ts) | TypeScript library that reads, checks and writes Actions lockfiles. Runs in Cloudflare Workers. |

## Releases

| Project | What it does |
| --- | --- |
| [bao-gpg-plugin](https://github.com/actions-fyi/bao-gpg-plugin) | OpenBao plugin that signs with GPG keys that never leave the vault, so no private key sits in GitHub secrets. |
| [tuplip](https://github.com/actions-fyi/tuplip) | Deterministic dependency management for Docker images: generates, applies and pushes every tag an image should have, and finds the matching tag of the images it builds on. |

## Running it yourself

A home lab is a realistic backend for a maintainer: self-hosted runners, local models, a signing service.

| Project | What it does |
| --- | --- |
| [hvmc](https://github.com/actions-fyi/hvmc) | Hands out RAM on a Hyper-V host as memory leases for Kubernetes workloads. Under construction. |
| [tunsel](https://github.com/actions-fyi/tunsel) | Health-aware selection between VPN tunnels on a Linux router. Experimental. |

## How we run our own repositories

[.github](https://github.com/actions-fyi/.github), [shared-workflows](https://github.com/actions-fyi/shared-workflows) and [ruleset-workflows](https://github.com/actions-fyi/ruleset-workflows) are our own setup, not products. Read them for ideas, then build your own: every organization should own its templates and rulesets.

---

[Imprint](https://imprint.actions.fyi)
