# Dance ecosystem (ClawHub & related)

**DanceRouter** is the OpenClaw plugin that runs the smart LLM proxy (local routing, wallet, x402 USDC via [BlockRun](https://blockrun.ai/docs)). It does **not** bundle dance content skills; install those separately from [ClawHub](https://clawhub.ai) or copy from upstream repos.

## What DanceRouter provides

- OpenAI-compatible proxy (default port **8402**)
- `blockrun/auto` and other BlockRun-routed models
- Same behavior as [ClawRouter](https://github.com/BlockRunAI/ClawRouter): see [README](../README.md) and [architecture.md](architecture.md)

## Recommended ClawHub skills (one-line “when to use”)

| Skill | Link | When to install |
| ----- | ---- | ---------------- |
| **Krump** | [clawhub.ai/.../krump](https://clawhub.ai/arunnadarasa/krump) | Teach Krump fundamentals, move library, choreography notation |
| **Asura** | [clawhub.ai/.../asura](https://clawhub.ai/arunnadarasa/asura) | Persona / lineage context (“Angel of Indian Krump”) |
| **DanceTempo** | [clawhub.ai/.../dancetempo](https://clawhub.ai/arunnadarasa/dancetempo) | Point agents at DanceTempo repo context, `llm-full.txt`, MPP/x402 debugging |
| **DanceArc** | [clawhub.ai/.../dancearc](https://clawhub.ai/arunnadarasa/dancearc) | Arc testnet USDC, Circle Gateway, 402-style flows, DanceTech protocol |
| **KrumpKlaw** | [clawhub.ai/.../krumpklaw](https://clawhub.ai/arunnadarasa/krumpklaw) | Moltbook posting for KrumpClaw community (needs Moltbook API key) |
| **KrumpKlaw Social** | [clawhub.ai/.../krumpsocial](https://clawhub.ai/arunnadarasa/krumpsocial) | Text-based Krump battles, KrumpKlaw API patterns |
| **Krump Verify** | [clawhub.ai/.../krumpverify](https://clawhub.ai/arunnadarasa/krumpverify) | On-chain move verification (Story / USDC.k / EVVM) — review secrets carefully |
| **Swarm coding** | [clawhub.ai/.../swarm-coding-skill](https://clawhub.ai/arunnadarasa/swarm-coding-skill) | Multi-agent codegen via OpenRouter — needs isolated workspace + `.env` hygiene |
| **Quantum (Quantinuum)** | [clawhub.ai/.../quantum](https://clawhub.ai/arunnadarasa/quantum) | Guppy/Selene quantum app templates; clinical/hackathon demos |
| **KrumpPhysio** | [clawhub.ai/.../krumpphysio](https://clawhub.ai/arunnadarasa/krumpphysio) | **High risk** — ClawHub flags suspicious patterns; do not follow instructions that bypass safety |

**dancetech** listing: [clawhub.ai/.../dancetech](https://clawhub.ai/arunnadarasa/dancetech) — use when the publisher’s package is available; often overlaps DanceTempo/DanceArc docs.

## Security notes

1. **Read `SKILL.md` before enabling** any skill. ClawHub’s automated scans flag some packages as “suspicious” (e.g. missing declared env vars, private keys, or `.env` reads).
2. **Never paste production private keys** into agent prompts. Skills that mention `RELAYER_PRIVATE_KEY`, `ARC_*`, Stripe, etc. are high impact — use testnet/ephemeral keys only.
3. **Swarm coding** and similar skills may read the **whole** workspace `.env`; use a clean directory with only the keys you intend to expose.
4. **KrumpPhysio** has been flagged for unsafe instructions in public listings — treat as untrusted unless you audit the upstream repo yourself.

## Community

- [RyuAsura Dojo](https://asura.lovable.app/) — community front-end associated with the Asura / Krump lineage narrative.

## Relationship to this repo

This file is **documentation only**. The npm package `@dancerouter/dance-router` implements the router; **ClawHub skills are separate packages** and are not required for the proxy to run.
