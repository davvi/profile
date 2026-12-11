---
title: "Projects"
draft: false
---

Products I designed, built and run on my own, from the data model to the deployment pipeline, alongside a full-time job.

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

**Scale of the work:** about 65,000 lines across four packages and about 1,100 automated tests, built solo since August 2026.

## Aurelo

**A self-hosted system for handing engineering work to AI agents and reviewing what they do.** [aurelo.arche.am](https://aurelo.arche.am)

I describe a task in a chat, an agent works on it inside an isolated sandbox, and the result comes back as a pull request. Every action that reaches outside the sandbox (a network request, a credential, a git push) waits for my approval, in the app or on my phone. It is my personal harness: I use it every day to automate development on my own projects, including Aurelo itself, and to switch between them without losing context.

**What I built**

- **A sandboxed agent runner.** Each chat is a long-lived Claude Code session in a Docker sandbox with no direct route to the network. All traffic passes through a gateway that checks it against an allow-list.
- **Approvals as a first-class feature.** Agents reach the outside world only through tools that pause for an approval card. Pending approvals survive a server restart.
- **Sleep and resume.** An idle chat is saved as an encrypted snapshot and can wake up later on any runner.
- **A security test suite that plays the attacker.** The tests run the real server and runner against a scripted "hijacked" agent that tries to leak secrets, cross project boundaries and tamper with snapshots.
- **A spec-first backend in Go.** One OpenAPI document with 277 operations generates both the server stubs and the TypeScript client. PostgreSQL holds the data, the job queue and the live-update channel.
- **Deployment that knows about running work.** A rollout waits until active agent runs finish before replacing the server.

**How it was built**

Aurelo is also my answer to the question of how one engineer delivers a large system with AI agents without losing control of it. Each phase starts from a written plan and a backlog. One agent builds the shared base, parallel agents then work in separate git worktrees on separate parts of the code, a merge step regenerates code and runs the tests, and a full quality gate runs before anything reaches the main branch. I decide the architecture, review the plans and approve every release.

**Stack:** Go, PostgreSQL, React, TypeScript, OpenAPI, ConnectRPC, MCP, Docker, Kubernetes (k3s), Keycloak, Infisical, Terraform, AWS, GitHub Actions.

**Scale of the work:** about 280,000 lines of Go and 76,000 lines of TypeScript, of which roughly 83,000 lines are Go tests, across 52 planned phases. Started in November 2026.

## GoChess

**Chess you play over SSH, with a pixel-art board in the terminal.** [gochess.arche.am](https://gochess.arche.am)

Run `ssh gochess.arche.am`, pick a nickname and play: against Stockfish, against a friend with a five-letter room code, or against whoever is waiting in the queue. There is nothing to install and no password, because your SSH key is your account. I built it to see how far a terminal can be pushed as a game interface.

**What I built**

- **A terminal renderer for pixel art.** Every character cell is two square pixels, drawn with half-block characters in 24-bit colour. Pieces are hand-drawn sprites in three sizes and four themes, with sliding move animation and a fallback to Unicode pieces on small or colourless terminals.
- **Accounts without passwords.** The identity is the key the SSH client proves it holds. One account can link up to ten keys with one-time codes, and guests can play without a key.
- **A match server.** Private rooms, a public lobby, a quick-match queue per time control, spectators, server-side clocks, Elo ratings, rematches, and a seat that is held for a minute when a connection drops.
- **Stockfish behind a process pool.** Eight difficulty levels, hints and takebacks, and a post-game review that marks inaccuracies, mistakes and blunders with an evaluation bar.
- **SSH on port 22 next to everything else.** The game runs on my Kubernetes cluster with a public address of its own, so players type no port and the server's admin SSH stays separate.

**Stack:** Go, Bubble Tea, Lip Gloss, Wish (SSH), SQLite, Stockfish, Docker, Kubernetes (k3s), Terraform, GitHub Actions.

**Scale of the work:** about 20,000 lines of Go and 15,000 lines of tests, including an end-to-end test that plays a game between two real SSH clients. Started in December 2026.
