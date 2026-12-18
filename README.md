<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png">
  <img alt="João Vitor França — self-hosted infrastructure, ops automation and AI agents" src="assets/banner-light.png" width="100%">
</picture>

I run a small datacenter from home: a Proxmox VE host running a dozen
containerised stacks, and a separate TrueNAS box for storage. It serves my
media, books, mail, DNS and search; hosts a private git server and a
self-hosted job board; and runs an AI agent (Hermes) over Telegram that helps
operate the rest of it. I publish the parts that survive contact with reality.

## What I run

A Proxmox VE host (Xeon, 128 GB RAM, one GPU passed through for Jellyfin
transcoding) with 6 LXCs and 2 VMs, and a TrueNAS box over the LAN for ZFS
snapshots and backups — reachable privately from anywhere over Tailscale.

![Homelab dashboard — the Ember skin on gethomepage](https://raw.githubusercontent.com/Vignoly/homelab-infra/main/docs/dashboard.png)

## Repositories

**[homelab-infra](https://github.com/Vignoly/homelab-infra)** — the declared shape of the lab: 12 Docker
Compose stacks, the gethomepage dashboard with its custom Ember skin, and the operational scripts behind it.
Read it for the architecture, what is actually verified, and the lessons that came out of running it.

**[hermes-skills](https://github.com/Vignoly/hermes-skills)** — four field-tested skills for Hermes Agent:
how the agent turns a run into a rule, keeps a real browser working, asks a small local decision model
before an LLM, and verifies a deal three ways.

## How I work

- **Verify the effect, not the status.** A container saying "Up" proves nothing — a real HTTP answer, or the
  file on disk, does. Every service in the lab is checked against a real reboot.
- **Patch the rule, not the story.** When a run teaches something (a `docker compose restart` doesn't reload
  env; unbounded container logs fill the root filesystem), it goes back into the skill so the next run
  doesn't repeat it.
- **Self-hosted first.** If it can run on hardware I own and be reached privately, it does.
- **Secrets stay out of git.** Each stack keeps its own `.env` on the host; public repos carry variables
  and documentation addresses only.

## Toolbox

Linux (Arch, Debian) · Proxmox VE · Docker Compose · TrueNAS / ZFS · Tailscale · Python · Bash · JavaScript · Git · LLM agents

## Contact

Email: [jvvfranca@gmail.com](mailto:jvvfranca@gmail.com)  
Languages: Portuguese (native) · English (fluent) · Spanish (fluent) · Brazil, UTC−3  
Looking for remote work in technical support, IT operations or AI tooling.
