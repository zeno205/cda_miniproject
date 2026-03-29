# Repository Guidelines

## Project Structure & Module Organization
This repository stores source reference material, extracted documentation content, and project guidance notes.

- `Datasheet.pdf/markdown.md`: primary full-document markdown extraction.
- `Datasheet.pdf/pages/page-*/markdown.md`: per-page extracted text.
- `Datasheet.pdf/pages/page-*/img-*.jpeg`: images extracted from each page.
- `Datasheet.pdf/pages/page-*/hyperlinks.md`: extracted links for pages that include them.
- `project_lecture_transcript.md`: lecture notes/transcript reference.
- `CSD MiniProject Spring 2026_page-*.jpg`: project prompt images.
- `README.md`: top-level project overview and usage context.
- `browserbase-fetch-skill/SKILL.md`: custom agent skill instructions for Browserbase Fetch workflows.
- `browserbase-fetch-skill/references/browserbase_fetch_reference.md`: supporting reference material for the Browserbase Fetch skill.
- `dev_log.md`: running developer log of agent decisions, actions, and outcomes.

Keep new files near related source material (for example, add page-specific artifacts under the matching `page-*` directory).

## Build, Test, and Development Commands
There is no application build pipeline in this repository. Use lightweight validation commands when editing content:

- `rg --files`: list tracked content files quickly.
- `rg "TODO|FIXME" Datasheet.pdf project_lecture_transcript.md`: find unfinished notes.
- `wc -w AGENTS.md`: verify contributor-guide length target.

If you add scripts later, document exact run commands in this section.

## Coding Style & Naming Conventions
Use consistent Markdown and file naming:

- Markdown: `#`/`##` headings, short paragraphs, and clear bullet lists.
- Keep line content readable and avoid unnecessary HTML in `.md` files.
- Page folders use `page-<number>`; extracted images use `img-<index>.jpeg`.
- New documentation files should use lowercase snake_case (example: `integration_notes.md`).

## Testing Guidelines
No automated test framework is currently configured. Perform manual checks:

- Open edited markdown files and verify heading hierarchy and link targets.
- Confirm image references point to existing files in the same page folder.
- For large edits, run a quick grep pass to catch broken placeholders.

## Commit & Pull Request Guidelines
Git metadata is not available in this directory, so follow a simple, explicit convention:

- Commit message format: `docs: <concise change summary>` (example: `docs: refine page-31 extraction notes`).
- Keep commits focused on one logical change set.
- PRs should include: purpose, files changed, and any assumptions about extracted text quality.
- Include screenshots only when visual rendering differences matter (for example, markdown preview issues).

## Agent-Specific Notes
When editing extracted content, preserve source fidelity. Prefer additive clarification in adjacent notes over rewriting technical wording from the datasheet unless an extraction error is confirmed.

For web content access, agents must use only Browserbase Fetch API. Do not use direct browser navigation, generic HTTP clients, or other web-retrieval tools.

If Browserbase Fetch fails for any reason (API error, timeout, auth issue, network failure, invalid response, or any other failure mode), the agent must:
- Stop further web-access attempts immediately.
- Append a timestamped error entry to `browserbase_fetch_errors.log` at the repository root.
- Notify the user that execution stopped due to Fetch failure and reference the logged error.

Agents must maintain `dev_log.md` at the repository root for each task they execute. The log must be append-only and include:
- Timestamp (ISO 8601).
- User request summary.
- Step-by-step actions taken.
- Key decisions and rationale.
- Files created/modified.
- Errors encountered and how they were handled.
- Final status (completed/blocked) and next action if blocked.
