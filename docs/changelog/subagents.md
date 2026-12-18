---
title: Subagents Changelog
description: Changelog history for the Claude Code subagents report
---

# Subagents Report -- Changelog History

Tracks drift between the subagents report and official Claude Code documentation across versions.

::: info Status Legend
| Status | Meaning |
|--------|---------|
| COMPLETE | Action was taken and resolved successfully |
| INVALID | Finding was incorrect, not applicable, or intentional |
| ON HOLD | Action deferred -- waiting on external dependency or user decision |
:::

---

## v2.1.63 -- 2026-02-28

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | Agents Table | Add `workflow-changelog-claude-agents-frontmatter-agent` to Agents in This Repository table | COMPLETE (added with model: opus, inherits all tools, no skills/memory) |
| 2 | HIGH | Agents Table | Fix presentation-curator skills column -- add `presentation/` prefix to skill names | COMPLETE (updated to presentation/vibe-to-agentic-framework etc.) |
| 3 | MED | Field Documentation | Add note to `color` field that it is functional but absent from official frontmatter table | COMPLETE (added note about unofficial status in description column) |
| 4 | MED | Invocation Section | Expand invocation section with --agents CLI flag, /agents command, claude agents CLI, agent resumption | COMPLETE (added invocation methods table with 5 methods) |

---

## v2.1.71 -- 2026-03-07

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | Broken Link | Fix agent memory link to `reports/claude-agent-memory.md` | COMPLETE |
| 2 | HIGH | Changed Behavior | Update `tools` field description: `Task(agent_type)` to `Agent(agent_type)` (v2.1.63 rename) | COMPLETE |
| 3 | HIGH | Changed Behavior | Update invocation section: Task tool to Agent tool (v2.1.63 rename) | COMPLETE (updated heading, code example, and added rename note) |
| 4 | HIGH | Example Update | Update full-featured example: `Task(monitor, rollback)` to `Agent(monitor, rollback)` | COMPLETE |
| 5 | HIGH | Built-in Agent | Add `Bash` agent to Official Claude Agents table (model: inherit, purpose: terminal commands in separate context) | COMPLETE (added to table) |
| 6 | HIGH | Agents Table | Add `workflow-concepts-agent` to Agents in This Repository table (model: opus, color: green) | COMPLETE |
| 7 | HIGH | Agents Table | Add `workflow-claude-settings-agent` to Agents in This Repository table (model: opus, color: yellow) | COMPLETE |
| 8 | MED | Built-in Agent | Fix `statusline-setup` model: `inherit` to `Sonnet` | COMPLETE |
| 9 | MED | Built-in Agent | Fix `claude-code-guide` model: `inherit` to `Haiku` | NOT APPLICABLE (removed from table) |
| 10 | MED | Agents Table | Fix `weather-agent` color: `teal` to `green` | COMPLETE |
| 11 | MED | Invocation | Add `--agent <name>` CLI flag to invocation methods table | COMPLETE (added as first row in invocation methods table) |
| 12 | MED | Changed Behavior | Update line 147 text: "Task tool" to "Agent tool" in Official Claude Agents table header | COMPLETE (user rewrote header text) |
| 13 | MED | Cross-File | Update CLAUDE.md: `Task(...)` to `Agent(...)` references (lines 50-53, 61) | COMPLETE (updated orchestration section and tools field description) |

---

## v2.1.74 -- 2026-03-12

No drift detected -- report is fully in sync with official docs. All 13 frontmatter fields and 6 built-in agents match.

---

## v2.1.74 -- 2026-03-13 (Re-audit)

No drift detected -- report is fully in sync with official docs. All 13 frontmatter fields and 6 built-in agents match.

---

## v2.1.76 -- 2026-03-15

No drift detected -- report is fully in sync with official docs. All 13 frontmatter fields and 6 built-in agents match.

---

## v2.1.77 -- 2026-03-17

No drift detected -- report is fully in sync with official docs. All 13 frontmatter fields and 6 built-in agents match.

---

## v2.1.78 -- 2026-03-18

No drift detected -- report is fully in sync with official docs. All 13 frontmatter fields and 6 built-in agents match.

---

## v2.1.79 -- 2026-03-19

No drift detected -- report is fully in sync with official docs. All 13 frontmatter fields and 6 built-in agents match.

---

## v2.1.80 -- 2026-03-20

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `effort` field to Frontmatter Fields table (string, optional -- effort level override: `low`, `medium`, `high`, `max`) | COMPLETE (added between `background` and `isolation`, count updated 14 to 15) |

