# Script-Video

Content pipeline for short-form developer videos about CLI AI tools. Find interesting commands, skills, plugins, and agents in Claude Code, Codex, and Gemini CLI. Write scripts. Generate intro clips with Remotion. Record the rest manually in DevSwarm IDE.

## What This Covers

Commands, skills, plugins, agents, MCP servers, hooks, rules, and settings in:
- **Claude Code**
- **OpenAI Codex CLI**
- **Google Gemini CLI**

Every video follows the same flow: **Hook → Introduce the feature → Show the git repo → Install in DevSwarm IDE → Demo → DevSwarm close**

## Getting Started

```bash
npm install
npm run dev    # Remotion preview server
```

## Folder Structure

```
content/
  ideas/       ← Content ideas from the strategist
  scripts/     ← Finished scripts from the scriptwriter
  videos/      ← Rendered Remotion clips (intros, transitions, outros)

.claude/       ← Claude Code config (agents, skills, rules, settings)
.codex/        ← Codex CLI config (agents, config.toml)
.gemini/       ← Gemini CLI config (agents, settings.json)

src/           ← Remotion source (compositions, templates, hooks, assets)
```

## Agents

Five agents power the pipeline. Each one lives in all three CLI tools using their native format:

| Agent | What It Does |
|---|---|
| **content-strategist** | Researches trending features across GitHub, Reddit, HN, X. Generates 10-15 ranked video ideas per batch. |
| **tiktok-scriptwriter** | Writes scripts with community research baked in. Follows the creator voice and video flow. |
| **script-editor** | Polishes scripts for voice consistency, pacing, word count, and factual accuracy. |
| **script-reviewer** | Final gate. Verifies git repos exist, install commands work, features are real. APPROVED / NEEDS FIXES / REJECT. |
| **remotion-developer** | Builds intro sequences, transition clips, and outro cards. Claude Code only. |

### Where Each Agent Lives

| Agent | Claude Code | Codex CLI | Gemini CLI |
|---|---|---|---|
| content-strategist | `.claude/agents/` (md) | `.codex/agents/` (toml) | `.gemini/agents/` (md) |
| tiktok-scriptwriter | `.claude/agents/` (md) | `.codex/agents/` (toml) | `.gemini/agents/` (md) |
| script-editor | `.claude/agents/` (md) | `.codex/agents/` (toml) | `.gemini/agents/` (md) |
| script-reviewer | `.claude/agents/` (md) | `.codex/agents/` (toml) | `.gemini/agents/` (md) |
| remotion-developer | `.claude/agents/` (md) | — | — |

## Recommended Workflow

Use all three CLI tools together. Each one has strengths. Here's how to get the best output:

### 1. Generate Ideas (Any CLI)

Use the content-strategist agent in whichever CLI you prefer. It researches across Reddit, HN, GitHub, X, YouTube, and TikTok to find features worth covering.

```
# Claude Code
/generate-ideas 10

# Codex CLI
@content-strategist generate 10 video ideas

# Gemini CLI
@content-strategist generate 10 video ideas
```

Ideas save to `content/ideas/`.

### 2. Write the Script (Claude Code)

Use Claude Code with the tiktok-scriptwriter agent. It does the deepest community research and produces the most voice-consistent scripts.

```
/write-script "Claude Code hooks: the feature nobody uses right"
```

Scripts save to `content/scripts/`.

### 3. Edit the Script (Gemini CLI)

Pass the draft to Gemini CLI's script-editor. Gemini's large context window and different perspective catches things Claude misses.

```
@script-editor review content/scripts/2026-03-26-claude-code-hooks.md
```

### 4. Review the Script (Codex CLI)

Final quality gate with Codex CLI's script-reviewer. It verifies every git repo URL, every install command, every feature claim.

```
@script-reviewer verify content/scripts/2026-03-26-claude-code-hooks.md
```

The reviewer outputs APPROVED, NEEDS FIXES, or REJECT with specific issues.

### 5. Render Intro Clip (Claude Code)

Remotion runs only in Claude Code. Render the intro, transitions, and outro card.

```
/render-video 2026-03-26-claude-code-hooks
```

Clips save to `content/videos/`.

### 6. Record the Video (DevSwarm IDE)

Open DevSwarm IDE. Follow the `[SCREEN RECORDING]` instructions in the script. Record the install and demo manually. Stitch with the Remotion clips.

### 7. Publish

```
/publish 2026-03-26-claude-code-hooks
```

Compiles the caption, hashtags, and posting checklist.

## Why Three CLI Tools?

| Step | Tool | Why |
|---|---|---|
| Ideas | Any | All three have web search. Pick your favorite. |
| Write | Claude Code | Best at maintaining the creator voice. Deepest research pipeline. Skills and rules enforce the format. |
| Edit | Gemini CLI | Different model perspective catches blind spots. Large context handles full scripts easily. |
| Review | Codex CLI | Strongest at factual verification. Sandboxed execution can test install commands. |
| Render | Claude Code | Remotion integration lives here. Only tool with the compositions. |

## Skills (Claude Code only)

| Skill | Usage |
|---|---|
| `/generate-ideas [count]` | Batch generate video ideas |
| `/write-script [title]` | Write a full script with research |
| `/render-video [name]` | Render intro/transition/outro clip |
| `/publish [name]` | Prep video for posting |

## Video Format

- **Resolution**: 1080x1920 (9:16 portrait)
- **FPS**: 50
- **Script length**: Max 250 words, 30-100 seconds
- **Remotion clips**: Intros 2-4s, transitions 1-2s, outros 3-5s
- **Main content**: Screen-recorded manually in DevSwarm IDE

## Suggested Tools

| Tool | Purpose |
|---|---|
| **Screen Studio** | Screen recording. Records the DevSwarm IDE install and demo segments. Automatic zoom, smooth cursor, export at 1080x1920. |
| **CapCut** | Video editing. Stitch Remotion clips with screen recordings. Add captions, trim, export for TikTok/Shorts/Reels. |
| **DevSwarm IDE** | Development environment. Where all installs and demos happen. Parallel branches, isolated workspaces. |

### Recording Workflow

1. **Screen Studio** — Record the install and demo in DevSwarm IDE (1080x1920, 50fps)
2. **Remotion** — Render intro, transitions, outro clips via Claude Code
3. **CapCut** — Import Screen Studio recording + Remotion clips. Edit, add captions, export final video.

## Project Config Files

| File | Purpose |
|---|---|
| `CLAUDE.md` | Claude Code project instructions |
| `AGENTS.md` | Codex CLI project instructions |
| `GEMINI.md` | Gemini CLI project instructions |
| `.claude/settings.json` | Claude Code permissions and env |
| `.codex/config.toml` | Codex CLI agent registry and settings |
| `.gemini/settings.json` | Gemini CLI settings (reads all 3 instruction files) |
