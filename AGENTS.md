# eve Agent App

This project uses the eve framework: an agent is a directory of files under `agent/`, and eve compiles and runs it.

## Read the docs before writing code

Start with `node_modules/eve/docs/README.md`: it maps each task to the page that covers it. Check `node_modules/eve/docs/API-INDEX.md` when you need an exact `eve/*` subpath or exported symbol instead of inspecting `node_modules/eve/dist/`.

## Sahayak AI Architecture Rules

- Keep eligibility calculations, age/income comparisons, document validation, contradiction detection, dependency resolution, and PII safety checks in deterministic TypeScript modules (not LLM guesswork).
- Every eligibility rule must have a verified official source in `SCHEME_SOURCES.md` and structured JSON metadata.
- Never expose `GOOGLE_GENERATIVE_AI_API_KEY` or raw Aadhaar/bank details in client code or logs.
- Always run `npm run typecheck` and `npm exec -- eve info` after modifying `agent/` files.