---

## v2.1.81 -- 2026-03-21

No drift detected -- report is fully in sync with official docs. All 15 frontmatter fields and 6 built-in agents match.

---

## v2.1.81 -- 2026-03-23 (Re-audit)

No drift detected -- report is fully in sync with official docs. All 15 frontmatter fields (14 official + 1 unofficial `color`) and 6 built-in agents match.

---

## v2.1.83 -- 2026-03-25

No drift detected -- report is fully in sync with official docs. All 15 frontmatter fields (14 official + 1 unofficial `color`) and 6 built-in agents match.

::: tip Watch Item
`initialPrompt` was added in v2.1.83 changelog but has not yet appeared in the official docs' supported frontmatter fields table. When it does, the report will need updating.
:::

---

## v2.1.84 -- 2026-03-26

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `initialPrompt` to Frontmatter Fields table (string, optional -- auto-submitted as first user turn when agent runs as main session agent via `--agent` or `agent` setting) | COMPLETE (added between `isolation` and `color`, count updated 15 to 16) |

---

## v2.1.85 -- 2026-03-27

No drift detected -- report is fully in sync with official docs. All 16 frontmatter fields (15 official + 1 unofficial `color`) and 6 built-in agents match.

---

## v2.1.86 -- 2026-03-28

No drift detected -- report is fully in sync with official docs. All 16 frontmatter fields (15 official + 1 unofficial `color`) and 6 built-in agents match.

---

## v2.1.89 -- 2026-04-01

No drift detected -- report is fully in sync with official docs. All 16 frontmatter fields (15 official + 1 unofficial `color`) and 6 built-in agents match.

---

## v2.1.90 -- 2026-04-02

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | Removed Agent | Remove `Bash` from Official Claude Agents table -- official docs list 5 built-in agents, `Bash` is not among them | COMPLETE (removed Bash row, renumbered 6 to 5 agents) |
| 2 | LOW | Field Docs | Update `color` field description -- remove "absent from official frontmatter table" note; `color` now appears in official supported frontmatter fields table | COMPLETE (removed unofficial note from color field description) |

---

## v2.1.91 -- 2026-04-03

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | LOW | Field Docs | Update `permissionMode` field description -- add `auto` as a valid value (official docs now list: `default`, `acceptEdits`, `auto`, `dontAsk`, `bypassPermissions`, `plan`) | COMPLETE (added `auto` between `acceptEdits` and `dontAsk` in permissionMode description) |

---

## v2.1.92 -- 2026-04-04

No drift detected -- report is fully in sync with official docs. All 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.96 -- 2026-04-08

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | LOW | Field Docs | Update `model` field description -- add full model ID support (e.g., `claude-opus-4-6`) alongside aliases | COMPLETE (updated description to match official docs wording) |
| 2 | LOW | Field Docs | Update `effort` field description -- add `max (Opus 4.6 only)` qualifier | COMPLETE (added Opus 4.6 only note to max option) |
| 3 | LOW | Field Docs | Update `color` field description -- replace `(e.g., green, magenta)` with explicit valid values: `red`, `blue`, `green`, `yellow`, `purple`, `orange`, `pink`, `cyan` | COMPLETE (replaced example-based description with exhaustive valid values list) |

---

## v2.1.97 -- 2026-04-09

No drift detected -- report is fully in sync with official docs. All 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.101 -- 2026-04-11

No drift detected -- report is fully in sync with official docs. All 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.101 -- 2026-04-13

No drift detected -- report is fully in sync with official docs. All 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.107 -- 2026-04-14

No drift detected -- report is fully in sync with official docs. All 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.110 -- 2026-04-16

No drift detected -- report is fully in sync with official docs. All 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.114 -- 2026-04-18

No drift detected -- report is fully in sync with official docs. All 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.118 -- 2026-04-24

No drift detected -- report is fully in sync with official docs. All 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.119 -- 2026-04-26

No drift detected -- report is fully in sync with official docs. All 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.121 -- 2026-04-29

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match. One out-of-scope enum-value update was applied at the user's request.

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | LOW | Field Docs | Update `effort` field description -- add `xhigh` between `high` and `max` to match official docs' enum value list | COMPLETE (inserted `xhigh` on line 33; mirrors the v2.1.91 pattern when `auto` was added to `permissionMode`) |

---

