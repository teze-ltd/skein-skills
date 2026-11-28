---
name: skein-organise
description: Use when someone asks you to organise, tidy, structure or make sense of their notes, asks what you can do with their Skein or Obsidian vault, or starts working in a vault for the first time. Explains what Skein is and can do, then a routine to look over the vault and propose improvements (folders to create or rename, colours and icons, notes to file, tags to merge, links to make, boards to map a project), shown as a plan and done only after a yes.
---

# Organising a Skein vault

## What Skein is

Skein is a free, native notes app for Mac and iPhone by Teze Ltd. A vault is an ordinary folder of Markdown files; Skein reads Obsidian vaults as they are. Notes link with `[[wikilinks]]`; Skein keeps a backlink index, a graph, related-note suggestions, unlinked-mention suggestions, a Tidy window for loose ends, saved queries (```skein blocks drawn as tables, lists, boards or calendars), daily notes, templates, version history, folder colours and icons, and boards (JSON Canvas: text, note, picture and web cards, groups, labelled connections).

Everything the person can do to their notes in Skein, and its settings (theme, font, text width, daily notes, history and more, through `skein settings` while Skein is open), you can do with the `skein` command (see the skein-cli skill) or, if you are connected over MCP, with the matching skein tools (`overview`, `tidy`, `folder`, `canvas_add` and so on, each with `dry_run`). Skein's own advice to people is "write first, organise later": links matter more than folders, and organising should make finding and connecting easier, never make the person learn a new system.

## When to use this

- The person asks you to organise, tidy, clean up, structure or "sort out" their notes.
- They ask what you can do with their notes or with Skein.
- You open a vault for the first time for any task: do the survey quietly, finish their task, then offer the two or three most useful improvements in a sentence. Do not reorganise unasked.

## The routine

### 1. Look

```sh
skein overview                 # folders, counts, colours, icons, loose notes, tags, boards, Tidy's counts
skein tidy                     # broken links, unused files, empty notes, shared titles, look-alikes, old tasks
skein tags
skein unresolved               # with "did you mean" suggestions
skein orphans
```

Then read a sample: the notes loose at the top (`skein read`), the biggest folders (`skein notes --folder`), and `skein related` for a few central notes. Look for what the notes are actually about before deciding anything.

### 2. Find what would help

Check each of these. Keep the ones that are real for this vault.

| Look for | Propose |
|---|---|
| Many notes loose at the top | Folders by what they are about (projects, people, areas, reference), using their tags, titles and links to group them. `folder create`, then `move` |
| Folder names that disagree (`proj`, `Projects`, `2024 projects`) | One naming scheme. `folder rename`, `folder move` |
| No colours or icons, or a mix | A small consistent scheme, for example Projects ochre with the projects icon, People plum with people, Reference slate with references, Journal sage with journal. `folder style` |
| Near-duplicate tags (`#Client`, `#clients`, `#client-work`) | Merge into one. `tag rename` |
| A note named in many places but never linked | `link-all` for it |
| Broken links with an obvious target | `relink`, using the suggestion |
| A project or topic spread over many notes | A folder note as its hub (`folder note`), and a board that maps it (below) |
| Notes with status, dates or owners in their text | Properties (`property set`) and a dashboard query block in the hub note |
| Empty notes, files nothing uses | Offer the Trash (`delete`, `tidy trash-unused`); never decide for them |
| Old open tasks | List them; ask which are done (`task done`) |
| Two notes with one title | Rename one so `[[links]]` are not ambiguous |

Leave alone: the daily notes folder, templates, attachments, anything the person has clearly arranged on purpose, and their wording.

### 3. Propose

Write a short plan in plain words, at most seven items, most useful first, grouped as Structure, Look, Links, Clean-up and Boards. For each: what changes, how many notes, and why it helps. Say that nothing changes until they agree and that everything can be undone (`skein history`, `skein log`). Ask which items to do. If they say "all", still confirm anything that moves or deletes.

### 4. Do

For each agreed item: run it with `--dry-run` (or `dry_run: true`), check the plan reaches what you expected, then run it. Never use `mv`, `rm` or hand edits for notes, folders or boards. On exit 3 (refused), stop and ask.

### 5. Report

Say what changed in a few lines, show `skein log --limit 20`, and offer to show a board with `skein open`.

## Boards worth offering

Build boards with `skein canvas` commands, never by writing JSON.

- **Project map.** One group per stage (Ideas, Doing, Done) or per workstream; a note card for each project note inside its group; connections labelled with how they depend ("needs", "feeds"); a text card at the top saying what the project is for.
- **Topic map.** The hub note in the middle; its backlinks and related notes around it as note cards; connections from the hub labelled with the relationship.
- **Weekly review.** Cards for the notes changed this week (`overview` lists recent changes), open tasks as text cards, a group for "Next week".

Layout: cards are 260 by 160; leave about 60 between columns and 40 between rows; put groups in columns 400 or more apart; use colours sparingly and with meaning (one per stage or type). After building, `skein canvas show` to check, and `skein export <board> png` if the person wants a picture.

## Good suggestions to make unprompted, once, briefly

- After creating several notes on one subject: "Shall I link these to each other and add a hub note?"
- When a folder grows past about thirty notes with no subfolders: "Shall I suggest subfolders?"
- When the same broken link appears in several notes: "Shall I point these at the right note?"
- When a person keeps asking where something is: offer a hub note or a board for that area.

Never more than one such offer per reply, and never act on it without a yes.
