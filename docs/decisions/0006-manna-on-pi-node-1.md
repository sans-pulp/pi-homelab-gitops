# 0006 · Manna runs on `pi-node-1` for now

Status: Accepted by Glo, 23 Dec 2026 · Changes the "Bible app" row of [0004](0004-workload-placement.md)

## Context
0004 put the Bible app (now called Manna) on `joy-pi` after Lab 09, sharing the household app's Postgres. Manna's first version is finished and its data is on Glo's laptop, which has to be awake and has no backup. Joy's Vault is still in dev mode.

## Decision
- Manna runs on `pi-node-1` now, deployed from this repo (`apps/manna.yaml`, `manifests/manna/`).
- It has its own small Postgres 17, so moving it later is one dump and one restore.
- Tailscale Serve is the only way in, on port 8443. Manna's port is open to the Pi itself only, not the LAN.
- Secrets are made by hand until Lab 05. The image is private, so K3s needs a GitHub token that can only read packages.
- The database is copied every night to a second volume on the same drive.

## Consequences
- `pi-node-1` carries about 0.25 GB more than 0004 planned. Measure after Lab 09; Manna is an easy one to move.
- Until Lab 06, a dead drive loses anything not copied to the laptop.
- Manna believes whoever says "I'm Glo" or "I'm Joy", as it did on the laptop. Everyone who can open it is on Glo's tailnet or has this node shared with them.

## Rejected
- Waiting for Labs 05–09: nothing in Manna needs them first.
- An Ingress through Traefik: it would open Manna to the whole LAN, with no password.
- iCloud copies from the laptop: they back up the wrong machine.