## v2.1.126 -- 2026-05-01

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.139 -- 2026-05-12

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.145 -- 2026-05-21

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.150 -- 2026-05-25

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.158 -- 2026-06-01

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.159 -- 2026-06-01

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.160 -- 2026-06-02

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.161 -- 2026-06-03

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.162 -- 2026-06-04

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.165 -- 2026-06-05

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.167 -- 2026-06-06

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.168 -- 2026-06-07

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.168 -- 2026-06-08

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.169 -- 2026-06-09

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.170 -- 2026-06-10

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.173 -- 2026-06-11

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.175 -- 2026-06-12

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.176 -- 2026-06-13

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.176 -- 2026-06-14

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.176 -- 2026-06-15

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.178 -- 2026-06-16

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.179 -- 2026-06-17

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.181 -- 2026-06-18

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

---

## v2.1.183 -- 2026-06-19

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item:** `prompt` appears in the `--agents` CLI JSON field enumeration in the official docs (alongside `description`, `tools`, `color`, etc.) but is absent from the dedicated "Supported frontmatter fields" table. Since our report tracks file-based frontmatter, this is not a drift finding -- but if the docs promote `prompt` to the main frontmatter table, the report will need updating.

---

## v2.1.183 -- 2026-06-20

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

---

## v2.1.185 -- 2026-06-21

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

---

## v2.1.185 -- 2026-06-22

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

---

## v2.1.186 -- 2026-06-23

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

---

## v2.1.187 -- 2026-06-24

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

---

## v2.1.191 -- 2026-06-25

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

---

## v2.1.193 -- 2026-06-26

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

---

## v2.1.195 -- 2026-06-27

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

---

## v2.1.195 -- 2026-06-28

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

---

## v2.1.196 -- 2026-06-30

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs now reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. This is a wording/value difference within the field description, not a field addition or removal -- out of scope for tracked dimensions.

---

## v2.1.195 -- 2026-06-29

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (new):** Official docs now reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. This is a wording/value difference within the field description, not a field addition or removal -- out of scope for tracked dimensions, but worth updating.

---

