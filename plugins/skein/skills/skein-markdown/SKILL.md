---
name: skein-markdown
description: Use when reading or writing notes in a Skein vault (Skein is a native Mac notes app that reads Obsidian vaults). Covers wikilinks, embeds, highlights and their colours, properties, tags, tasks, daily notes, canvases, and the skein query block.
---

# Skein's Markdown

Skein notes are plain `.md` files. Skein reads an Obsidian vault as it is, so the same syntax works in both apps. Write notes that read well as plain text.

## Links

| Written | Means |
|---|---|
| `[[Note]]` | link to the note titled Note (the file name without `.md`) |
| `[[Note\|shown text]]` | the same link, showing other words |
| `[[Note#Heading]]` | link to a heading in it |
| `[[Note#Heading\|shown text]]` | both |
| `[[Folder/Note]]` | the note at that path; use it only when two notes share a title |
| `![[Note]]`, `![[Note#Heading]]` | embed the note, or one section of it |
| `![[photo.png]]`, `![[photo.png\|300]]` | embed a picture, optionally at a width |

A link resolves by title, not path. When several notes share a title, the one nearest the linking note wins (same folder, then the parent folder). A link to an `aliases:` name reaches the note too. Titles cannot contain `/ \ : # | [ ]`.

## Properties

YAML between `---` lines at the very top of the file:

```markdown
---
status: active
due: 2026-12-05
tags: [project, client]
aliases: [The plan, Q4 plan]
---
```

Change one property with `skein property set`, so the rest of the block (comments, key order) stays as the person wrote it.

## Tags, tasks, highlights

- Tags: `#tag` in the text or `tags:` in properties; nested as `#work/admin` (a search for `tag:work` finds it).
- Tasks: `- [ ] open` and `- [x] done`.
- Highlights: `==highlighted==`, yellow by default. Obsidian's coloured highlights (an emoji just inside the marks, such as `==🔴text==`) are read and shown in that colour.
- Mermaid diagrams in ```mermaid blocks. Maths in `$...$` and `$$...$$`.

## Daily notes

`Daily/YYYY-MM-DD.md` by default (older entries may sit at the vault root). Use `skein daily append`, which makes the note when it does not exist.

## Queries

A ```skein block is a saved question about the vault. Skein draws it as a table, list, board or calendar. `skein query --note <note>` runs the first one in a note.

````markdown
```skein
from: Projects
tags: client
where: status = active and due < 2026-12-31
sort: due asc
as: table
columns: title, status, due
```
````

| Line | Values |
|---|---|
| `from:` | a folder |
| `tags:` | every tag listed must be present |
| `where:` | `=` `!=` `>` `<` `>=` `<=` `contains`, or `empty` / `not empty` after the field (`due empty`), joined with `and` / `or` |
| `sort:` | a field, then `asc` or `desc`; several separated by commas |
| `limit:` | a number |
| `as:` | `table`, `list`, `board`, `calendar` |
| `columns:` | fields to show; `title` and any property |
| `group:` | the field a board groups by |
| `date:` | the field a calendar places notes by |

Every line is optional. An empty block lists every note.

## Canvases

`.canvas` files are JSON Canvas boards (Obsidian's format). A card that shows a note names it by vault path. `skein rename` and `skein move` update those cards. Edit the JSON by hand only when asked.

## Folders Skein uses

`attachments/` for pasted files and `templates/` for templates, unless the person has chosen others. Skein keeps nothing of its own inside the vault: no `.skein` folder, no index files.
