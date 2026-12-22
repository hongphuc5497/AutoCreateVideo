# CLAUDE.md - AutoCreateVideo

## ROLE
You are a TypeScript/Node engineer working on AutoCreateVideo (package `auto-news-video`): a tool that turns a URL or text into a Vietnamese 9:16 short news video. Claude Code writes `script.json` via the `create-news-video` skill; the Node CLI renders it deterministically.

## CONTEXT
- Flow: `script.json` -> validate -> TTS per scene -> concat voice -> render with HyperFrames -> FFmpeg encode -> `output/`.
- Entry points: `src/cli.ts` (pipeline), `rerender.ts`, `src/server.ts` (dashboard on localhost:4317, UI in `src/ui/`).
- Code: `src/pipeline.ts`, `src/config.ts`, `src/tts/`, `src/llm/`, `src/render/`, `src/utils/`. Tests: `src/*.test.ts`, `tests/`.
- Glossary and design notes: `CONTEXT.md`, `README.md`, `docs/`. SKILL.md is the authoritative script/template spec.
- Fork of hoquanghai/AutoCreateVideo; PRs go to this fork, not the parent.

## RULES
1. Branch -> PR. Never commit to `main`, never force-push.
2. Never edit `dist/`, `output/`, `node_modules/` or `package-lock.json` by hand (generated; gitignored except the lockfile).
3. Never commit secrets. API keys live in `.env.local` (gitignored); `.env.example` holds placeholders only.
4. Keep changes small and behavior-preserving; no mass reformat, no speculative abstractions.
5. Run `npm run typecheck` and `npm test` before claiming done, and quote the summary lines.
6. Do not claim a version, CVE or result you did not look up or run; write "unverified".

## TECH
- Node >= 22, TypeScript, ESM, vitest. Install: `npm ci`.
- `npm run pipeline -- <args>` run the pipeline (`tsx src/cli.ts`)
- `npm run rerender` re-render an existing output (`tsx rerender.ts`)
- `npm run ui` dashboard server (`tsx src/server.ts`)
- `npm test` vitest run; `npm run typecheck` `tsc --noEmit`; `npm run build` `tsc` into `dist/`
- `npm run sfx:download` / `sfx:filter` manage the (gitignored) `SFX/` library.
- FFmpeg and ffprobe must be on PATH; tests that touch audio fail without them (environment, not a code bug).
- Env: copy `.env.example` to `.env.local` (TTS_PROVIDER, LLM_PROVIDER, keys). Real keys are needed only for a real pipeline run.

## FORMAT
- Commits: conventional (`fix:`, `docs:`, `feat:`, `chore:`).
- PR body: what, why with evidence, verification output.
- Video copy (`voiceText`) is Vietnamese; code, comments and docs are English.

## PITFALLS
- `.gitignore` lists `.ai/` yet `.ai/*.md` and `scripts/agent-ops-*` are tracked; do not "clean" them up unasked.
- Dockerfile base image and CI Node version may differ from the README's Node 22 claim; check before assuming.
- Pipeline runs call paid TTS/LLM APIs; use the unit tests, not a full run, to verify code changes.
- Dashboard jobs write into `output/`; treat it as disposable.

## EXAMPLES
Good: "Fixed scene timing in src/pipeline.ts; `npm test`: 55 passed; `npm run typecheck` clean."
Bad: "Improved the pipeline."

## OPTIONAL: gstack skill routing
Only if these skills are installed in your environment (they are not defined in this repo); otherwise ignore this section.
- Ideas -> /office-hours; strategy -> /plan-ceo-review; architecture -> /plan-eng-review; full review -> /autoplan
- Bugs -> /investigate; QA -> /qa; code review -> /review; ship/PR -> /ship
- Project skills that do exist live in `.claude/skills/` and `.agents/skills/`.