## v2.1.197 -- 2026-07-01

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.198 -- 2026-07-02

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.199 -- 2026-07-03

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.201 -- 2026-07-04

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.201 -- 2026-07-05

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.201 -- 2026-07-06

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.202 -- 2026-07-07

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.204 -- 2026-07-08

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.205 -- 2026-07-09

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.206 -- 2026-07-10

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.207 -- 2026-07-11

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.207 -- 2026-07-12

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.207 -- 2026-07-13

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.208 -- 2026-07-14

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.210 -- 2026-07-15

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.211 -- 2026-07-16

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.212 -- 2026-07-17

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.214 -- 2026-07-18

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.215 -- 2026-07-19

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.215 -- 2026-07-20

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.216 -- 2026-07-21

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.217 -- 2026-07-22

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.218 -- 2026-07-23

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.218 -- 2026-07-24

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-4-8` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.220 -- 2026-07-25

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.220 -- 2026-07-26

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

---

## v2.1.220 -- 2026-07-27

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (new):** Official docs describe `Explore`'s model as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. This is a value change within an existing row, not an add/remove -- out of scope for tracked dimensions, but worth updating.

---

## v2.1.220 -- 2026-07-28

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

---

## v2.1.220 -- 2026-07-29

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

---

## v2.1.220 -- 2026-07-30

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

---

## v2.1.220 -- 2026-07-31

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

---

## v2.1.220 -- 2026-08-01

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

---

## v2.1.220 -- 2026-08-02

No drift detected on the two tracked dimensions -- all 16 frontmatter fields and 5 built-in agents match.

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

---

## v2.1.224 -- 2026-08-07

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval to add claude agent row to official agents table) |

---

## v2.1.226 -- 2026-08-08

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.226 -- 2026-08-09

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.226 -- 2026-08-10

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.227 -- 2026-08-11

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.228 -- 2026-08-12

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.229 -- 2026-08-13

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.232 -- 2026-08-14

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.233 -- 2026-08-15

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.233 -- 2026-08-16

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.233 -- 2026-08-17

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 2 | HIGH | New Agent | Add `fork` to Official Claude Agents table -- inherits full parent conversation, system prompt, model, and message history; requested via Agent tool or `/subtask`; cannot spawn further forks (model: inherits, tools: same as main session) | NEW |

---

## v2.1.234 -- 2026-08-18

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 2 | HIGH | New Agent | Add `fork` to Official Claude Agents table -- inherits full parent conversation, system prompt, model, and message history; requested via Agent tool or `/subtask`; cannot spawn further forks (model: inherits, tools: same as main session) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-17) |

---

## v2.1.235 -- 2026-08-19

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 2 | HIGH | New Agent | Add `fork` to Official Claude Agents table -- inherits full parent conversation, system prompt, model, and message history; requested via Agent tool or `/subtask`; cannot spawn further forks (model: inherits, tools: same as main session) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-17) |

---

## v2.1.237 -- 2026-08-20

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 2 | HIGH | New Agent | Remove `fork` from tracking -- official docs (6 agents: Explore, Plan, general-purpose, claude, statusline-setup, claude-code-guide) do not list `fork`; previous flagging was a false positive | INVALID (fork not found in official docs as of this scan; prior ON HOLD entries were incorrect) |

---

## v2.1.238 -- 2026-08-21

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.239 -- 2026-08-22

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.241 -- 2026-08-23

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.241 -- 2026-08-24

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 2 | HIGH | New Agent | Add `fork` to Official Claude Agents table -- inherits full parent conversation, system prompt, model, and message history; enabled by default in interactive sessions; requested via Agent tool or `/subtask` (model: same as main session, tools: same as main session) | ON HOLD (NEW -- previously INVALID on 2026-08-20 when not found in docs; now confirmed in official docs as of v2.1.241; official docs list 7 agents total) |

---

## v2.1.245 -- 2026-08-25

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 2 | HIGH | New Agent | Add `fork` to Official Claude Agents table -- inherits full parent conversation, system prompt, model, and message history; requested via Agent tool or `/subtask`; cannot spawn further forks (model: same as main session, tools: same as main session) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-24) |

---

## v2.1.246 -- 2026-08-26

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 2 | HIGH | New Agent | Add `fork` to Official Claude Agents table -- inherits full parent conversation, system prompt, model, and message history; requested via Agent tool or `/subtask`; cannot spawn further forks (model: same as main session, tools: same as main session) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-24) |

---

## v2.1.247 -- 2026-08-27

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 2 | HIGH | New Agent | `fork` agent absent from official docs in current scan -- docs now list 6 agents (Explore, Plan, general-purpose, claude, statusline-setup, claude-code-guide); previous recurring finding based on doc state that listed 7 agents | INVALID (fork not found in official docs as of v2.1.247 scan; prior ON HOLD entries reflect doc state that has since changed) |

---

## v2.1.250 -- 2026-08-28

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.251 -- 2026-08-29

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only) | ON HOLD (awaiting user approval -- NEW) |
| 2 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.251 -- 2026-08-30

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 2 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 3 | HIGH | New Agent | Add `fork` to Official Claude Agents table -- inherits full parent conversation, system prompt, model, and message history; requested via Agent tool or `/subtask`; cannot spawn further forks (model: same as main session, tools: same as main session) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-17; docs inconsistently list/omit this agent across recent versions) |

---

## v2.1.252 -- 2026-09-01

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 2 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`, requires v2.1.200+). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.258 -- 2026-09-02

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 2 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`, requires v2.1.200+). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.259 -- 2026-09-03

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 2 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.260 -- 2026-09-04

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 2 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`, requires v2.1.200+). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.251 -- 2026-08-31

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 2 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (new):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`, requires v2.1.200+). Our report lists `default`, `acceptEdits`, `auto`, `dontAsk`, `bypassPermissions`, `plan` -- `manual` is absent. This is a value addition within an existing field description, not a field add/remove -- out of scope for tracked dimensions, but worth noting.

---

## v2.1.263 -- 2026-09-07

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 2 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`, requires v2.1.200+). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.261 -- 2026-09-05

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 2 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.263 -- 2026-09-08

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 2 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.266 -- 2026-09-09

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 2 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.267 -- 2026-09-10

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 2 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`, requires v2.1.200+). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.268 -- 2026-09-11

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 2 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`, requires v2.1.200+). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.269 -- 2026-09-12

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 2 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`, requires v2.1.200+). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.270 -- 2026-09-14

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 2 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`, requires v2.1.200+). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.270 -- 2026-09-13

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 2 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`, requires v2.1.200+). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.273 -- 2026-09-16

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`, requires v2.1.200+). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.272 -- 2026-09-15

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- NEW) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`, requires v2.1.200+). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.274 -- 2026-09-17

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.276 -- 2026-09-18

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.278 -- 2026-09-20

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.278 -- 2026-09-21

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.278 -- 2026-09-19

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.278 -- 2026-09-22

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.280 -- 2026-09-23

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.282 -- 2026-09-25

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.281 -- 2026-09-24

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.283 -- 2026-09-27

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.283 -- 2026-09-26

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.283 -- 2026-09-28

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.284 -- 2026-09-29

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.285 -- 2026-09-30

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.286 -- 2026-10-01

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.287 -- 2026-10-02

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

**Watch item (recurring):** `prompt` remains in the `--agents` CLI JSON field enumeration in the official docs but is absent from the "Supported frontmatter fields" table. Still not a drift finding for file-based frontmatter tracking.

**Watch item (recurring):** Official docs reference `fable` as a model alias and `claude-opus-5-5` as the example full model ID; the report's `model` field description still shows `claude-opus-4-6` and omits `fable`. Out of scope for tracked dimensions.

**Watch item (recurring):** `Explore`'s model is described in official docs as inheriting from the main conversation (capped at Opus on the Claude API); the report's built-in agents table lists it as `haiku`. Value change within an existing row -- out of scope for tracked dimensions, but worth updating.

**Watch item (recurring):** Official docs now list `manual` as a valid `permissionMode` value (alias for `default`). Our report's `permissionMode` description omits `manual`. Value addition within an existing field description -- out of scope for tracked dimensions.

---

## v2.1.288 -- 2026-10-03

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.289 -- 2026-10-04

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.289 -- 2026-10-05

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.296 -- 2026-10-11

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.296 -- 2026-10-12

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 4 | LOW | New Field | Watch: `autoCompactWindow` added in v2.1.296 changelog (lets a subagent auto-compact earlier than the main conversation's window) -- not yet in official docs frontmatter table; will become a HIGH drift item when docs catch up | ON HOLD (not yet in official docs -- NEW) |

---

## v2.1.296 -- 2026-10-13

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 4 | LOW | New Field | Watch: `autoCompactWindow` added in v2.1.296 changelog (lets a subagent auto-compact earlier than the main conversation's window) -- not yet in official docs frontmatter table; will become a HIGH drift item when docs catch up | ON HOLD (not yet in official docs -- RECURRING since 2026-10-12) |

---

## v2.1.299 -- 2026-10-14

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 2 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 3 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 4 | LOW | New Field | Watch: `autoCompactWindow` added in v2.1.296 changelog (lets a subagent auto-compact earlier than the main conversation's window) -- not yet in official docs frontmatter table; will become a HIGH drift item when docs catch up | ON HOLD (not yet in official docs -- RECURRING since 2026-10-12) |

---

## v2.1.300 -- 2026-10-15

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- auto-compact window from 100000 to 1000000 tokens; agent compacts when context reaches this count rather than the main conversation's limit; requires v2.1.296+) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12 as LOW watch; upgraded to HIGH now confirmed in official docs) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.302 -- 2026-10-17

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- auto-compact window from 100000 to 1000000 tokens; agent compacts when context reaches this count rather than the main conversation's limit; requires v2.1.296+) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-15) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.302 -- 2026-10-18

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- auto-compact window from 100000 to 1000000 tokens; agent compacts when context reaches this count rather than the main conversation's limit; requires v2.1.296+) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.303 -- 2026-10-19

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; requires v2.1.296+) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- Set to `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load. Ignored when agent runs as main session via `--agent` or `agent` setting. Introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; `cacheTtl` key set to `5m` or `1h` for prompt cache lifetime; reads from subagent files only; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all agent used when no specialized agent fits; also the default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.304 -- 2026-10-20

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.306 -- 2026-10-21

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.308 -- 2026-10-22

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.309 -- 2026-10-23

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.310 -- 2026-10-24

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.310 -- 2026-10-25

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.310 -- 2026-10-26

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.311 -- 2026-10-27

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.312 -- 2026-10-28

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.312 -- 2026-10-29

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.314 -- 2026-10-30

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.316 -- 2026-10-31

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.316 -- 2026-11-01

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.316 -- 2026-11-02

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.317 -- 2026-11-03

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.318 -- 2026-11-04

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.318 -- 2026-11-05

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.318 -- 2026-11-06

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.319 -- 2026-11-07

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.319 -- 2026-11-08

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.319 -- 2026-11-09

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.322 -- 2026-11-10

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.322 -- 2026-11-11

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.322 -- 2026-11-12

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.323 -- 2026-11-13

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.325 -- 2026-11-14

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.325 -- 2026-11-15

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.325 -- 2026-11-16

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.326 -- 2026-11-17

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.327 -- 2026-11-18

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.328 -- 2026-11-19

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.329 -- 2026-11-20

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.330 -- 2026-11-21

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |

