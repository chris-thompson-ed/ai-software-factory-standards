# AI software factory standards

The standards the AI software factory can apply to a project, one per file in `standards/`.
The factory reads this repository as a standards library (FAC-40): each commit it reads is a
version, and a project applies chosen standards at a pinned version.

## The format

```markdown
# API: API style

One paragraph saying what the standard is for.

## Rules

- **API-1** (blocking) — A rule that stops a change when new code breaks it.
- **API-2** — A rule whose breaks are reported, and recorded as debt in existing code.

## Policy

- merge.method: rebase
```

- The first heading is `# ID: Title`, the ID in capitals (up to 16 characters).
- Each rule's ID starts with the standard's ID: `API-1`, `API-2`… Never reuse a number;
  retire a rule by deleting it, and a new one takes the next number.
- `(blocking)` means a break in code a change adds or alters stops its merge. A break in code
  the change did not touch is recorded as technical debt, to ignore, delay or refactor.
- `## Policy` (optional) lists settings the standard implies.
- Anything else in the file (rationale, examples) is for people and is shown with the standard.

## Changing a standard

Change it by pull request. A project keeps the version it pinned until someone moves it on, so
a stricter rule never surprises a story already under way.
