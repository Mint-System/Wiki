---
commit_ref: bc5efc55345802230799b96932b9d84842f90209
title: "Complete kind and section metadata"
author: "Janik von Rotz <login@janikvonrotz.ch>"
session_id: 01a2845e-7c83-72f4-b6db-6abb24a23266
action: implement
state: completed
date_completed: 2026-12-17
harness: pi
provider: mistral
model: deepseek-v4-1-flash-1017
sandbox:
input_tokens: 264064
output_tokens: 42635
kind: template
section: meta
---

# Complete kind and section metadata

Note: @Clanker refers to the "ai agent" (you) who is working on this prompt file.

@Clanker when working on this prompt file, make sure to:

- Read the `AGENTS.md` to get an understanding of the project
- Read task section and prepare a list of todos

@Clanker When task is completed set frontmatter state to review. If you have access to session info add token count and session id. Prompt the author to verify the results.

## Task

I have a Obsidian base `bases/WIP Entries Missing Metadata.base` that lists 144 entries that have no kind and/or no section in the frontmatter.

Please set the fields for these entries. There are no clear rules when a selected section is to be used. The pupose of kind is based on Diátaxis.

You can look up other entries and derive the kind / section selection from them.

## Worklog

Set `kind` and/or `section` for all 142 entries that were listed as missing metadata.

Approach:

- Derived the `kind` taxonomy from `Standard für Dokumentationssysteme.md` (Diátaxis: `tutorial`, `howto`, `reference`, `explain`).
- Derived the `section` vocabulary from the 24 values already in use (`process`, `organisation`, `service`, `dev`, `infrastructure`, `communication`, `tool`, `product`, `policy`, `term`, `blog`, `vendor`, `methodology`, `template`, `meta`, `handbook`, `contact`, `project`, `guide`, `account`, `training`, `specification`, `technology`, `hardware`).
- Classified every entry by inspecting its body and by matching comparable entries (e.g. `Nginx.md` → `reference`/`dev`, `Firefox.md` → `reference`/`tool`, `Mint Cloud.md` → `reference`/`project`).

Result:

- 141 files changed, additions only (no content removed).
- Existing non-empty `kind`/`section` values were preserved; only genuinely missing fields were added.
- 52 files with an empty `---\n---` frontmatter block were filled in place instead of getting a second block.
- `Terraform mit Hetzner.md` had no frontmatter at all; a block was created.
- No new `section` values were introduced (the initially proposed `security` section was dropped in favour of the established `term`/`product`/`dev` sections).
- No entries remain with a missing `kind` or `section`.

Verification: `npx prettier --check` passes and `npm run prepare-docs` builds successfully.

Follow-up (author reported 5 files left):

Re-queried the base with `obsidian base:query path="bases/WIP Entries Missing Metadata.base" format=paths`, which is the authoritative source. It returned 5 files that the filesystem scan had missed or that were still invalid:

- `Philosophie.md`, `Odoo Module mithilfe von KI entwickeln.md` — had a literal empty `kind:` value, so `kind.isEmpty()` still matched.
- `Odoo Documents - Nextcloud.md`, `The Odoo Ecosystem.md` — these have an empty frontmatter block followed by a second `---` in the body; the first pass injected the fields into the body instead of the frontmatter. Repaired.
- `Template Solution.md` — a template with a nested frontmatter block inside a code fence; the fields had landed in the body. Repaired.
- `prompt.md` — this task file itself is in scope of the base; tagged `kind: template` / `section: meta`.

`.obsidian/app.json` was changed by the Obsidian CLI (added `prompt` to `userIgnoreFilters`) and has been reverted, so `prompt.md` stays in the base scope.

Final state: the base query returns no entries. The two files that still fail `prettier --check` (`Template Solution.md`, `Odoo Module mithilfe von KI entwickeln.md`) fail on pre-existing body formatting, confirmed by checking their HEAD versions.

Please verify the assignments, especially the `section` choices for the Odoo environment notes (`Odoo Demoumgebung`, `Odoo Testumgebung`, `Odoo Produktionsumgebung` → `project`), the terminology entries, and the `prompt.md` tagging.

## Follow-up: empty entries

Added `bases/WIP Entries Without Content.base`, which lists notes whose body is empty. Bases cannot test body content (`file.content` and `file.frontmatter` are `null`), so the view filters on `file.size <= 50` and excludes notes that only exist as link stubs (`website` or `repository` set) plus `templates/`. This boundary was calibrated against a body scan and matched it exactly.

Wrote placeholder content for the 19 `Rolle` entries that had none: a one-line description plus a link to `[[Steuerungskreis]]`. `Rolle Technischer Leiter-in` is `kind: reference`; the rest are `explain`. All are `section: organisation`.

Note: the Obsidian desktop app was running with the `obsidian-git` plugin during this work, so the working tree could change between commands. Three notes (`Lizenzmanagement mit Odoo`, `N8N Handbook`, `Marketing-Kommunikation & Verkauf`) were restored from `HEAD` after appearing as deletions; the author then removed them deliberately.

Remaining empty entries: `Odoo Demoumgebung`, `Odoo Produktionsumgebung`, `One Time Password Authentication`, `Prozesse Beratung - Optimierung`, `Prozesse Marketing - Testimonials`, `Strategien`.

@Clanker If author confirms results set frontmatter state to completed, otherwise to cancelled. Update frontmatter fields and if you have access to session info update token count. Finally, update the changelog with the most important changes.