---

## v2.1.330 -- 2026-11-22

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- NEW) |

---

## v2.1.330 -- 2026-11-23

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.331 -- 2026-11-24

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.332 -- 2026-11-25

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.332 -- 2026-11-27

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.332 -- 2026-11-28

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.332 -- 2026-11-29

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.332 -- 2026-11-30

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.333 -- 2026-12-01

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.334 -- 2026-12-02

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.335 -- 2026-12-03

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.336 -- 2026-12-04

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.337 -- 2026-12-05

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.337 -- 2026-12-06

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.337 -- 2026-12-07

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.339 -- 2026-12-08

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.340 -- 2026-12-09

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.341 -- 2026-12-10

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.345 -- 2026-12-11

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.346 -- 2026-12-12

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.346 -- 2026-12-13

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.346 -- 2026-12-14

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.347 -- 2026-12-15

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## v2.1.348 -- 2026-12-16

| # | Priority | Type | Action | Status |
|---|----------|------|--------|--------|
| 1 | HIGH | New Field | Add `autoCompactWindow` to Frontmatter Fields table (integer, optional -- lowers this subagent's auto-compact window to a token count from 100000 to 1000000; added in v2.1.296; confirmed in official docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-10-12) |
| 2 | HIGH | New Field | Add `omitClaudeMd` to Frontmatter Fields table (boolean, optional -- set `true` to launch without user, project, and local CLAUDE.md files; managed policy files still load; introduced in v2.1.271) | ON HOLD (awaiting user approval -- RECURRING since 2026-09-15) |
| 3 | HIGH | New Field | Add `experimental` to Frontmatter Fields table (object, optional -- experimental options; currently `cacheTtl` key set to `5m` or `1h` for per-agent prompt cache TTL; requires v2.1.248+) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-29) |
| 4 | HIGH | New Agent | Add `claude` to Official Claude Agents table -- catch-all for tasks that don't fit a specialized agent; default for dispatched background sessions (model: inherits, tools: all) | ON HOLD (awaiting user approval -- RECURRING since 2026-08-07) |
| 5 | HIGH | New Agent | Add `web-fetch` to Official Claude Agents table -- used when Claude reads a web page in a session using this subagent (model: Haiku or session's model when Haiku unavailable; tools: not listed in docs) | ON HOLD (awaiting user approval -- RECURRING since 2026-11-22) |

---

## Verification Checklist

The following rules are checked during every workflow run to catch drift proactively.

### Depth Levels

| Depth | Meaning | Example |
|-------|---------|---------|
| `exists` | Check if a section/table/file exists | "Does the report have a Memory Scopes table?" |
| `presence-check` | Check if a specific item is present or absent | "Is the `color` field in the Frontmatter Fields table?" |
| `content-match` | Compare actual values word-by-word against source | "Does the `model` field description match official docs?" |
| `field-level` | Verify every individual field is accounted for | "Does each frontmatter field from official docs appear in the table?" |
| `cross-file` | Same value must match across multiple files | "Does CLAUDE.md agent section match the report's field list?" |

### 1. Frontmatter Fields Table

Rules that verify the Frontmatter Fields table against official docs.

| # | Category | Check | Depth | Compare Against | Added | Origin |
|---|----------|-------|-------|-----------------|-------|--------|
| 1A | Field Completeness | For each agent frontmatter field in official docs, verify it appears in the report's Frontmatter Fields table | field-level | sub-agents reference page | 2026-02-28 | Initial checklist -- ensures no new fields are missed |
| 1B | Field Types | For each field in the table, verify the Type column matches official docs | content-match | sub-agents reference page | 2026-02-28 | Initial checklist -- type mismatches cause user confusion |
| 1C | Required Status | For each field, verify the Required column matches official docs | content-match | sub-agents reference page | 2026-02-28 | Initial checklist -- wrong required status causes broken agents |
| 1D | Field Descriptions | For each field, verify the Description column accurately reflects official docs behavior | content-match | sub-agents reference page | 2026-02-28 | Initial checklist -- stale descriptions mislead users |

### 2. Memory Scopes

| # | Category | Check | Depth | Compare Against | Added | Origin |
|---|----------|-------|-------|-----------------|-------|--------|
| 2A | Scope Completeness | Verify all memory scopes from official docs appear in the Memory Scopes table | field-level | sub-agents reference page | 2026-02-28 | Initial checklist -- new scopes could be added |
| 2B | Storage Locations | For each scope, verify the Storage Location column matches official docs | content-match | sub-agents reference page | 2026-02-28 | Initial checklist -- wrong paths cause data loss |

### 3. Examples

| # | Category | Check | Depth | Compare Against | Added | Origin |
|---|----------|-------|-------|-----------------|-------|--------|
| 3A | Minimal Example | Verify the minimal example uses only required fields with valid syntax | content-match | sub-agents reference page | 2026-02-28 | Initial checklist -- minimal example should stay minimal |
| 3B | Full-Featured Example | Verify the full-featured example demonstrates ALL available frontmatter fields | field-level | sub-agents reference page | 2026-02-28 | Initial checklist -- full example must show every field |

### 4. Scope and Priority

| # | Category | Check | Depth | Compare Against | Added | Origin |
|---|----------|-------|-------|-----------------|-------|--------|
| 4A | Priority Order | Verify the Scope and Priority table lists all agent locations in correct priority order | content-match | sub-agents reference page + CLI reference page | 2026-02-28 | Initial checklist -- wrong priority order causes resolution bugs |
| 4B | Invocation Methods | Verify the invocation methods table lists ALL invocation methods from CLI reference and sub-agents docs, including `--agent` (singular), `--agents` (plural), `/agents`, `claude agents`, Agent tool, and agent resumption | field-level | CLI reference page + sub-agents reference page | 2026-03-07 | `--agent` CLI flag was missing from the invocation table |

### 5. Cross-File Consistency

| # | Category | Check | Depth | Compare Against | Added | Origin |
|---|----------|-------|-------|-----------------|-------|--------|
| 5A | CLAUDE.md Sync | Verify CLAUDE.md's Subagent Definition Structure section lists the same fields as the report's Frontmatter Fields table | cross-file | CLAUDE.md vs report | 2026-02-28 | Initial checklist -- CLAUDE.md could drift from report |

### 6. Process

| # | Category | Check | Depth | Compare Against | Added | Origin |
|---|----------|-------|-------|-----------------|-------|--------|
| 6A | Source Credibility Guard | Only flag items as drift if confirmed by official sources (sub-agents reference page, CLI reference page, GitHub changelog). Third-party blog sources may be outdated or wrong -- use them for leads only, verify against official docs before flagging | content-match | official docs only | 2026-02-28 | Adopted from hooks workflow -- prevents false positives from blog sources |

### 7. Agent Tables

| # | Category | Check | Depth | Compare Against | Added | Origin |
|---|----------|-------|-------|-----------------|-------|--------|
| 7A | Built-in Agent Completeness | Verify the "Official Claude Agents" table lists all built-in agent types with correct model, tools, and description | field-level | sub-agents reference page + changelog | 2026-02-28 | Report only had 3 of 5 built-in agents |
| 7B | Repository Agent Completeness | Scan `.claude/agents/**/*.md` and verify every agent file appears in the "Agents in This Repository" table with correct model, color, tools, skills, and memory columns | field-level | `.claude/agents/**/*.md` file frontmatter | 2026-02-28 | Repo agents were manually maintained |
| 7C | Repository Agent Links | Verify each agent name in the "Agents in This Repository" table has a clickable link that resolves to the correct `.md` file | exists | resolved file path from `best-practice/` | 2026-02-28 | Agent names were made clickable -- links must stay valid after file moves |

### 8. Hyperlinks

| # | Category | Check | Depth | Compare Against | Added | Origin |
|---|----------|-------|-------|-----------------|-------|--------|
| 8A | Local File Links | Verify all relative file links resolve to existing files | exists | local filesystem | 2026-02-28 | File moves broke relative links -- must catch future breakage |
| 8B | External URL Links | Verify all external URLs return valid pages | exists | HTTP response | 2026-02-28 | External docs pages can be restructured or removed |
| 8C | Cross-File Reference Links | Verify links to other report files resolve to existing files | exists | local filesystem | 2026-02-28 | Reports can be moved or renamed -- cross-references must stay in sync |
