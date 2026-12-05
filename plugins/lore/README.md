# lore

[繁體中文版](README.zh-TW.md)

A plugin for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) to scaffold, consult, capture, guard, maintain, health-check, and language-align project **lore** — the implicit knowledge your codebase carries but can't show on its own.

## What Is Lore

Lore is the knowledge that code, types, tests, and git history can't reveal: the business rules nobody wrote down, the *why* behind a decision, the API quirks you only learn by getting burned, and the pitfalls that bite you twice. The test: *could a competent engineer recover this just by reading the current code?* If yes, it isn't lore.

It lives under `docs/lore/`:

```
docs/lore/
  README.md            # the single entry point: how-to-use + index
  <area>/              # one axis: by domain/subsystem (payments/, auth/, ...)
    pitfalls.md        # core: gotchas (what breaks, don't-do-X)
    business-rules.md  # core: rules & the "why" code can't show
  api-map.md           # optional: feature <-> API <-> entry points
  glossary.md          # optional: shared vocabulary (ubiquitous language)
  architecture/        # optional: cross-cutting tech-choice rationale
```

Each entry carries a one-line, greppable meta directly under its heading:

```markdown
## Short title of the gotcha

`code:` `src/payments/charge.ts` → `chargeCard` · `updated:` `2026-06-08` · `status:` `active`
```

- `code:` — the file path (and optional `→ symbol`) the entry points at.
- `updated:` — ISO date the entry was last verified.
- `status:` — `active` | `resolved` | `obsolete`.
- `enforced-by:` — optional: the test, lint, or type check that fails when the rule breaks. Lore prefers a check over prose: when a machine can enforce the rule, the check comes first and the entry keeps only the *why*.

## The Eight Skills

| Skill | When it triggers |
|-------|------------------|
| **lore-init** | Scaffold `docs/lore/` for the first time — when a project has no lore yet, or you ask to initialize / bootstrap it. |
| **lore-consult** | Read lore before acting — before planning a feature or fixing a bug, it surfaces the relevant rules, pitfalls, and API map, and flags entries that look stale. |
| **lore-capture** | Record implicit knowledge — when you learn something the code can't reveal (a pitfall, an intentional behavior, an API quirk, a decision's *why*). It writes a test or lint first when the rule can be enforced, records the rest, and then tells you what it wrote. |
| **lore-guard** | Check a diff against recorded lore before commit / PR — maps changed files to entries via their `code:` links and reports any business rule or pitfall the change violates. |
| **lore-maintain** | *Manual.* Clean up as lore grows — find stale, duplicate, or wrong entries, check that code links and the index still hold, and prune obsolete content. |
| **lore-check** | *Manual.* Audit whether the lore is actually helping — a read-only health report across coverage, link health, freshness, entry quality, and adoption, then hands the fixes to lore-maintain / lore-capture. |
| **lore-eval** | *Manual.* Measure whether lore actually catches mistakes — replays past violations (real commits or small synthetic diffs) against a blind lore-guard pass, reports the catch rate and false alarms per run, and hands the misses to lore-maintain. |
| **lore-ul** | Build and align the shared vocabulary — when a conversation hits a vague or overloaded term, when code names disagree with how you talk, or to bootstrap a glossary from scratch. Writes `docs/lore/glossary.md`, or defers to a root `CONTEXT.md` when the project already keeps its vocabulary there. |

Skills marked *Manual* are periodic housekeeping: they run only when you call them, so they cost nothing during everyday work.

## The Loop

The eight skills close a loop that keeps the lore alive instead of rotting like most docs:

1. **capture** writes knowledge down as you learn it — as a check when a machine can enforce it, as an entry when it takes judgment (the SessionStart hook reminds the agent of the right moments).
2. **consult** reads it back before the next feature or bug fix — so it actually shapes the work.
3. **guard** re-checks the finished diff against it before commit — so recorded rules can't be silently broken.
4. Both log whether each surfaced entry was **heeded, redundant, or ignored**.
5. **check** aggregates that signal into a health report whenever you ask for one, and **maintain** acts on it — refreshing, rewriting, or retiring entries.
6. **ul** keeps the language itself in the loop: consult reads its terms into briefs, guard flags banned names from its `not:` lists, and check audits the glossary's health — so even the words stay self-correcting.

