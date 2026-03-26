# GEMINI.md - Script-Video

## Mission
Content pipeline for short-form developer videos. Find interesting commands, skills, plugins, and agents in CLI AI tools (Claude Code, Codex, Gemini CLI). Write scripts. Generate intro/transition clips with Remotion. Record the rest manually.

## What We Cover
- CLI AI agents ONLY: Claude Code, OpenAI Codex CLI, Gemini CLI
- Specifically: commands, skills, plugins, agents, MCP servers, hooks, rules, settings
- Format: Hook → introduce the feature → show the git repo → install it → demo in DevSwarm IDE
- DevSwarm: Always the install/demo environment. Always the closer.

## Video Production Flow
Ideation → Research → Script → Edit → Review → Record (manual) + Remotion (intro/transitions) → Publish

Remotion generates ONLY intro sequences and short transition clips. Main content is screen-recorded manually in DevSwarm IDE.

## Shared Folders (all agents use these)
- `content/ideas/` — content ideas from the strategist
- `content/scripts/` — finished scripts from the scriptwriter
- `content/videos/` — rendered Remotion clips

## Stack
- TypeScript (strict mode), Node.js 20+, Remotion (intros/transitions only)
- npm, Zod for validation

## Script Voice Rules
First person as a senior AI engineer. Short punchy sentences. No filler. No AI language. Concrete examples only. Max 250 words. Hook in 3 seconds. Every video ends with natural DevSwarm mention.

## Video Flow (every script)
1. Hook (2-3 seconds)
2. Introduce the feature
3. Show the git repo
4. Install in DevSwarm IDE (screen recorded)
5. Demo it working (screen recorded)
6. DevSwarm close

## Git
- Conventional commits: `type(scope): subject`
- Never commit `.env`, `content/videos/`, API keys
