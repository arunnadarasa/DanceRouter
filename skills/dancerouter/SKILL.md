---
name: dancerouter
description: DanceRouter — smart LLM router for dance & choreography agents. Routes each request to a capable model via BlockRun; install ClawHub dance skills separately.
homepage: https://github.com/arunnadarasa/DanceRouter
metadata: { "openclaw": { "emoji": "💃", "requires": { "config": ["models.providers.blockrun"] } } }
---

# DanceRouter

[DanceRouter](https://github.com/arunnadarasa/DanceRouter) is a fork of [ClawRouter](https://github.com/BlockRunAI/ClawRouter) for the **dance industry**: choreography, teaching, battles, and protocol work. It keeps the same stack—local smart routing, wallet-based x402 USDC payments, and OpenAI-compatible proxy on port **8402**.

## Install

```bash
openclaw plugins install @dancerouter/dance-router
```

## Setup

```bash
openclaw models set blockrun/auto
```

## Dance ecosystem

For Krump teaching, battles, DanceTech/Tempo, and related skills, see **[docs/dance-ecosystem.md](../../docs/dance-ecosystem.md)** in this repository (ClawHub listings are installed separately).

## How routing works

Same tiered routing as upstream ClawRouter (SIMPLE / MEDIUM / COMPLEX / REASONING). See the main [README](../../README.md) and [docs/architecture.md](../../docs/architecture.md).

## Example log line

```
[DanceRouter] google/gemini-2.5-flash (SIMPLE, rules, confidence=0.92)
```