Knowledge that keeps helping stays; knowledge that stops helping gets flagged and fixed. That is the self-correcting part.

## Plays Well With CONTEXT.md

If your project already keeps its vocabulary in a root `CONTEXT.md` / `CONTEXT-MAP.md` (the format used by domain-modeling / grilling skills), lore treats that file as the canonical glossary instead of building a parallel one: `lore-consult` reads terms from it, `lore-guard` enforces its `_Avoid_` lists at commit time (the enforcement piece that format doesn't ship with), and `lore-ul` steps aside — `docs/lore/glossary.md` is only used when no `CONTEXT.md` exists.

## Quick Start

```bash
/plugin marketplace add mukiwu/muki-ai-plugins
/plugin install lore
```

For Codex, Cursor, Gemini CLI, and other agents:

```bash
npx skills add mukiwu/muki-ai-plugins
```

When the installer lists the skills, pick all eight `lore-*` skills. This installs the skills only; the session-start reminder and pre-commit check hooks come with the Claude Code plugin.

Then, in the project you want to track:

1. Run `lore-init` to scaffold `docs/lore/`.
2. Add a one-line pointer to your `CLAUDE.md` (or `AGENTS.md`) so the other skills trigger naturally, e.g.:

   > Project lore lives in `docs/lore/` — consult it before planning / bug-fixing, guard diffs against it before committing, and capture implicit knowledge into it.

From then on, `lore-consult` reads before you act, `lore-capture` records what you learn, and `lore-guard` checks your diffs before they ship.

## Updating

The plugin ships through the marketplace, so pulling a new version takes two steps:

1. Refresh the marketplace. Claude Code keeps a local cached clone, so it won't see a new version until you refresh:

   ```bash
   /plugin marketplace update muki-ai-plugins
   ```

   This pulls the latest commit and bumps the installed plugin.

2. Confirm (or update manually) from the plugin menu:

   ```bash
   /plugin
   ```

   It should report **lore** at the latest version; if not, update it from there.

Step 1 is the one that matters — skip it and Claude Code keeps serving the cached version, so it looks like there's no update available.

## Maintenance Philosophy

**Write first, report after.** Lore is plain text under git, so `lore-capture` records an entry and then tells you what it wrote; you can reword or drop it afterwards. Merging or replacing entries still asks first.

**Mark over delete.** Hard-won knowledge keeps its lesson even after it stops being current, so outdated-but-once-true entries get marked `obsolete` rather than removed. Every destructive action (delete / archive / merge) requires your confirmation — the default is always "mark".

**Checks over prose.** A test or lint runs on every change; an entry only helps when someone reads it. When a rule can be enforced by a machine, `lore-capture` writes the check first, and `lore-guard` treats the check's result as the verdict.

## Health Check

`lore-check` answers a question the other skills don't: *is this lore actually helping?* It runs a read-only audit and reports per dimension — entry quality (does each still pass the boundary test?), coverage gaps, broken links, staleness, retrievability, and **adoption**. It never edits anything; it hands fixes to `lore-maintain` and `lore-capture`.

Adoption is the real-use signal. When `lore-consult` or `lore-guard` surfaces an entry and when `lore-maintain` proposes an action, the outcome is logged (best-effort) to `docs/lore/.lore-feedback.jsonl` — `heeded`, `redundant`, or `ignored`, with an optional note saying why. Entries that get surfaced again and again but never heeded bubble up as review candidates. The log lives in your project and is gitignored by default.

## Eval

`lore-eval` turns lore into a test set. Every pitfall was recorded because a change once broke it, so that change becomes a question: replay it against a fresh `lore-guard` that doesn't know the answer, and see whether the entry gets caught. Misses split into *retrieval* (the guard never looked at the entry, usually a bad `code:` link) and *judgement* (it looked but didn't see the violation, usually a vague body). Cases live in `docs/lore/.lore-eval/cases.jsonl` and are committed; per-run scores go to a gitignored `results.jsonl`, so you can tell whether a reword actually helped.

## License

MIT
