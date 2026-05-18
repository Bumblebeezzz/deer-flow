# AGENTS.md — deer-flow

## Portee

DeerFlow est un repo agentique avec backend LangGraph/FastAPI, frontend Next.js et skills locaux. Le chemin contient des espaces: toujours citer le chemin dans les commandes shell.

## Commandes exactes

Root:

- Verifier les outils requis: `make check`
- Installer backend + frontend: `make install`
- Dev complet: `make dev`
- Dev daemon: `make dev-daemon`
- Stop: `make stop`
- Smoke test local: `make verify`
- Docker dev start: `make docker-start`
- Docker verification: `make docker-verify`

Backend `backend/`:

- Installation: `make install`
- Dev LangGraph: `make dev`
- Gateway FastAPI: `make gateway`
- Tests: `make test`
- Lint: `make lint`
- Format: `make format`
- Equivalent test direct: `PYTHONPATH=. uv run pytest tests/ -v`

Frontend `frontend/`:

- Installation: `pnpm install`
- Dev: `pnpm dev`
- Build: `pnpm build`
- Lint: `pnpm lint`
- Typecheck: `pnpm typecheck`
- Check complet: `pnpm check`
- Preview: `pnpm preview`

Commandes `pnpm` demandees:

- Depuis `frontend/`: `pnpm build`, `pnpm lint`, `pnpm typecheck`.
- `pnpm test` n'est pas defini dans `frontend/package.json`; utiliser `pnpm check` cote frontend et `make test` cote backend.

## Commandes Convex

CLI Convex disponible globalement: `/usr/local/bin/convex`.

- Verification CLI: `convex --version` (version verifiee: `1.39.1`)
- Commande projet active: aucune, car aucun dossier `convex/` n'est detecte dans ce repo.
- Ne pas lancer `convex dev`, `convex deploy`, `convex run` ou `convex codegen` tant qu'un projet Convex n'a pas ete initialise explicitement.
- Ne pas ajouter Convex sans demande explicite.

## Skills custom locaux

Skills custom detectes:

- `/Users/Sekhmet/Documents/PROGRAM/CORTEX/SKILLS TOOLS AGENTS/deer-flow/skills/custom/ui-ux-pro-max/SKILL.md`
- `/Users/Sekhmet/Documents/PROGRAM/CORTEX/SKILLS TOOLS AGENTS/deer-flow/skills/custom/in-depth-research/SKILL.md`
- `/Users/Sekhmet/Documents/PROGRAM/CORTEX/SKILLS TOOLS AGENTS/deer-flow/skills/custom/market-research-agent/SKILL.md`
- `/Users/Sekhmet/Documents/PROGRAM/CORTEX/SKILLS TOOLS AGENTS/deer-flow/skills/custom/deep-research-agent/SKILL.md`
- `/Users/Sekhmet/Documents/PROGRAM/CORTEX/SKILLS TOOLS AGENTS/deer-flow/skills/custom/landing-page-generator/SKILL.md`
- `/Users/Sekhmet/Documents/PROGRAM/CORTEX/SKILLS TOOLS AGENTS/deer-flow/skills/custom/b2b-lead-generation/SKILL.md`
- `/Users/Sekhmet/Documents/PROGRAM/CORTEX/SKILLS TOOLS AGENTS/deer-flow/skills/custom/ai-presentation-maker/SKILL.md`
- `/Users/Sekhmet/Documents/PROGRAM/CORTEX/SKILLS TOOLS AGENTS/deer-flow/skills/custom/mckinsey-research/SKILL.md`
- `/Users/Sekhmet/Documents/PROGRAM/CORTEX/SKILLS TOOLS AGENTS/deer-flow/skills/custom/ai-job-hunter-pro/SKILL.md`
- `/Users/Sekhmet/Documents/PROGRAM/CORTEX/SKILLS TOOLS AGENTS/deer-flow/skills/custom/feishu-webhook/SKILL.md`
- `/Users/Sekhmet/Documents/PROGRAM/CORTEX/SKILLS TOOLS AGENTS/deer-flow/skills/custom/academic-deep-research/SKILL.md`
- `/Users/Sekhmet/Documents/PROGRAM/CORTEX/SKILLS TOOLS AGENTS/deer-flow/skills/custom/presentation-html-generator-skill/SKILL.md`
- `/Users/Sekhmet/Documents/PROGRAM/CORTEX/SKILLS TOOLS AGENTS/deer-flow/skills/custom/html-designer/SKILL.md`
- `/Users/Sekhmet/Documents/PROGRAM/CORTEX/SKILLS TOOLS AGENTS/deer-flow/skills/custom/job-hunter/SKILL.md`
- `/Users/Sekhmet/Documents/PROGRAM/CORTEX/SKILLS TOOLS AGENTS/deer-flow/skills/custom/instagram-poster/SKILL.md`
- `/Users/Sekhmet/Documents/PROGRAM/CORTEX/SKILLS TOOLS AGENTS/deer-flow/skills/custom/app-builder/SKILL.md`

Shared Codex skills:

- `code-structure`: `/Users/Sekhmet/.codex/skills/code-structure/SKILL.md`
- `greploop`: `/Users/Sekhmet/.codex/skills/greploop/SKILL.md`
- `opensrc`: `/Users/Sekhmet/.codex/skills/opensrc/SKILL.md`
- `@autoresearch-cpu_CORTEX`: `/Users/Sekhmet/Documents/PROGRAM/CORTEX/autoresearch-cpu_CORTEX`

## Regles locales

- Ne pas lire `.env`, `.env.local`, `.deer-flow/.better-auth-secret` ou fichiers secrets.
- Backend: garder la logique agent/backend dans `backend/app/` et les tests dans `backend/tests/`.
- Frontend: respecter `frontend/AGENTS.md` pour l'architecture Next.js existante.
- Apres changement significatif, lancer `code-structure`, puis `make test` ou `pnpm check` selon la surface touchee.
