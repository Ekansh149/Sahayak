# Sahayak AI — Project Status

Last Updated: 2026-12-13

## Completed Tasks
- Verified local runtime: Node.js `v26.15.0`, npm `11.21.3`.
- Inspected `eve@1.11.0` CLI (`eve --help`, `eve init --help`).
- Initialized Vercel `eve` (`^1.11.0`) in `d:\sahayak Ai` with `ai` (`^7.0.172`), `@ai-sdk/google` (`^4.0.139`), `@vercel/connect` (`2.9.2`), `zod` (`4.6.7`), `typescript` (`^7.0.2`), and `@types/node` (`^26.6.12`).
- Read local `node_modules/eve/docs/` (`README.md`, `API-INDEX.md`, `getting-started.mdx`, `agent-config.md`, `instructions.mdx`, `tools/index.mdx`, `skills.mdx`, `evals/index.mdx`, `reference/cli/index.md`, `reference/agent-files.md`, `guides/client/index.mdx`).
- Configured `agent/agent.ts` to use `@ai-sdk/google` (`google("gemini-2.5-flash")`) with `modelContextWindowTokens: 1_048_576`.
- Configured `.gitignore`, `.env.example`, `tsconfig.json`, `AGENTS.md`, `PROJECT_STATUS.md`, and `SCHEME_SOURCES.md`.

## Pending Tasks
- Set `GOOGLE_GENERATIVE_AI_API_KEY` in `.env.local` to run live Gemini completions.
- **Milestone 1 (Next)**: Research & verify UP Nirashrit Mahila Pension (Widow Pension), create synthetic `savitri-demo.json`, implement deterministic `eligibility-engine.ts` + Eve tools (`find_schemes`, `evaluate_eligibility`), and verify end-to-end assessment for Savitri Devi.
- Expand verified UP schemes (Old Age Pension, UP Scholarship, PMAY-Gramin, Ayushman Bharat PM-JAY).
- Implement document intelligence & mismatch/safety validator.
- Implement dependency-aware action planner & PDFKit report generator.
- Build mobile-first Hindi/English Next.js frontend.
- Implement all 10 required evaluation & safety tests.

## Known Issues / Limitations
- `npx eve init .` on a fresh folder directly under a Windows drive root (`D:\sahayak Ai`) fails inside `eve@1.11.0` (`EPERM: operation not permitted, mkdir 'D:\'`); worked around cleanly by creating `package.json` first so `eve init .` runs the existing-project path.
- `GOOGLE_GENERATIVE_AI_API_KEY` is not yet configured in `.env.local` or the shell environment; live Gemini turn execution awaits the API key.

## Environment Requirements
- Node.js `>= 24` (verified on `v26.15.0`)
- npm (`11.21.3`)
- `GOOGLE_GENERATIVE_AI_API_KEY` in `.env.local` (never committed)

## Current Architecture
- **Root Agent (`agent/`)**: Single Eve supervisor (`agent/agent.ts`, `agent/instructions.md`, `agent/channels/eve.ts`) backed by `@ai-sdk/google` (`gemini-2.5-flash`).
- **Frontend / Deterministic Core / Scheme KB**: Pending Phase 2+.

## Next Recommended Actions
1. Add your `GOOGLE_GENERATIVE_AI_API_KEY` to `.env.local` and verify a live Gemini chat turn via `npm run dev` (`eve dev`).
2. Approve starting Milestone 1: UP Nirashrit Mahila Pension (Widow Pension) verified scheme data + deterministic eligibility engine + Savitri Devi vertical slice.
