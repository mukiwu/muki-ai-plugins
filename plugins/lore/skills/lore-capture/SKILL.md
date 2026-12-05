---
name: lore-capture
description: Use when the conversation surfaces knowledge that code, types, tests, or git history can't reveal — the user explains a business rule or a spec, shares a gotcha, gives the why behind a decision, says "that's intentional, not a bug", or you hit a pitfall or dig up a non-obvious root cause while debugging. Encode it as a check when you can, record the rest into docs/lore/, then tell the user what you wrote.
---

# Lore Capture

Read `${CLAUDE_PLUGIN_ROOT}/reference/lore-spec.md` first — especially "What lore is / isn't" and the entry-meta format.

## When to use

When you learn something the current code can't tell you on its own: a pitfall you hit and its cause, a behavior confirmed intentional, an API quirk or contract, or the *why* behind a decision. A SessionStart hook reminds you of this in repos that have `docs/lore/`; you can also invoke it directly anytime.

## Procedure

1. **Boundary check.** Apply lore-spec's test: "Could a competent engineer reading the current code recover this on their own?" If yes, it is not lore — stop here.
2. **Encode first.** Ask whether a machine could enforce the rule: a type that makes the bad state unwritable, a lint whose error names the fix, or a test that fails when the behavior breaks. When one fits and you are already working in that code, write the check and prove it fails on the violation. A check runs every time; an entry only helps when someone reads it. Then record at most a short entry that keeps the *why* and points at the check with `enforced-by:` — or nothing, when the check's own name and failure message already carry the why. Judgment calls that no check can catch go to step 3 as usual.
3. **Pick the area.** Choose an existing `<area>/`, or create a new one from the templates with its own `pitfalls.md` and `business-rules.md`. When the area is marked core in the README, lean toward recording on a borderline call — core knowledge pays the highest interest.
4. **Pick the file.** A gotcha goes in `pitfalls.md`; a rule or the *why* behind something goes in `business-rules.md`; a topic deep enough to stand alone gets its own `<topic>.md`. Any brand-new file starts with lore-spec's file frontmatter (`area:` + `kind:`) so it stays greppable like the rest of the base.
5. **Dedup.** Scan the target file for an entry that already covers this. When the new knowledge extends an existing entry, update that entry in place and refresh its `updated:`. When it overlaps but says something different, add a separate entry and name the overlap in its body. Merging two entries into one, or replacing an old entry, is the one case to ask the user first.
6. **Write the entry.** Add a `## heading` followed by the one-line meta directly under it: `code:` (the file path, with an optional `→ symbol`), `updated:` (today's date), `status:` `active`, plus `enforced-by:` when a check guards the rule and `term:` when the entry hangs off a glossary term. Then write the body — what it is, why, and what to do; include a concrete example when you can. When the rule has an observable "done right" state, say what that looks like.
7. **Update the index.** If you created a new area or a new file, add it to the Areas table in `docs/lore/README.md`.
8. **Report.** Tell the user what you recorded: the file, the entry heading, a one-line summary, and any check you added. Lore edits are plain text under git, so writing first and reporting after keeps the work moving; the user can ask you to reword or drop any entry.

## Guardrail

Record only what the code can't express — its structure, what a function does, or a fix already visible in git stay out, because that noise drowns out the real lore.

## Note on the date

For the `updated:` value, follow lore-spec's date rule: use a real, known current date or ask the user — never invent or backdate one.
