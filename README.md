# MuseSquad Quick Start

[![CI](https://github.com/arghhub666/musesquad-quick-start/actions/workflows/ci.yml/badge.svg)](https://github.com/arghhub666/musesquad-quick-start/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![Agensi](https://img.shields.io/badge/Agensi-free_skill-7c3aed)](https://agensi.io/skills/musesquad-quick-start)

A free AI-agent skill that walks you through your first session with
MuseSquad, the free app that keeps
your Muse, Claude, Gemini, Antigravity and Flow accounts signed in side by
side. Each account lives in its own slot, and each slot opens that service's
official website.

**Get it free on Agensi:** https://agensi.io/skills/musesquad-quick-start

The full skill is in this repository: see [SKILL.md](SKILL.md).

## What it does

Six steps, each ending with a simple check so you know it worked before
moving on:

1. Install MuseSquad on Windows 10/11 or Android, including what the
   unsigned-build warning means.
2. Create one slot per account and sign in yourself, inside the slot, on the
   official site.
3. Name slots by job: Lead, Builder, Researcher, Reviewer, Media.
4. Check token figures with Update Tokens and read the Monitor.
5. Send a first broadcast or relay task, paste-and-send in each slot.
6. Export a JSON backup, then set the PIN lock.

Two accounts are enough to start: one Builder, one Reviewer. One account
still works for setup and backup; it just cannot broadcast or relay yet.

## How to use it

Install the skill in an Agensi-connected agent such as Claude Code, Codex,
Cursor, or ChatGPT, then ask something like:

> I just downloaded MuseSquad. I have two Muse accounts. How do I start?

You get the six-step checklist, worked through with your accounts.

## Honest limits

- You sign in yourself, inside each slot. This skill never asks for
  passwords, cookies, or sign-in codes, and it declines them if offered.
- Nothing is sent for you. Broadcast and relay copy your task and open each
  slot in turn. You paste and send.
- Token figures are not live. They refresh when you press Update Tokens.
  Flow runs on credits, checked separately.
- How long setup takes is mostly how long signing in to your accounts
  takes. This skill does not promise a number of minutes.
- The MuseSquad builds are not code-signed yet, so Windows SmartScreen may
  warn on first run. Only install files from the official GitHub Releases
  page.

## Going further

When you want more than a first session, the paid companion skill,
[MuseSquad Multi-Agent Setup & Task Planner](https://agensi.io/skills/musesquad-multi-agent-setup-task-planner),
plans slots by role and token load, splits one big job across agents, and
writes the task text for each slot. The MuseSquad app stays free either way.

MuseSquad is an independent tool and is not affiliated with Anthropic,
Google, or the Muse service.

## What's inside

This repository contains the complete free skill package:

- `SKILL.md`
- `LICENSE` - MIT License
- `.github/workflows/ci.yml` - automated checks that run on every push

The same skill is also listed for free on Agensi: https://agensi.io/skills/musesquad-quick-start

## License

[MIT](LICENSE). Copyright (c) 2026 ARGH.
