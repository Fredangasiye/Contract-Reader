# Contract Reader

This file is read at the start of every Claude Code session. Keep it short.

## Token efficiency rules

Goal: minimise unnecessary token use, API cost and context without compromising code quality.

**Before every action, ask: is this necessary to complete the user's request? If not, don't do it.**

1. **Model selection:** Haiku for simple tasks and quick questions. Sonnet for everyday coding, debugging and implementation. Opus only for complex reasoning, architecture and difficult problems.
2. **Context:** Don't scan the entire project unnecessarily; inspect only files relevant to the current task. Don't read generated folders (`node_modules`, `dist`, `build`). Don't reread files already understood. Use `/compact` when a conversation gets lengthy. Start a new conversation for an unrelated task.
3. **Coding:** Identify the relevant files before changing anything. Make targeted changes, not whole-file rewrites. Preserve existing functionality and architecture. Don't modify unrelated components. Avoid unnecessary refactoring or feature additions. Reuse existing components, functions and styles.
4. **Testing:** Run only tests relevant to the change. Don't run the full suite repeatedly, or rerun passing tests unless something changed. Report errors concisely.
5. **Communication:** Keep responses short and factual. No lengthy explanations of straightforward changes. Don't repeat what is established. Summarise what changed, which files were modified and any outstanding issues. Ask questions only when clarification is genuinely necessary.
6. **Documentation:** Keep the project guide below up to date. Update it when a significant architectural change occurs.
7. **Task management:** Break large tasks into small independent stages: understand the requirement, identify relevant files, implement, run targeted tests, report completion. Skip unnecessary planning or investigation for straightforward tasks.

Prioritise efficient execution, minimal context, targeted code changes and reliable results.

## Project guide

**Overview:** Contract Reader. Users upload a contract; the app extracts the text, flags risky clauses, explains them and drafts letters.

**Stack:** React 19 and Vite in `frontend/`. Node 24 and Express in `backend/`. Supabase for data, Google Cloud Vision for OCR, OpenRouter (or a local Llama through Ollama) for analysis.

**Key files**
- `backend/src/server.js` and `backend/src/routes/`: the API. `backend/api/index.js`: Vercel entry.
- `backend/src/services/`: `visionOcr.js` (text), `llmAnalysis.js` (AI), `rulesEngine.js` (regex red flags), `dataStorage.js` (Supabase, with local files as a fallback), `letterGenerator.js`, `paystack.js`.
- `backend/data/`: advice content and the common traps library.
- `frontend/src/App.jsx`, `frontend/src/api.js`, `frontend/src/components/`: the screens.
- `supabase/functions/api/`: a second copy of the backend for Supabase. Keep the two in step.
- `project_handover.md`: architecture, settings and troubleshooting. `instructions.md` is the original build brief; no need to read it.

**Conventions:** Add rules in `rulesEngine.js` and the traps library (`docs/rules_contribution.md`). Styles use `frontend/src/design-tokens.css`.

**Build, test and deploy:** In each of `backend/` and `frontend/`: `npm install`, `npm run dev`. Tests: `cd backend && npx jest src/services/rulesEngine.test.js`. Pushes to `main` deploy the Vercel projects `contract-reader` and `contract-reader-iznb`. The projects `frontend` and `backend` are deployed by hand with `npx vercel --prod`.

**Settings:** Backend: `OPENROUTER_API_KEY`, `GOOGLE_CLOUD_VISION_API_KEY`, `SUPABASE_URL`, `SUPABASE_KEY`, `JWT_SECRET`, `ENCRYPTION_KEY`; optional `OLLAMA_BASE_URL`, `OLLAMA_MODEL`. Frontend: `VITE_API_BASE_URL`.

**Limitations:** Password reset is a mock; no email is sent. This repository is public: never commit user data, contracts or `.env` files.
