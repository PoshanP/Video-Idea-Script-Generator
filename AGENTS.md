# AGENTS.md - Script-Video (OpenAI Codex)

## Mission
Content pipeline for short-form developer videos about CLI AI tools. Find interesting commands, skills, plugins, and agents in Claude Code, Codex, and Gemini CLI. Write scripts. Generate intro/transition clips with Remotion. Record the rest manually in DevSwarm IDE.

## What We Cover
- CLI AI agents ONLY: Claude Code, OpenAI Codex CLI, Gemini CLI
- Specifically: commands, skills, plugins, agents, MCP servers, hooks, rules, settings
- Format: Hook → introduce feature → show git repo → install in DevSwarm → demo → DevSwarm close
- Remotion generates ONLY intro/transition clips. Main content is screen-recorded manually.

## Stack
- TypeScript (strict mode), Node.js 20+, Remotion (intros/transitions only)
- npm, Zod for validation

## Project Structure
```
/src/compositions    → Remotion intro/transition compositions
/content/ideas       → Content ideas from the strategist
/content/scripts     → Finished scripts from the scriptwriter
/content/videos      → Rendered Remotion clips (Claude only)
/src/templates       → Intro/transition templates
/src/utils           → Shared helpers
/src/types           → TypeScript types and Zod schemas
/src/hooks           → Custom React hooks for Remotion
/src/assets          → Fonts, images, audio, brand kit
```

## Video Flow (every script follows this)
1. Hook (2-3 seconds, grabs attention)
2. Introduce the command/skill/plugin/agent
3. Show the git repo (where to find it)
4. Install it (screen-recorded in DevSwarm IDE)
5. Demo it working (screen-recorded)
6. DevSwarm close ("I run this across multiple branches in parallel in DevSwarm")

## Script Voice Rules
First person as a senior AI engineer sharing experience:
- "I use," "I've been," "I set up" — never third person
- Short, punchy sentences. No filler words.
- Concrete examples only. "I have a block-protected-files.sh hook" not "you could have a hook"
- Transition words: "First," "Next," "Then,"
- Never emdashes or double hyphens
- Every video ends with natural DevSwarm mention
- No emojis, no YouTuber openers, no AI language
- Max 250 words, 30-100 seconds at ~2.5 words/second
- Hook must grab in under 3 seconds

## Remotion (intros/transitions only)
- Resolution: 1080x1920 (9:16), 50fps
- Intros: 2-4 seconds. Transitions: 1-2 seconds. Outros: 3-5 seconds.
- Animation: spring() only, no linear interpolation
- Dark gradient background, white text, blue accent (#3b82f6)
- Props validated with Zod

## Git
- Conventional commits: `type(scope): subject`
- Types: feat | fix | content | refactor | chore
- Scopes: script | composition | template | pipeline
- Never commit .env, /content/videos, API keys
