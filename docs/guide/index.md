# Guide Overview

*From vibe coding to agentic engineering -- practice makes Claude perfect.*

This guide is a community-driven reference for Claude Code configuration, demonstrating patterns for skills, subagents, hooks, and commands.

## What You Will Learn

Whether you are just getting started or looking to optimize your workflow, this guide covers everything from initial setup to advanced orchestration patterns.

- **[Day 0 -- Setup](./day0)** -- Install Claude Code and authenticate on your machine
- **[Day 1 -- First Conversation](./day1)** -- Three levels of using Claude Code: prompting, agents, and skills
- **[macOS Setup](./mac)** -- macOS-specific installation steps
- **[Windows Setup](./windows)** -- Windows-specific installation steps
- **[Linux Setup](./linux)** -- Linux-specific installation steps

## Core Concepts

Claude Code is built around a set of composable primitives. Understanding these concepts is the key to getting the most out of it.

| Concept | Location | Description |
|---------|----------|-------------|
| **Subagents** | `.claude/agents/<name>.md` | Autonomous actor in a fresh isolated context with custom tools, permissions, model, memory, and persistent identity |
| **Commands** | `.claude/commands/<name>.md` | Knowledge injected into existing context -- simple user-invoked prompt templates for workflow orchestration |
| **Skills** | `.claude/skills/<name>/SKILL.md` | Knowledge injected into existing context -- configurable, preloadable, auto-discoverable, with context forking and progressive disclosure |
| **Workflows** | `.claude/commands/` | Orchestrated multi-step patterns combining commands, agents, and skills |
| **Hooks** | `.claude/hooks/` | User-defined handlers (scripts, HTTP, prompts, agents) that run outside the agentic loop on specific events |
| **MCP Servers** | `.claude/settings.json`, `.mcp.json` | Model Context Protocol connections to external tools, databases, and APIs |
| **Plugins** | distributable packages | Bundles of skills, subagents, hooks, MCP servers, and LSP servers · [Marketplaces](https://code.claude.com/docs/en/plugins/anthropic-marketplaces) · [Create Marketplaces](https://code.claude.com/docs/en/plugins/create-marketplace) · [Mods](https://code.claude.com/docs/en/plugins/mods/overview) |
| **Settings** | `.claude/settings.json` | Hierarchical configuration system for permissions, model config, output styles, sandboxing, keybindings, auto mode config, and more |
| **Status Line** | `.claude/settings.json` | Customizable status bar showing context usage, model, cost, and session info |
| **Memory** | `CLAUDE.md`, `AGENTS.md`, `.claude/rules/`, `~/.claude/rules/`, `~/.claude/projects/<project>/memory/` | Persistent context via CLAUDE.md files, `@path` imports, rules, and [auto memory](/reports/agent-memory) |
| **Checkpointing** | automatic (file-edit tracking) | Automatic tracking of file edits with rewind (`Esc Esc` or `/rewind`) and targeted summarization |
| **[Sessions](https://code.claude.com/docs/en/sessions)** | `--resume`, `--continue`, `/resume`, `/branch` | Resume, continue, and branch previous conversations |
| **[Context Window](https://code.claude.com/docs/en/context-window)** | `/compact`, `/clear`, `/context` | Inspect and manage what is in Claude's context |
| **CLI Startup Flags** | `claude [flags]` | Command-line flags, subcommands, and [environment variables](https://code.claude.com/docs/en/env-vars) for launching Claude Code |
| **[Prompt Library](https://code.claude.com/docs/en/prompt-library)** | -- | Official library of example prompts from the Claude Code docs |

::: tip Legend
**A** = Agents, **C** = Commands, **S** = Skills. These three primitives compose together to form orchestration workflows.
:::

## Hot Features

These are some of the most notable and recently shipped features in Claude Code (*beta* marks research previews):

| Feature | Where | Notes |
|---------|-------|-------|
| [Ultrareview](https://code.claude.com/docs/en/ultrareview) *beta* | `/code-review ultra`, `claude ultrareview [target]` | Deep multi-agent code review in the cloud · [Tasks tracking](https://code.claude.com/docs/en/ultrareview#track-a-running-review) |
| [Eval Builder](https://code.claude.com/docs/en/eval-builder) *beta* | `/eval-builder` | Test and tune code review against your repo's history |
| [Devcontainers](https://code.claude.com/docs/en/devcontainer) | `.devcontainer/` | Run Claude Code inside a development container |
| [Channels](https://code.claude.com/docs/en/channels) *beta* | `--channels`, plugin-based | Push events from Telegram, Discord, or webhooks into a running session · [Reference](https://code.claude.com/docs/en/channels-reference) |
| [No Flicker Mode](https://code.claude.com/docs/en/fullscreen) *beta* | `/tui fullscreen`, `CLAUDE_CODE_NO_FLICKER=1` | Flicker-free alt-screen rendering with mouse support |
| [Auto Mode](https://code.claude.com/docs/en/permission-modes#eliminate-permission-prompts-with-auto-mode) | `--permission-mode auto`, `Shift+Tab` | Background safety classifier replaces manual permission prompts · [Blog](https://claude.com/blog/auto-mode) |
| [Power-ups](/best-practices/power-ups) | `/powerup` | Interactive lessons teaching Claude Code features with animated demos |
| [Fast Mode](https://code.claude.com/docs/en/fast-mode) *beta* | `/fast`, `"fastMode": true` | Faster model output |
| [Advisor](https://code.claude.com/docs/en/advisor) *beta* | `/advisor`, `advisorModel`, `--advisor` | Consults a second model for guidance at key moments · [Blog](https://claude.com/blog/the-advisor-strategy) |
| [Code Mode](https://code.claude.com/docs/en/code-mode) *beta* | `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` | Experimental |
| [Computer Use](https://code.claude.com/docs/en/computer-use) *beta* | `computer-use` MCP server | Let Claude control your screen -- open apps, click, type, and screenshot · [Desktop](https://code.claude.com/docs/en/desktop#let-claude-use-your-computer) |
| [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) | `npm` / `pip` package | Build your own agents on Claude Code's harness · [Quickstart](https://code.claude.com/docs/en/agent-sdk/quickstart) · [Examples](https://github.com/anthropics/claude-agent-sdk-demos) |
| [Ralph Wiggum Loop](https://github.com/anthropics/claude-code/tree/main/plugins/ralph-wiggum) | plugin | Autonomous development loop for long-running tasks · [Implementation](https://github.com/shanraisshan/ralph-wiggum-self-evolving-loop) |
| [Chrome](https://code.claude.com/docs/en/chrome) | `--chrome`, extension | Browser automation via Claude in Chrome · [Comparison](/reports/chrome-vs-devtools-mcp) |
| [Claude Code Web](https://code.claude.com/docs/en/claude-code-on-the-web) *beta* | `claude.ai/code` | Run tasks on cloud infrastructure · [Routines](https://code.claude.com/docs/en/routines) |
| [Projects](https://code.claude.com/docs/en/claude-projects) *beta* | `claude.ai/code`, Desktop app | |
| [Share Sessions](https://code.claude.com/docs/en/share-sessions) | cloud / Remote Control sessions | |
| [Artifacts](https://code.claude.com/docs/en/artifacts) | `/share`, `Artifact` tool | |
| [Slack](https://code.claude.com/docs/en/slack) | `@Claude` in Slack | Mention Claude in team chat with a coding task · [Claude Tag](https://code.claude.com/docs/en/claude-tag) |
| [Code Review](https://code.claude.com/docs/en/code-review) | GitHub App (managed) | Multi-agent PR analysis · [Blog](https://claude.com/blog/code-review) · [Local /code-review](https://code.claude.com/docs/en/code-review-local) · [Claude Ship](https://code.claude.com/docs/en/claude-ship) · [PR Steward](https://code.claude.com/docs/en/pr-steward) · [Approvals](https://code.claude.com/docs/en/approvals) · [/ship](https://code.claude.com/docs/en/ship-command) |
| [GitHub Actions](https://code.claude.com/docs/en/github-actions) | `.github/workflows/` | Automate PR reviews, issue triage, and code generation in CI/CD · [GitLab CI/CD](https://code.claude.com/docs/en/gitlab-ci-cd) |
| [Remote Control](https://code.claude.com/docs/en/remote-control) | `/remote-control`, `/rc` | Continue local sessions from any device · [Headless Mode](https://code.claude.com/docs/en/headless) |
| [Deep Links](https://code.claude.com/docs/en/deep-links) | `claude-cli://open?repo=…&q=…` | Open Claude Code from a link |
| [Dynamic Workflows](https://code.claude.com/docs/en/workflows) | `/workflows`, `ultracode` keyword, `/effort ultracode`, `.claude/workflows/` | [Deep Research](https://code.claude.com/docs/en/workflows#run-a-bundled-workflow) |
| [Agent Teams](https://code.claude.com/docs/en/agent-teams) *beta* | built-in (env var) | Multiple agents working in parallel with shared task coordination · [Implementation](/implementation/agent-teams) |
| [Agent View](https://code.claude.com/docs/en/agent-view) *beta* | `claude agents`, `--bg`, `/bg` | |
| [Cross-Session Messaging](https://code.claude.com/docs/en/cross-session-messaging) | `SendMessage`, `ListAgents`, `/list-agents` | Message subagents, teammates, and other Claude Code sessions |
| [Scheduled Tasks](https://code.claude.com/docs/en/scheduled-tasks) | `/loop`, `/schedule`, cron tools | Recurring prompts locally or in the cloud · [Implementation](/implementation/scheduled-tasks) · [Desktop scheduled tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks) |
| [Routines](https://code.claude.com/docs/en/routines) *beta* | `claude.ai/code/routines`, `/schedule` | [Desktop Tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks) |
| [Tasks](/reports/global-vs-project-settings) | `/tasks`, `~/.claude/tasks/` | View and manage background work · [Ultrareview tracking](https://code.claude.com/docs/en/ultrareview#track-a-running-review) |
| [Goal](https://code.claude.com/docs/en/goal) | `/goal <condition>`, `/goal clear` | Claude keeps working across turns until the condition is met · [Implementation](/implementation/goal) |
| [Voice Dictation](https://code.claude.com/docs/en/voice-dictation) | `/voice` | Push-to-talk speech input |
| [Bundled Skills](https://code.claude.com/docs/en/skills#bundled-skills) | `/code-review`, `/batch` | Built-in skills for code quality and bulk operations |
| [Git Worktrees](https://code.claude.com/docs/en/worktrees) | `--worktree` / `-w`, `.worktreeinclude`, `isolation: "worktree"` | Isolated git branches for parallel development |

## Orchestration Pattern

The core architectural pattern in Claude Code is **Command --> Agent --> Skill**:

1. A **Command** serves as the entry point (user types a slash command)
2. The command invokes an **Agent** (subagent) to perform the work
3. The agent uses **Skills** (preloaded or invoked) for specialized tasks

This pattern provides clean separation of concerns: commands handle user interaction, agents manage execution context, and skills encapsulate domain knowledge.

::: info Example: Weather Orchestrator
The repository includes a working example of this pattern:
- `/weather-orchestrator` command asks for C/F preference, invokes the weather agent, then invokes the SVG skill
- `weather-agent` fetches temperature data using its preloaded `weather-fetcher` skill
- `weather-svg-creator` skill creates an SVG weather card from the data

Try it: run `claude` then type `/weather-orchestrator`
:::

## Development Workflows

All major workflows converge on the same architectural pattern: **Research --> Plan --> Execute --> Review --> Ship**.

The community has produced several notable workflow frameworks (↻ marks a sub-loop -- a step that repeats inside a parent step, e.g. per task or until a verify condition passes):

| Workflow | ★ | Flow | Agents | Commands | Skills |
|----------|---|------|--------|----------|--------|
| [Matt Pocock Skills](https://github.com/mattpocock/skills) | 351k | `grill-me` → `grill-with-docs` → `to-spec` → `to-tickets` → ↻ `tdd` → ↻ `implement` → ↻ `code-review` → `pr` → `improve-codebase-architecture` | 0 | 0 | 40 |
| [Superpowers](https://github.com/obra/superpowers) | 340k | `brainstorming` → `writing-plans` → `using-git-worktrees` → `subagent-driven-development` → ↻ `test-driven-development` → ↻ `requesting-code-review` → ↻ `receiving-code-review` → `finishing-a-development-branch` | 0 | 0 | 15 |
| [Everything Claude Code](https://github.com/affaan-m/everything-claude-code) | 324k | `plan` → ↻ `test` → ↻ `implement` → ↻ `review` → ↻ `verify` → ↻ `remember` → `improve` | 75 | 99 | 328 |
| [Spec Kit](https://github.com/github/spec-kit) | 156k | `/speckit.constitution` → `/speckit.specify` → `/speckit.plan` → `/speckit.tasks` → ↻ `/speckit.implement` → ↻ `/speckit.converge` | 0 | 9 | 0 |
| [gstack](https://github.com/garrytan/gstack) | 145k | `/office-hours` → `/autoplan` → `/review` → `/qa` → `/gstack-ship` → `/land-and-deploy` → `/retro` | 0 | 0 | 67 |
| [agent-skills](https://github.com/addyosmani/agent-skills) | 99.7k | `/spec` → `/plan` → `/build` → `/test` → `/review` → `/ship` | 3 | 7 | 21 |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) | 77k | `openspec-explore` → `openspec-propose` → `openspec-apply-change` → ↻ `openspec-verify-change` → `openspec-archive-change` | 0 | 0 | 17 |
| [Get Shit Done](https://github.com/gsd-build/get-shit-done) | 64.1k | `/gsd-new-project` → `/gsd-new-milestone` → `/gsd-spec-phase` → `/gsd-plan-phase` → ↻ `/gsd-execute-phase` → ↻ `/gsd-verify-work` → `/gsd-complete-milestone` → `/gsd-ship` | 33 | 85 | 0 |
| [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) | 57.0k | `bmad-brainstorming` → `bmad-facilitate` → `bmad-build` → ↻ `bmad-code-review` → ↻ `bmad-qa-generate-e2e-tests` → `bmad-retrospective` | 11 | 0 | 32 |
| [oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41.4k | `omc-setup` → `ralplan` → `team-exec` → ↻ `executor` → ↻ `critic` → ↻ `code-reviewer` → `team-verify` → ↻ `team-fix` → `autopilot` | 19 | 21 | 85 |
| [Compound Engineering](https://github.com/EveryInc/compound-engineering-plugin) | 26.5k | `/ce-brainstorm` → `/ce-plan` → `/ce-work` → ↻ `/ce-simplify-code` → ↻ `/ce-code-review` → ↻ `/ce-commit` → `/ce-compound` | 0 | 1 | 40 |
| [HumanLayer](https://github.com/humanlayer/humanlayer) | 13.1k | `grind-research` → `grind-design-discussion` → `codebase-design` → ↻ `subagent-orchestrator` → ↻ `test-it-locally` → `bump-version` | 0 | 0 | 29 |

See the [Development Workflows changelog](/changelog/development-workflows) for how these numbers are tracked.

### Other Notable Workflows

- **[RPI (Research-Plan-Implement)](/workflows/rpi)** -- Structured phased approach
- **[Ralph Wiggum Loop](https://www.youtube.com/watch?v=eAtvoGlpeRU)** -- Autonomous development loop for long-running tasks ([implementation](https://github.com/shanraisshan/ralph-wiggum-self-evolving-loop))
- **[Andrej Karpathy's Workflow](https://x.com/karpathy/status/2015883857489522876)** -- AutoResearch approach
- **[Peter Steinberger's Workflow](https://youtu.be/8lF7HmQ_RgY?t=2582)** -- OpenClaw development approach
- **Boris Cherny's Workflow** -- Tips from the creator of Claude Code: [13 Tips](/tips/boris-13-tips-jan-26) · [10 Tips](/tips/boris-10-tips-feb-26) · [12 Tips](/tips/boris-12-tips-feb-26) · [2 Tips](/tips/boris-2-tips-mar-25-26) · [15 Tips](/tips/boris-15-tips-mar-26) · [6 Tips](/tips/boris-6-tips-apr-16-26)
- **Thariq's Workflow (Anthropic)** -- [Skills](/tips/thariq-tips-mar-26) · [Session Management](/tips/thariq-tips-apr-16-26)

## Cross-Model Workflows

Use Claude Code together with other models -- Codex, Gemini, GPT, Kimi, DeepSeek, local -- via three mechanisms:

- **Plugin** -- another model's CLI runs inside Claude Code (slash commands like `/codex:review`)
- **MCP** -- Claude Code calls another model as a tool through Model Context Protocol
- **Router** -- Claude Code's API endpoint is swapped to a different provider

Methodology: [Cross-Model (Claude Code + Codex) Workflow](/workflows/cross-model) -- manual two-terminal flow with Plan in Claude, QA-Review in Codex.

| Name | ★ | Type | Bridges to | What it does |
|------|---|------|------------|--------------|
| [musistudio/claude-code-router](https://github.com/musistudio/claude-code-router) | 34k | Router | OpenRouter, DeepSeek, Ollama, Gemini, Kimi, Qwen, Groq, +more | Routes Claude Code's API to any compatible provider, with per-task model selection |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 32k | Router | Gemini CLI, Codex, Claude Code, Antigravity | Wraps each CLI as an OpenAI/Gemini/Claude/Codex-compatible API service |
| [openai/codex-plugin-cc](https://github.com/openai/codex-plugin-cc) | 18k | Plugin | Codex / GPT-5 | Official OpenAI plugin: `/codex:review`, `/codex:adversarial-review`, `/codex:rescue` inside Claude Code |
| [BeehiveInnovations/pal-mcp-server](https://github.com/BeehiveInnovations/pal-mcp-server) | 12k | MCP | Gemini, OpenAI, Azure, Grok, Ollama, OpenRouter (50+ models) | Multi-model MCP server (formerly `zen-mcp-server`) -- call other models as Claude tools |

Tracked in the [Cross-Model Workflows changelog](/changelog/cross-model-workflows).

## Skill Collections

Repos primarily known as curated libraries of `SKILL.md` files (distinct from the full workflow methodologies above), sorted by stars:

| Name | ★ | Skills |
|------|---|--------|
| [mattpocock/skills](https://github.com/mattpocock/skills) | 351k | 27 |
| [anthropics/skills](https://github.com/anthropics/skills) | 209k | 19 |
| [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) | 67k | 8 |
| [scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 61k | 177 |
| [wshobson/agents](https://github.com/wshobson/agents) | 44k | 186 |
| [awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | 38k | 1,497+ (curated list) |
| [impeccable](https://github.com/pbakaus/impeccable) | 27k | 1 (with 7 design domain references) |
| [agent-skills](https://github.com/addyosmani/agent-skills) | 27k | 21 |
| [claude-skills](https://github.com/alirezarezvani/claude-skills) | 15k | 246 (across 9 domains) |
| [shanraisshan/draw-json-architecture-skill](https://github.com/shanraisshan/draw-json-architecture-skill) | 3 | 1 |

Tracked in the [Skill Collections changelog](/changelog/skill-collections).

## Agent Collections

Repos primarily known as curated libraries of subagent definitions (`.claude/agents/*.md`), sorted by stars:

| Name | ★ | Agents |
|------|---|--------|
| [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) | 174k | 283 |
| [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) | 27k | 170 (curated list) |

Tracked in the [Agent Collections changelog](/changelog/agent-collections).

## Latest Resources

**Tips**

- [6 Tips for Getting More Out of Opus 4.7 (Boris) -- 16 Apr 2026](/tips/boris-6-tips-apr-16-26)
- [Session Management & 1M Context (Thariq) -- 16 Apr 2026](/tips/thariq-tips-apr-16-26)
- [Spinner Verbs & Tips extracted from the Claude Code CLI binary](/reports/spinner-verbs-and-tips)

**Videos / Podcasts**

- [From Vibe Coding to Agentic Engineering (Andrej Karpathy) -- 02 May 2026, AI Engineer](/videos/karpathy-ai-engineer)
- [Full Walkthrough: Workflow for AI Coding (Matt Pocock) -- 24 Apr 2026](/videos/matt-pocock)

**Reports**

- [Why Harness is Important](/reports/why-harness-is-important)
- [Spinner Verbs & Tips](/reports/spinner-verbs-and-tips)

## How to Use This Guide

Get the maximum out of this guide by following these steps:

1. **Read this guide as a course, not as a workflow or skill.** It's reference material first; you'll run things later.
2. **Don't use Claude as a chatbot.** Learn the primitives -- agents, commands, skills, hooks -- and assemble them into your own workflow.
3. **Run [`/weather-orchestrator`](/workflows/orchestration)** to see a complete command → agent → skill flow. Use it as a template for any dev workflow, from planning to shipping.
4. **Listen for the custom hook sounds while you work.** Their implementation lives in the dedicated [Claude Code Hooks repo](https://github.com/shanraisshan/claude-code-hooks); other patterns like [Agent Teams](/implementation/agent-teams) have their own implementation guides.
5. **Learn the advanced topics and their implementations** from the [Hot Features](#hot-features) table -- for example, the [Ralph Wiggum self-evolving loop](https://github.com/shanraisshan/ralph-wiggum-self-evolving-loop) is a full working repo you can clone to see one of these patterns end-to-end.
6. **Point Claude at the [tips and tricks](/tips/boris-13-tips-jan-26) in your own project** and ask it to suggest edits -- especially how to restructure your `CLAUDE.md`. Every tip is sourced from the Claude team or the community.
7. **Follow the community** -- [r/ClaudeAI](https://www.reddit.com/r/ClaudeAI/), [r/ClaudeCode](https://www.reddit.com/r/ClaudeCode/), and the [Anthropic YouTube channel](https://www.youtube.com/@anthropic-ai) -- to keep up with new features.

**Videos:** [Watch on YouTube (1)](https://www.youtube.com/watch?v=AkAhkalkRY4) · [Watch on YouTube (2)](https://youtu.be/lPjhM6BBK0Q)

**Presentations:** [Claude Code & Gemini CLI -- GDG Kolachi](https://github.com/shanraisshan/claude-code-best-practice/tree/main/presentation/2026-04-25-gdg-kolachi-cli-claude-code-gemini)

::: tip Getting Started
Head to [Day 0 -- Setup](./day0) to install Claude Code and authenticate.
:::
