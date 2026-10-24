# Repository Guidelines

## Project Structure & Module Organization
- This repo is a plain **Obsidian vault**: Markdown notes plus a few local attachments (PDF/PNG/DOCX).
- Main areas: `computer/`, `productivity/`, `personal/`, `work/`, `rough_notes/`, `external_dumps/`, `anki/`.
- `personal/` currently contains `diary/`, `letby/`, `maths/`, `languages/`, and `law/`.
- Many general notes still live at the vault root; treat that as valid existing structure and do not move notes between root and folders unless explicitly asked.
- Anki exports live in `anki/YYYY-MM-DD/` (date-based subfolders).
- Scratch work lives in `rough_notes/` (don’t treat as curated unless explicitly asked).
- Keep attachments next to the note that references them (e.g., `personal/letby/Baby C floor.png` linked via `![[Baby C floor.png]]`).
- `.obsidian/` is editor config; avoid committing machine-specific state unless intentional.

## Coding Style & Naming Conventions
- Markdown: hierarchical headings, hyphen bullets, and fenced code blocks with language hints (e.g., ```bash).
- Directories: lowercase with underscores (already normalized).
- Files:
  - Daily notes: `personal/diary/YYYY-MM-DD.md`
  - Everything else: short, descriptive titles (spaces allowed). Avoid renaming files to preserve backlinks.
- Notes: prefer **atomic concept notes** (one main idea per note). Avoid creating mixed-topic notes (e.g., “LLM (shell pipes)”)—instead add a section to an existing concept note and link out to other concepts.
- Note length: keep notes brief enough to read in one sitting, roughly 1–2 screens of text as a soft guideline.
- When asked to incorporate new info, distill it into short, atomic updates and link out rather than expanding a note into a long mixed topic.
- Anki cards should be atomic (one fact per card).
- Prefer synthesis over summary: capture heuristics, stances, and hard-won info; avoid re-writing easy-to-find neutral facts.
- Linking philosophy:
  - **Concepts** → empty notes as stable anchors (e.g., `Go (programming language).md`).
  - Prefer Obsidian `[[wikilinks]]` for concepts so ideas stay linkable and discoverable.
  - Do **not** automatically create placeholder/stub notes for every linked concept; only create new concept notes when explicitly asked or when the concept is central to the current work.
  - **Properties/states** → tags (e.g., `#todo`, `#draft`, `#archive`, `#source`).
  - Tags: check `Tags.md` before inventing new tags; if a new tag is needed, document it there.
  - AI-assisted writing: tag notes written primarily by an AI assistant with `#ai-written` (and treat as rough until verified/edited).
  - Division of labour: you decide what matters (selection); the assistant focuses on translation (remove fluff, restructure, rephrase) rather than inventing importance hierarchies.
  - What to capture: prefer notes that encode your own heuristics/stances and information that is hard to look up again; avoid Wikipedia-style neutral facts that are easy to re-find.
  - Respect intentional edits: if you delete or change something on purpose, don’t “fix” it by reintroducing the old content; ignore unrelated changes unless explicitly asked.

## Google Tasks
- Use `gtasks-md view` to view Google Tasks in Markdown format.
- Google Tasks is only for things where something real goes wrong if they are not done. Concrete wording, usefulness, or an admin notification alone does not make something a task.
- Ideas, optional improvements, experiments, and ongoing routines belong in Obsidian, in notes reachable from `Ideas.md` or an area index.
- Apply the test from [[TaskSetup]]: “If I never do this, will something real break?” If no, it belongs in Obsidian; if unclear, ask rather than assume a commitment.

## Testing Guidelines
- Manual checks only: open the note(s) in Obsidian and confirm headings render, code blocks format, and links/embeds resolve.

## Commit & Pull Request Guidelines
- Commit messages:
  - Bulk sync: `vault backup: YYYY-MM-DD HH:MM:SS`
  - Focused edits: short, imperative (e.g., `add tag system`, `fix broken links`)
- Keep commits scoped; avoid mixing unrelated areas (especially `personal/diary/` with refactors).
- **Never discard changes without asking**: do not run `git restore`, `git checkout -- <file>`, `git reset`, or similar on files the user didn’t explicitly ask you to revert. If unrelated edits are present, ask whether to keep them, split them into a separate commit, or discard them.

## Security & Privacy
- Don’t commit credentials or private third‑party data. Redact sensitive details. Avoid large binaries unless necessary.
