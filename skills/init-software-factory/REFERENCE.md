# Initialization reference

## Discovery and approval

The selected directory is the scope, not an invitation to scan other projects.
Confirm a `.git` entry at that root using filesystem inspection, not Git.
A `.git` file is valid for a linked worktree; do not follow its pointer outside
the selected scope. If the root cannot be established, ask the user.
Record initial contents of files you may edit so unrelated work stays intact.

Discover only the files needed to establish:

| Topic | Evidence |
|---|---|
| Instruction hierarchy | `.github/copilot-instructions.md`, scoped `.github/instructions/`, existing `AGENTS.md`/other harness guidance |
| Product and docs | README, documentation index, product brief, architecture, specs, ADRs, runbooks |
| Stack and package boundaries | Manifests, lockfiles, workspace declarations, source/test layout, runtime declarations |
| Real commands | Setup/start/check documentation, task definitions, existing wrappers, CI jobs |
| Risk and delivery | Release docs, sensitive paths, code ownership, review policies |

Do not infer a runtime from one lockfile or execute a command because its name
looks familiar. Never inspect credentials or secret-value files; use documented
configuration examples and names. Do not run deployment, migration, destructive,
or Git-invoking scripts. Obtain approval before running safe project checks.

For an empty/undocumented project, ask about purpose, intended stack, and a first
feature only if a real feature spec is requested. If the owner declines, propose
draft docs with explicit unknowns and blocked executable readiness.

Before any target write, propose the file map, substantive edits, missing decisions,
and planned safe checks. A preview ends there. Approval covers only the proposed
scope; new conflicts or consequential decisions require further approval.

## Rendering and merging

Templates are structures to tailor, not defaults to copy blindly.

1. Replace every `{{UPPER_SNAKE_CASE}}` token. Use observed facts or owner decisions.
   Otherwise state `Not configured` or `Unknown - requires owner decision`, naming
   the missing fact and consequence. Do not leave substitutions in output.
2. Keep future-content prompts only inside clearly labeled feature/ADR templates.
   Do not fabricate an approved feature, accepted ADR, or successful operation.
3. Resolve documentation references to the selected file map. Markdown links are
   relative to the containing file; commands/source paths are worktree-root
   relative unless explicitly labeled otherwise.
4. Keep `.github/copilot-instructions.md` concise. Explicitly identify which docs
   and approved spec Copilot must read; ordinary docs are not automatically loaded.
   Preserve existing harness files without creating competing copies.
5. Keep one canonical command catalog, including purpose, exact command, working
   directory, prerequisites, and observed status. `{{VERIFIED_COMMAND_TABLE}}`
   can render as a link to that catalog rather than a duplicate table.
6. Preserve stronger existing rules, including a lower retry limit. Adapt or omit
   conflicting template text rather than leaving contradictory defaults alongside
   an instruction to "prefer stricter policy."
   Render `{{RETRY_POLICY}}` from the existing policy; if absent, propose a bounded
   retry limit for approval instead of inventing an accepted project rule.
7. Reuse an existing README navigation section. When proposing updates, add only
   missing project links/setup details; never wholesale-replace the README.
8. Reuse existing CI and checks. Do not generate a generic `npm test`, wrapper,
   workflow, or runtime. Missing required checks are readiness gaps; any follow-up
   test/build infrastructure needs separate approval.

For new factory-specific Copilot guidance, use:

```text
<!-- software-factory:begin -->
...
<!-- software-factory:end -->
```

Existing compatible guidance can remain outside the markers. Do not duplicate it
inside. Markers identify scope, not permission to reset user edits.
If markers are duplicated or malformed, ask before repairing them.

On repeat invocation, inspect current content and propose only genuinely missing
pieces. Do not churn wording, dates, numbering, or formatting; preserve changes
inside markers too. A substantive refresh requires an explicit proposal/approval.
A fully initialized project yields no edits.

## Verification and readiness

- Confirm intended files exist, new local links resolve, and substitutions are
  complete. Reusable feature/ADR prompts are intentional, not rendered facts.
- Compare touched files with their initial contents using file/diff tools, not
  Git. Preserve unrelated work and report only changes made in this invocation.
- Check that discovered policies remain consistent and acceptance criteria map
  to observable evidence rather than agent self-approval.
- Run only approved, safe existing checks. Report `Passed`, `Failed`, `Not run`
  with reason, or `Not configured`. Reading CI is not evidence that CI passed.
- Treat absent behavioral/acceptance coverage as an explicit limitation even
  when a syntax check passes.
- Keep human scope approval and human merge/release control. Report server-side
  protections/permissions `Not verified`; do not fetch or change settings here.
- Preserve a no-op rerun: do not modify files merely to record another invocation
  or a new command execution date.

Conclude with created/updated/reused files, outstanding decisions, check results,
and one verdict:

| Verdict | Meaning |
|---|---|
| `Scaffold ready; verification passed` | Approved scaffolding complete, all configured required checks actually passed; name coverage limitations. |
| `Scaffold ready; verification not run` | Approved scaffolding complete, configured checks not executed; explain why. |
| `Scaffold draft; required decisions/checks missing` | Product/stack decisions or required verification are absent. |
| `Initialization blocked` | Policy conflicts or failed required checks prevent a usable setup; name blockers. |

None of these claims that access controls or release gates are enforced.
Suggest a first bounded spec-to-PR task only when the project is ready for it.

## Sources

- [Copilot skills and supported locations](https://docs.github.com/en/copilot/concepts/customizations/agent-skills)
- [Copilot CLI skills, reload, and invocation](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)
- [Repository instruction formats](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions)
- [Start with the harness](https://github.com/addyosmani/factory/blob/main/ADVICE.md)
