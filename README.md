# AI Arena

**One question. Multiple AI minds.**

AI Arena is an independent AI comparison workspace by TGG HUB. Submit the same prompt to selected AI providers and compare their responses side by side instead of switching between separate applications.

[Open AI Arena](https://ai-arena-red.vercel.app/) · [Comparison workspace](https://ai-arena-red.vercel.app/arena)

![AI Arena BYOK comparison workspace before connecting providers](https://raw.githubusercontent.com/JJTGG/JJTGG/1a3319bc2ef5a9becc05bbe4abfef544ecc2557a/assets/ai-arena-workspace.jpg)

*Public interface captured December 28, 2026, before connecting providers.*

## Current capabilities and boundaries

| Area | Status |
| --- | --- |
| Bring your own key (BYOK) | OpenAI and Google Gemini adapters implemented |
| Comparison | Provider selection, parallel rounds, conversation history and per-provider errors in the workspace |
| Hosted Arena | Account, eligibility, entitlement, checkout and round-execution code present; live paid access not verified in this review |
| Additional providers | Not promised as available in BYOK; future integration subject to validation |

The BYOK adapters read keys from browser local storage and make requests directly to their respective provider APIs. Browser storage is not a secure vault; use restricted keys where possible, avoid shared devices, and remove keys when finished. Provider charges and data-handling terms still apply. Hosted Arena uses a separate server-side access and payment boundary; do not infer a browser-only privacy model for that path.

## Architecture

```mermaid
flowchart LR
    U[User] --> B[BYOK workspace]
    B --> O[OpenAI adapter]
    B --> G[Google Gemini adapter]
    U --> H[Hosted Arena]
    H --> A[Account and access checks]
    A --> R[Round orchestration]
    R --> P[Hosted provider adapters]
    A --> D[(PostgreSQL)]
    R --> D
```

The hosted path shows source-level architecture, not certification of live payment or provider readiness.

## Repository

- `app/arena/` — browser-based comparison interface.
- `lib/ai/` — BYOK provider adapters, availability, keys and usage.
- `app/hosted/` and `app/api/hosted/` — hosted entry points and API handlers.
- `lib/hosted/` — account, entitlement, payment and round infrastructure.
- `db/` and `better-auth_migrations/` — database and authentication persistence.

Next.js, React, TypeScript, Better Auth, Neon/PostgreSQL and Vercel.

## Development

Install the locked dependencies and run the local Next.js application:

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Use `pnpm lint` and `pnpm build` for code checks. Configure hosted dependencies separately in an isolated development environment; server-side credentials must never be exposed or committed. The public BYOK workspace is the appropriate starting point for comparison.

## Verification and direction

Source review: [main at 8f2dd97](https://github.com/JJTGG/ai-arena/commit/8f2dd975137b4f46ccb25fc8f4af52b955f7096a). No GitHub Actions runs were listed at review time. Provider requests, hosted checkout and production account flows were not exercised in this documentation review.

Future work includes validating hosted access, additional provider integrations, comparison history and evaluation workflows. These are development directions, not release commitments.

## License

All rights reserved. See [LICENSE](./LICENSE). Built by [JJTGG](https://github.com/JJTGG).
