# agent-skills

A collection of production-grade engineering skills for AI coding agents. Skills encode the workflows senior engineers use across the full development lifecycle: define → plan → build → verify → review → ship.

## Project Structure

```
skills/           → 23 core skills organized by phase (SKILL.md per directory)
agents/           → 3 specialist personas (code-reviewer, test-engineer, security-auditor)
hooks/            → Session lifecycle hooks (SDD cache, simplify-ignore, session-start)
.claude/commands/ → 7 slash commands (/spec, /plan, /build, /test, /review, /code-simplify, /ship)
references/       → Supplementary checklists (testing, performance, security, accessibility, orchestration)
docs/             → Skill anatomy spec + setup guides for Claude Code, Cursor, Copilot, Gemini CLI, Windsurf, OpenCode
```

## Skills by Phase

**Meta:** using-agent-skills

**Define:** interview-me, idea-refine, spec-driven-development

**Plan:** planning-and-task-breakdown

**Build:** incremental-implementation, test-driven-development, context-engineering, source-driven-development, doubt-driven-development, frontend-ui-engineering, api-and-interface-design

**Verify:** browser-testing-with-devtools, debugging-and-error-recovery

**Review:** code-review-and-quality, code-simplification, security-and-hardening, performance-optimization

**Ship:** git-workflow-and-versioning, ci-cd-and-automation, deprecation-and-migration, documentation-and-adrs, shipping-and-launch

## Intent → Skill Mapping

When a user's request matches one of these patterns, route to the corresponding skill(s):

| User intent | Skill(s) to use |
|---|---|
| New feature / functionality | `spec-driven-development` → `incremental-implementation` + `test-driven-development` |
| Task breakdown / planning | `planning-and-task-breakdown` |
| Bug / unexpected behavior | `debugging-and-error-recovery` |
| Code review | `code-review-and-quality` |
| Simplify / refactor | `code-simplification` |
| API or interface design | `api-and-interface-design` |
| UI work | `frontend-ui-engineering` |
| Security audit | `security-and-hardening` |
| Ship / launch | `shipping-and-launch` |

## Orchestration: Three Composable Layers

Skills, personas, and slash commands have different jobs — do not conflate them:

- **Skills** (`skills/<name>/SKILL.md`) — workflows with steps and exit criteria. The *how*. Invoke when intent matches.
- **Personas** (`agents/<role>.md`) — roles with a perspective and output format. The *who*. Bring a point of view.
- **Slash commands** (`.claude/commands/*.md`) — user-facing entry points. The *when*. The orchestration layer.

**Composition rule:** The user (or a slash command) is the orchestrator. Personas do not invoke other personas. A persona may invoke skills. The only endorsed multi-persona pattern is parallel fan-out with a merge step (used by `/ship`).

## Slash Commands

| Command | Invokes | Purpose |
|---|---|---|
| `/spec` | `spec-driven-development` | Write spec before coding |
| `/plan` | `planning-and-task-breakdown` | Break work into implementable tasks |
| `/build` | `incremental-implementation` + `test-driven-development` | Build slice by slice with tests |
| `/test` | Red-Green-Refactor TDD | Write failing test, implement, verify |
| `/review` | `code-review-and-quality` + agents | Five-axis code review |
| `/code-simplify` | `code-simplification` | Reduce complexity, preserve behavior |
| `/ship` | Fan-out: code-reviewer + security-auditor + test-engineer | Go/no-go launch decision |

## SKILL.md Format

Every skill in `skills/<name>/SKILL.md` must follow this structure.

### Required Frontmatter

```yaml
---
name: skill-name-with-hyphens
description: Guides agents through [task/workflow]. Use when [specific trigger conditions].
---
```

Rules:
- `name`: lowercase, hyphen-separated; must match the directory name exactly
- `description`: third-person statement of what the skill does, followed by "Use when" triggers; max 1024 characters; do **not** summarize the workflow steps (agents may follow the summary instead of reading the full skill)

### Standard Sections (Recommended Pattern)

```
# Skill Title
## Overview          — one/two sentences: what it does and why
## When to Use       — bullet list of triggers; include "When NOT to use" exclusions
## [Core Process]    — numbered steps, the actual workflow; "Core Process", "Workflow", or "Steps" all fine
## [Techniques]      — detailed guidance, code examples, patterns
## Common Rationalizations — table: excuse agents use to skip | factual rebuttal
## Red Flags         — observable signs the skill is being violated
## Verification      — checklist of exit criteria; every item must be verifiable with evidence
```

`Common Rationalizations` is the most distinctive feature — it prevents agents from reasoning their way around required steps.

### Supporting Files

Create supporting files only when:
- Reference material exceeds 100 lines (keeps SKILL.md focused)
- Skill ships runnable helpers under `scripts/`
- Checklists are too long for the main file

Do not create empty `scripts/` directories for markdown-only skills.

### File Naming

- Skill directories: `lowercase-hyphen-separated`
- Skill file: `SKILL.md` (always uppercase)
- Supporting files: `lowercase-hyphen-separated.md`
- References: stored in `references/` at project root, never inside skill directories

## Creating a New Skill

1. Create `skills/<skill-name>/SKILL.md` with valid YAML frontmatter
2. Follow the standard section pattern from `docs/skill-anatomy.md`
3. Add runnable helpers in `skills/<skill-name>/scripts/` only if needed
4. Package for distribution: `cd skills && zip -r <skill-name>.zip <skill-name>/`
5. Register the skill in the appropriate phase section in this file and in README.md
6. Validate frontmatter: `name` and `description` both present, description under 1024 chars

## Key Design Principles

- **Process, not prose.** Skills are workflows agents follow step-by-step, not reference material to skim.
- **Specific over general.** "Run `npm test` and verify all tests pass" beats "make sure the tests work".
- **Evidence over assumption.** Every verification checkbox requires observable proof.
- **Anti-rationalization.** Every skip-worthy step needs a counter-argument in the rationalizations table.
- **Progressive disclosure.** SKILL.md is the entry point; supporting files load only when the agent decides they are needed.
- **Token-conscious.** Every section must justify its inclusion. If removing it wouldn't change agent behavior, remove it. Keep SKILL.md under 500 lines.
- **Scope discipline.** Touch only what's asked. Do not go on unsolicited renovation.

## Validation

There is no test runner (`npm test` is not applicable — this is a documentation project).

Manual validation checklist when adding or modifying a skill:
- [ ] `skills/<name>/SKILL.md` exists
- [ ] YAML frontmatter is valid with both `name` and `description` fields
- [ ] `name` in frontmatter matches the directory name
- [ ] `description` includes what the skill does AND when to use it (max 1024 chars)
- [ ] All standard sections present: Overview, When to Use, Core Process, Common Rationalizations, Red Flags, Verification
- [ ] No content duplicated from another skill — cross-reference instead
- [ ] Supporting files only created if content exceeds 100 lines

## Boundaries

- **Always:** Follow `docs/skill-anatomy.md` format for new and modified skills
- **Always:** Cross-reference other skills rather than duplicating their content
- **Always:** Include a `Common Rationalizations` table for any step agents might skip
- **Never:** Add skills that are vague advice instead of actionable, step-by-step processes
- **Never:** Have personas invoke other personas (orchestration is the slash command's job)
- **Never:** Add more content than is needed — progressive disclosure over monolithic files
