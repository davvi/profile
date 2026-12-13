---
title: "Projects"
draft: false
---

Products I designed, built and run on my own, from the data model to the deployment pipeline, alongside a full-time job.

{{< project-index >}}

## OpenPlan

**2D floor-plan CAD in the browser, with an AI drafting assistant.** [openplan.am](https://openplan.am)

It started as a tool I needed and could not find, and people now use it daily. Draw millimetre-accurate floor plans without installing anything or creating an account. Walls, doors and windows, trade layers for plumbing, electrical and HVAC, live room areas, automatic dimensions, PDF export and read-only share links.

**What I built**

- **A CAD engine in TypeScript.** Wall joins, openings hosted in walls, rooms derived from the wall graph, snapping, automatic dimensioning and a command-based undo history, rendered as SVG.
- **"Draft with Claude".** An agent that reads the open plan and draws on it through about 25 tools. Every change arrives as a proposal shown on the canvas, and nothing is saved until the user accepts it. An accepted proposal is a single undo step.
- **PDF to plan.** Vector paths are extracted from a PDF, turned into wall, door and window candidates, redrawn by the model, then straightened by a deterministic clean-up pass.
- **Local-first storage.** The browser holds the primary copy; cloud sync is optional and uses versioned writes to detect conflicts.
- **Everything around it.** API, database schema, sign-in, per-user API key storage in a secrets vault, usage metering, landing site, and the pipelines that deploy all of it.

**Stack:** TypeScript, React, Fastify, PostgreSQL, Keycloak, Anthropic API, Kubernetes, Terraform, AWS (S3, CloudFront, SES), GitHub Actions.

## Hospes

**QR menus, ordering and table service for restaurants and cafés.** [hospessystems.com](https://hospessystems.com)

A guest scans a code on the table, reads the menu in their own language and orders from their phone, with nothing to install and no account. The order appears on the kitchen screen, and staff follow it from accepted to served. It is a revival of a proof of concept I wrote years ago, rebuilt from an empty repository as a set of modules that work alone or together. It is live and being prepared for its first pilot venues in Armenia; online payment is the next module.

**What I built**

- **A guest app with no sign-in.** Every QR code carries a permanent token for one table, counter or location. Scanning it opens a short-lived encrypted session bound to that place, so an order always knows where it came from and a code can be moved to another table without reprinting.
- **Ordering in real time.** Orders reach the kitchen and waiter screens over server-sent events, fanned out between API instances through PostgreSQL notifications. Idempotency keys make a retried order harmless, and the staff screens keep working through a dropped connection.
- **Table service.** Shared tabs per table, waiter calls, kitchen stations, printable tickets, and staff-entered reservations on a general booking engine.
- **A merchant panel.** Menu editor with modifiers, images and three languages, QR code printing, roles per location, reports with audited exports, and a help centre.
- **A modular, multi-tenant backend in Go.** Each module owns its tables and is reached only through its interface. Tenancy comes from membership, every change lands in an audit log, and money is stored as integer minor units per currency.
- **Operations.** Deployed to my Kubernetes cluster from the main branch by a self-hosted runner, with error tracking, alert rules and a rehearsed database restore.

**How it was built**

Like Aurelo, it was built with AI agents under my direction: I wrote the plans and took the product and architecture decisions, and the work ran as waves of parallel agents, each wave followed by an integration step and an independent security review before anything reached the main branch.

**Stack:** Go, PostgreSQL, React, TypeScript, Ant Design, OpenAPI, Keycloak, Kubernetes (k3s), Terraform, AWS (S3, CloudFront, SES), GitHub Actions, Playwright.

## Aurelo

**A self-hosted system for handing engineering work to AI agents and reviewing what they do.** [aurelo.arche.am](https://aurelo.arche.am)

I describe a task in a chat, an agent works on it inside an isolated sandbox, and the result comes back as a pull request. Every action that reaches outside the sandbox (a network request, a credential, a git push) waits for my approval, in the app or on my phone. It is my personal harness: I use it every day to automate development on my own projects, including Aurelo itself, and to switch between them without losing context.

**What I built**

- **A sandboxed agent runner.** Each chat is a long-lived Claude Code session in a Docker sandbox with no direct route to the network. All traffic passes through a gateway that checks it against an allow-list.
- **Approvals as a first-class feature.** Agents reach the outside world only through tools that pause for an approval card. Pending approvals survive a server restart.
- **Sleep and resume.** An idle chat is saved as an encrypted snapshot and can wake up later on any runner.
- **A security test suite that plays the attacker.** The tests run the real server and runner against a scripted "hijacked" agent that tries to leak secrets, cross project boundaries and tamper with snapshots.
- **A spec-first backend in Go.** One OpenAPI document generates both the server stubs and the TypeScript client. PostgreSQL holds the data, the job queue and the live-update channel.
- **Deployment that knows about running work.** A rollout waits until active agent runs finish before replacing the server.

**How it was built**

Aurelo is also my answer to the question of how one engineer delivers a large system with AI agents without losing control of it. Each phase starts from a written plan and a backlog. One agent builds the shared base, parallel agents then work in separate git worktrees on separate parts of the code, a merge step regenerates code and runs the tests, and a full quality gate runs before anything reaches the main branch. I decide the architecture, review the plans and approve every release.

**Stack:** Go, PostgreSQL, React, TypeScript, OpenAPI, ConnectRPC, MCP, Docker, Kubernetes (k3s), Keycloak, Infisical, Terraform, AWS, GitHub Actions.

## GoChess

**Chess you play over SSH, with a pixel-art board in the terminal.** [gochess.arche.am](https://gochess.arche.am)

Run `ssh gochess.arche.am`, pick a nickname and play: against Stockfish, against a friend with a five-letter room code, or against whoever is waiting in the queue. There is nothing to install and no password, because your SSH key is your account. I built it to see how far a terminal can be pushed as a game interface.

**What I built**

- **A terminal renderer for pixel art.** Every character cell is two square pixels, drawn with half-block characters in 24-bit colour. Pieces are hand-drawn sprites in three sizes and four themes, with sliding move animation and a fallback to Unicode pieces on small or colourless terminals.
- **Accounts without passwords.** The identity is the key the SSH client proves it holds. One account can link up to ten keys with one-time codes, and guests can play without a key.
- **A match server.** Private rooms, a public lobby, a quick-match queue per time control, spectators, server-side clocks, Elo ratings, rematches, and a seat that is held for a minute when a connection drops.
- **Tested end to end.** The suite includes a test that plays a whole game between two real SSH clients.
- **Stockfish behind a process pool.** Eight difficulty levels, hints and takebacks, and a post-game review that marks inaccuracies, mistakes and blunders with an evaluation bar.
- **SSH on port 22 next to everything else.** The game runs on my Kubernetes cluster with a public address of its own, so players type no port and the server's admin SSH stays separate.

**Stack:** Go, Bubble Tea, Lip Gloss, Wish (SSH), SQLite, Stockfish, Docker, Kubernetes (k3s), Terraform, GitHub Actions.
