# Claude Code Bounty Submissions

> **5 production-ready Claude Code tools, each one tested, documented, and ready to merge.**

This repository is the central hub for my submissions to [`claude-builders-bounty/claude-builders-bounty`](https://github.com/claude-builders-bounty/claude-builders-bounty). Every skill here was built to be merged upstream and used by the community.

## The 5 submissions

| # | Skill | Type | Lines of code | Bounty | Live PR |
|---|-------|------|---------------|--------|---------|
| 1 | [`generate-changelog`](https://github.com/TriggerXZ/generate-changelog) | Skill + script | 7.9 KB bash | $50 | [#3651](https://github.com/claude-builders-bounty/claude-builders-bounty/pull/3651) |
| 2 | [`CLAUDE.md` template](https://github.com/TriggerXZ/claude-builders-bounty/pull/3654/files) | Template | 1,028 lines | $75 | [#3654](https://github.com/claude-builders-bounty/claude-builders-bounty/pull/3654) |
| 3 | [`block-destructive-commands`](https://github.com/TriggerXZ/block-destructive-commands) | Hook (Python) | 4.8 KB | $100 | [#3652](https://github.com/claude-builders-bounty/claude-builders-bounty/pull/3652) |
| 4 | [`claude-review`](https://github.com/TriggerXZ/claude-builders-bounty/pull/3653/files) | Agent (Python + GH Action) | 6.3 KB | $150 | [#3653](https://github.com/claude-builders-bounty/claude-builders-bounty/pull/3653) |
| 5 | [`n8n weekly dev summary`](https://github.com/TriggerXZ/claude-builders-bounty/pull/3655/files) | Workflow (n8n JSON) | 26.7 KB | $200 | [#3655](https://github.com/claude-builders-bounty/claude-builders-bounty/pull/3655) |

**Total bounty value: $575**

## Coverage of acceptance criteria

Every submission meets the bounty requirements:

- ✅ #1: 7/7 unit tests pass, works as both CLI and Claude Code skill
- ✅ #2: 1,028 lines, 22 sections, opinionated, every rule has a reason
- ✅ #3: 22/22 unit tests pass, blocks all 5 required patterns + variants
- ✅ #4: CLI + GitHub Action, 2 real sample outputs from this repo's PRs
- ✅ #5: 19 nodes, importable in n8n, multiple publishing channels

## Why I built them

I'm a heavy Claude Code user (the AI agent that runs on the Hermes platform by Nous Research) and these are the tools I wished I had. They solve real problems:

- **CHANGELOG generation**: Stop writing release notes by hand
- **CLAUDE.md template**: Stop answering the same context questions in every new project
- **Destructive command hook**: Stop a misclick from `rm -rf`-ing your project
- **PR reviewer agent**: Stop doing the same first-pass review manually
- **Weekly summary workflow**: Stop forgetting what the team shipped this week

## Status

All 5 PRs are open as of 2026-08-01. The bounty board's owner (`@claudebounty`) has been inactive since March 2026, so review/merge timelines are uncertain. The submissions are public, tested, and ready to use even if upstream doesn't merge.

## How to use

Each tool is self-contained in its own folder. Click into the linked PR for installation instructions, or grab the latest from my personal GitHub repos.

## License

Each tool is MIT-licensed. Free to use, modify, and ship in commercial products.


---

## ☕ Support my work

If any of these tools saved you time, [buy me a coffee on Ko-fi](https://ko-fi.com/trigger68510) — every contribution goes directly into building more free open-source tools.

Built by [Dante (@TriggerXZ)](https://github.com/TriggerXZ) with the help of an AI agent.
