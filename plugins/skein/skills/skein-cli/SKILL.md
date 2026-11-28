---
name: skein-cli
description: Use whenever you work in a Skein or Obsidian-style Markdown vault and need to rename, move or delete a note, find backlinks, broken links or orphans, search, run a skein query, or add to the daily note. Use the skein command instead of mv, rm, or reading every file.
---

# Working in a vault with the `skein` command

A vault is a folder of Markdown files joined by `[[wikilinks]]`. The files are plain text, but the links are not: rename `Plan.md` with `mv` and every `[[Plan]]` in the vault is dead. Finding them again means reading every note. The `skein` command uses the same engine as the Skein app, so it renames a note **and** rewrites every link to it in one step. It answers questions about links (backlinks, broken links, orphans) from an index, without you reading the files. The Skein app does not need to be open.

## Check it is there

```sh
skein --version
```

If it is missing, suggest the person installs it (`brew install teze-ltd/tap/skein`, macOS 14 or later). You can still read and edit note text with your normal file tools meanwhile. For renames, moves and deletes, tell the person instead of doing them by hand.

## Which vault

`skein` finds the vault in this order: `--vault <folder>`, then `$SKEIN_VAULT`, then the nearest folder above the current one that has an `.obsidian` folder, then the current folder. It refuses the home folder and `/`. If you are not sure, pass `--vault`.

## Output

When output does not go to a terminal (your case), it is JSON: compact, keys sorted, one object. Errors go to stderr as JSON too, `{"error": "...", "message": "...", "candidates": [...]}`.

| Exit | Meaning | What to do |
|---|---|---|
| 0 | Done | |
| 1 | Failed, or done in part (`notReached` lists notes iCloud had not downloaded) | Report it to the person |
| 2 | Not found, or the name fits several notes | Use a path from `candidates` |
| 3 | Refused: outside the folders you may write to, or it would overwrite | **Stop and ask the person.** Do not work around it. |
| 64 | Usage | Run `skein help` |

## Naming a note

Use the vault path (`Projects/Plan.md` or `Projects/Plan`), the title (`Plan`), an alias, or the link as written (`"[[Plan|the plan]]"`). When two notes share a title, skein refuses and lists both. Pass the path.

## Reading

```sh
skein read "Plan"                    # text, properties, tags
skein search "kafka streams" --context --limit 10   # ranked; matches carry FILE line numbers
skein search "tag:recipes path:Kitchen chicken"
skein backlinks "Plan"               # who links here, with the lines
skein links "Plan"                   # what it links to; "resolves": null means broken
skein mentions "Plan"                # notes that name it without linking
skein related "Plan"                 # nearby in the graph, with the reason
skein orphans | skein deadends | skein unresolved
skein tidy                           # broken links, unused files, empty notes, shared titles, look-alikes, old tasks
skein tags
skein query "where: status = active
sort: due asc
columns: title, due"                 # or: skein query --note "Projects Dashboard"
skein daily read                     # or --date 2026-11-28
skein notes --folder Projects
```

`unresolved` gives a `suggestion` when exactly one note has a close name. Offer it to the person rather than fixing it yourself unless asked.

## Writing

Every write keeps a version of each file it changes first, and is recorded in `skein log`. **Run a rename, move or delete with `--dry-run` first** when you are not sure what it reaches. The plan lists every note whose links will be rewritten.

```sh
skein rename "Plan" "Roadmap" --dry-run
skein rename "Plan" "Roadmap"        # file renamed, every [[Plan]], [[Plan#x|y]], ![[Plan]], [[Folder/Plan]] rewritten
skein move "Roadmap" "Archive/2026"  # path-style links rewritten; title links already follow
skein delete "Old idea"              # to the Trash, never permanent; lists links that will break
skein create "Meeting 28 Nov" "First line" --folder Inbox
skein append "Plan" "- [ ] call the printer"
skein prepend "Plan" "Summary first"           # lands under the properties block
skein daily append "- 14:00 sent the quote"
skein property set "Plan" status active
skein property remove "Plan" draft
```

For long text, pass `-` and pipe it in: `printf '%s\n' "$TEXT" | skein append "Plan" -`. skein reads standard input only when you pass `-`.

## Undo

```sh
skein log --limit 10                 # what skein changed
skein history list "Plan"            # versions kept before each change
skein history restore "Plan"         # back to the newest kept version (the restore is itself undoable)
skein history restore "Plan" 1795000000
```

For a rename, restore the notes whose links changed, then rename back.

## Rules

1. Never rename, move or delete a note with `mv`, `rm` or a file tool. Use skein, so the links follow. If skein is not installed, tell the person what you would rename and why.
2. Exit 3 means the person has limited where you may write (`SKEIN_ALLOW`, `--allow`). Do not retry with a wider `--allow`, unset the variable, or edit the files another way. Ask.
3. Do not create a note whose title another note already has. The reply warns you when that happens. Two notes with one title make `[[Title]]` links ambiguous.
4. Keep the person's words. Append and prepend rather than rewriting a whole note, unless asked.
5. After a batch of changes, show the person `skein log` or say what changed.
