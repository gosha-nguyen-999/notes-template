# Notes Format

This file describes the conventions of a **Notes Editor** repository for AI agents and other tools that read or edit these notes.

## Pages and nesting

- Every page is a UTF-8 markdown file with a `.md` extension and LF (`\n`) line endings, ending in a trailing newline.
- A page `X.md` can have child pages stored inside a folder `X/` beside it, to any depth:
  - `Work.md`
  - `Work/Week 1.md`
  - `Work/Week 1/Meeting notes.md`
- Always keep a matching `X.md` beside any folder `X/` that holds child pages.
- Non-`.md` files outside reserved folders are ignored by the app and left untouched.

## Page name rules

Every path segment (the file name without `.md`, and every parent folder name) must follow these rules:

- Stored in Unicode **NFC**.
- Must not be empty or whitespace-only.
- Must not contain `\`, `/`, `:`, `*`, `?`, `"`, `<`, `>`, `|`, or control characters (`U+0000`–`U+001F`).
- Must not start with a dot (`.`).
- Must not end with a dot (`.`) or a space.
- Must not be a Windows reserved device name (case-insensitive): `CON`, `PRN`, `AUX`, `NUL`, `COM1`–`COM9`, `LPT1`–`LPT9`.
- Must be at most **255 UTF-8 bytes** including `.md` (252 bytes for the page title).
- Siblings under the same parent must not have names that differ only in letter case.

## Toggles

Toggle blocks use HTML `<details>` and `<summary>` tags, each on its own line, with blank lines around the inner content so Markdown renders properly in both Notes Editor and GitHub:

```markdown
<details>
<summary>Toggle title</summary>

Content inside the toggle.

</details>
```

- Use `<details open>` for a toggle that starts open by default.
- Toggles may be nested inside other toggles.
- Avoid other HTML tags — the app renders non-toggle HTML as plain text.

## Checkboxes and lists

- Unchecked item: `- [ ] Task`
- Checked item: `- [x] Done`
- Use spaces for nested lists (default `listIndent` is `2`; check `.notes-editor/settings.json` if customised).

## Reserved folders

Do **not** create, edit, or delete files inside:

- `.notes-editor/` (app settings and per-device sync entries)
- `.trash/` (deleted pages kept for 30 days)

## Quick notes (`Inbox.md`)

Quick captures are appended to the end of `Inbox.md` (at the repository root, or inside `captureFolder` if configured in `.notes-editor/settings.json`) as bullet items starting with `- `.
