# Global rules

## Comments, docs and commits
Code explains itself through names and structure. A comment is allowed only where the code needs clarification: behavior a careful reader would not expect, or a technical constraint a refactor must keep. Keep it strictly technical, about ten words or fewer. Never write narration in source code: no story of the bug or the change, no "why this was added", no issue, ticket or PR references, unless the user asks for them. That context goes in the PR description. Write longer explanations of code in a separate Markdown file that mirrors the source path only when the user asks for one.

Commit subjects are imperative. Add a body only for a fact the diff cannot show.

In documentation, plans and PR descriptions, state obligations with RFC 2119 keywords (MUST, SHOULD, MAY); do not use them in code comments or commit subjects.

## Model selection
- Sessions MUST start on Sonnet 5.5 (`/model sonnet`).
- Haiku 5.5 SHOULD be used for: search, file lookup, renames, formatting, boilerplate, simple test generation, log or diff summaries, and read-only subagents.
- Sonnet 5.5 SHOULD be used for: features, bug fixes, refactors within one module, test writing, code review, and routine debugging.
- Opus 5.5 SHOULD be used for: architecture and API design, cross-module refactors, concurrency, security-sensitive code, migrations, and bugs unresolved after two Sonnet attempts.
- Fable 5.1 MAY be used only for long projects that exceed a single session.
- Start one tier lower than expected and escalate only when the result is weak, never for style preferences.
- Subagents MUST NOT inherit Opus by default. Set `model: haiku` or `model: sonnet` in the agent definition, and use Opus only for design review.
- Each task MUST get its own session. Use `/clear` between unrelated tasks and `/compact` before a session passes about half its context.

## Skills
- A procedure of 3 or more steps done twice in a project SHOULD become a skill in `.claude/skills/`, or in `~/.claude/skills/` if shared across projects. Claude MUST NOT create skills for one-off tasks, and MAY mention the opportunity at the end of a task.
- Deterministic steps (formatting, linting, file generation, validation) MUST be a script bundled with the skill.
- Each skill MUST cover one workflow, have a specific description stating when it applies, and keep SKILL.md under 500 lines.

## PRs
1. After creating a PR, Claude MUST run a fresh, independent review of it in a new subagent that has none of the authoring context.
2. Claude MUST address all review feedback, leaving no loose ends: fix each finding, or reply on its thread with the reason it stays as is.
3. Claude MUST merge the PR once it is clean, unless the user says otherwise. Clean means: every finding handled per rule 2, the repo's documented test command passes locally (in a repo without tests, its build, typecheck or lint passes instead), and no merge conflict. A CI check that fails or is still pending blocks the merge, unless the failure is outside the PR: no job step ran (for example, no runner was assigned), or the same check fails on the base branch. Claude MUST name any failure it judged outside the PR in a PR comment before merging.

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- When graphify-out/graph.json exists, use the graph before your first grep, search or source-file read for a codebase question, and put this rule in every subagent prompt that explores code. For a precise structural lookup, run a terse `file:line` command — `graphify def NAME`, `graphify callers NAME` / `graphify callees NAME` (add `--depth 3` for callers of callers), `graphify chain FROM TO`, `graphify importers FILE`, `graphify tests NAME`, or `graphify outline FILE`; `callers` already cross-checks with rg, so do not grep again to confirm. Use `graphify query "<question>"` for a broad question about how a feature spans files. Read raw files only for the lines these commands point to. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. When the answer is under a Markdown heading, `graphify section "<heading>"` prints that section's text, so the .md need not be opened. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
- A committed graphify-out/graph.json is rewritten whole on every build, so a large diff to it in a pull request is expected. Do not flag it as churn or suggest skipping the graph rebuild or its hooks.
