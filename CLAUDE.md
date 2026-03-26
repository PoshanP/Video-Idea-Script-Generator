# CLAUDE.md - Script-Video

## Mission
Content pipeline for short-form developer videos. Find interesting commands, skills, plugins, and agents in CLI AI tools (Claude Code, Codex, Gemini CLI). Write scripts. Generate intro/transition clips with Remotion. Record the rest manually.

## What We Cover
- **CLI AI agents only**: Claude Code, OpenAI Codex CLI, Gemini CLI
- **Specifically**: commands, skills, plugins, agents, MCP servers, hooks, rules, settings
- **Format**: Hook → introduce the feature → show the git repo → install it → demo in DevSwarm IDE
- **DevSwarm**: Always the install/demo environment. Always the closer.

## Video Production Flow
```
Ideation → Research → Script → Edit → Record (manual) + Remotion (intro/transitions) → Publish
```
- Remotion generates ONLY intro sequences and short transition clips
- The main content (showing git repos, installing, demoing) is screen-recorded manually in DevSwarm IDE

## Stack
- **Language**: TypeScript (strict mode)
- **Runtime**: Node.js 20+
- **Video Engine**: Remotion (intros and transitions only)
- **Package Manager**: npm
- **Validation**: Zod schemas

## Project Structure
```
/content
  /scripts         → All script files (every agent reads/writes here)
  /videos          → All Remotion compositions and rendered clips (every agent reads/writes here)

/src
  /compositions    → Remotion source components (intros, transitions, outros)
  /templates       → Reusable layout components
  /utils           → Shared helpers
  /types           → TypeScript types and Zod schemas
  /hooks           → Custom React hooks for Remotion
  /assets          → Fonts, images, audio, brand kit
remotion.config.ts → Remotion configuration
```

### Shared Folders (all agents use these)
- **`content/ideas/`** — Content ideas from the strategist
- **`content/scripts/`** — Finished scripts from the scriptwriter
- **`content/videos/`** — Rendered Remotion clips (intros, transitions, outros)

## Key Commands
```bash
npm run dev           # Remotion preview server
npm run build         # Build compositions
npm run render        # Render intro/transition clip
npx remotion preview  # Preview in browser
npx remotion render   # Render specific composition
```

## Script Format
Every video script follows this flow:
1. **Hook** (2-3 seconds, grabs attention)
2. **Introduce** the command/skill/plugin/agent
3. **Show the git repo** (where to find it)
4. **Install it** (step by step, done in DevSwarm IDE)
5. **Demo it** working
6. **DevSwarm close** ("I run this across multiple branches in parallel in DevSwarm. Try it yourself at devswarm.ai")

## Git Workflow
- Conventional commits: `type(scope): subject`
- Types: feat | fix | content | refactor | chore
- Scopes: script | composition | template | pipeline
- Never commit `.env`, `/content/videos`, API keys

## Environment
- Secrets in `.env.local` (never committed)
- Use `.env.example` as template
