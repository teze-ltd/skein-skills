---
name: skein-cli
description: Use whenever you work in a Skein or Obsidian-style Markdown vault. The skein command does what a person can do in the Skein app and keeps links intact. Rename, move, delete; edit, format, tables, tasks, tags, links, templates; folders (create, rename, move, colour, icon); boards (canvas cards, groups, connections); search, queries; exports to PDF, HTML, rich text or PNG. Use it instead of mv, rm, hand-edited canvas JSON or reading every file.
---

# Working in a vault with the `skein` command

A vault is a folder of Markdown notes joined by `[[wikilinks]]`, plus boards (`.canvas`, JSON Canvas). The files are plain text, but the links are not: rename `Plan.md` with `mv` and every `[[Plan]]` is dead. The `skein` command runs the Skein app's own engine, so a rename rewrites every link, a folder move carries its links and board cards along, and questions about links (backlinks, broken links, orphans) come from an index. The Skein app does not need to be open.

Anything a person does to notes, boards and folders in the Skein app, `skein` does too. If you are about to edit Markdown syntax or canvas JSON by hand, check below first: there is almost always a command.

## Check it is there

```sh
skein --version     # 0.1.3 or later for everything below
```

Missing: suggest `brew install teze-ltd/tap/skein` (macOS 14 or later). Without it, read and edit note text with your file tools, but do not rename, move or delete notes by hand; tell the person what you would do.

## Which vault, and output

`--vault <folder>`, else `$SKEIN_VAULT`, else the nearest folder above with `.obsidian`, else the current folder. Output is JSON when it does not go to a terminal (your case). Errors are JSON on stderr: `{"error", "message", "candidates"}`.

| Exit | Meaning | What to do |
|---|---|---|
| 0 | Done | |
| 1 | Failed, or done in part (`notReached`) | Tell the person |
| 2 | Not found, or the name fits several | Pick from `candidates` and retry |
| 3 | Refused: read-only, outside the folders you may write to, a private folder, or it would overwrite | **Stop and ask.** Never work around it |
| 64 | Usage | `skein help` |

Name a note by path (`Projects/Plan.md`), title (`Plan`), alias, or `[[link]]`. A board the same way (`"Roadmap"` finds `Roadmap.canvas`).

## Look first

```sh
skein overview            # folders (counts, colour, icon), loose notes, tags, boards, Tidy's counts, recent changes
skein notes --folder Projects
skein read "Plan"         # text, properties, tags
skein search "kafka streams" --context      # ranked; tag: and path: filter
skein backlinks "Plan"    skein links "Plan"    skein mentions "Plan"    skein related "Plan"
skein orphans    skein deadends    skein unresolved    skein tidy
skein tags    skein tasks --open    skein template list
skein query "where: status = active
sort: due asc"            # or: skein query --note "Dashboard"
skein canvas show "Roadmap"
skein goal "Chapter 1"    # words and writing goal
```

## Change notes

Every write keeps a version first and is logged. Add `--dry-run` to see the plan. **Do that before anything that touches more than one file.**

```sh
skein create "Meeting 28 Nov" "First line" --folder Inbox
skein create "Call with Ana" --template Meeting --answer "Who=Ana"   # template questions: --answer Label=value
skein append "Plan" "- [ ] call the printer" --under "Tasks"          # end of that section
skein prepend "Plan" "Summary first"                                  # under the properties
skein replace "Plan" "old sentence" "new sentence"                    # exact text; --all for every match
skein write "Plan" -                                                  # whole body from stdin; properties kept
skein property set "Plan" status active      skein property remove "Plan" draft
skein task done "Plan" 12                    # line numbers from skein tasks
skein tag add "Plan" client    skein tag remove "Plan" draft    skein tag rename old-tag new-tag
skein link "Meeting 28 Nov" "Plan"           # its first mention becomes the link, or [[Plan]] is added
skein link-all "Plan"                        # every unlinked mention of Plan, linked
skein relink "Notes" "Old name" "Plan"       # point a broken link at the right note
skein capture "rang the printer"             # a timestamped line in today's daily note
skein daily append "- 14:00 sent the quote"
skein template insert "Plan" "Project"       skein template save "Plan" "Project"
skein goal "Chapter 1" 2000
skein attach ~/Desktop/photo.png --to "Plan" # copied into attachments/, embedded
skein rename "Plan" "Roadmap"                # file renamed, every link rewritten
skein move "Roadmap" "Archive/2026"
skein delete "Old idea"                      # to the Trash, never permanent
```

### Formatting and tables, the way the app's Format menu does them

```sh
skein format "Plan" bold --at "launch date"          # bold italic underline strikethrough highlight code clear
skein format "Plan" highlight --at "risk" --color red
skein format "Plan" heading2 --at "Next steps"       # paragraph heading1..6 bullet numbered task quote codeblock
skein format "Plan" bold --at "launch date" --remove
skein restyle "Plan" bold italic                     # every bold run italic; --under "Section" for one part
skein table list "Budget"
skein table add-column "Budget" "Supplier" "Leaf & Co" "Bean Bar"   # heading, then a value per row
skein table add-row "Budget" "Cake" "4"
skein table set "Budget" 2 Price 11                  # row from 1 under the header; column by number or heading
skein table sort "Budget" Price --desc     skein table align "Budget" Price right
skein table delete-row "Budget" 3   (also delete-column, move-row, move-column; --table N when a note has several)
skein table new "Plan" Name Role --under "Team"
```

## Folders

```sh
skein folder create "Projects/Alpha"
skein folder rename "Projects/Alpha" "Beta"      # path links, board cards, colour and history follow
skein folder move "Projects/Beta" "Archive"
skein folder style "Projects" --color sage ideas # colour 1-6 or clay ochre sage steel plum slate; icon by name; reset
skein folder note "Projects"                     # the note that opens with the folder
skein folder trash "Old"                         # with every note in it; lists links that will break
```

Icons: folder, inbox, archive, reading, drafts, work, people, company, numbers, money, ideas, projects, journal, done, starred, media, references, private.

## Boards (canvas)

```sh
skein canvas new "Launch plan" --folder Projects
skein canvas add "Launch plan" text "# Goal
Ship by Friday" --color sage --shape pill
skein canvas add "Launch plan" note "Plan" --near "Goal"         # a card for a note, beside another card
skein canvas add "Launch plan" file "attachments/sketch.png" --caption "First sketch"
skein canvas add "Launch plan" link https://example.com --x 600 --y 0 --width 300
skein canvas connect "Launch plan" "Goal" "Plan" --label "depends on" --ends arrow
skein canvas group "Launch plan" "Goal" "Plan" --label "Week 1" --color plum
skein canvas set "Launch plan" "Week 1" --x 0 --y 400           # a group moves with its cards
skein canvas set "Launch plan" "Goal" --content "# Goal
Ship by Monday"
skein canvas order "Launch plan" back "Week 1"
skein canvas connection "Launch plan" <id> --ends both          # ids from canvas show
skein canvas disconnect "Launch plan" <id>    skein canvas remove "Launch plan" "Goal"
```

A card is named by its id (from `canvas show`), its note's title, a group's label, a link's address or a text card's first line. New cards go to the right of everything unless you give `--x --y` or `--near`. A card is 260 by 160 unless you say. Leave about 60 between cards and 40 between rows; a group adds 28 around its cards.

## Saving your own work into the vault

When you have written something for the person (research, a summary, meeting notes, a plan), put it in their vault as a note, filed the way they file things:

1. `skein overview` (if you have not yet) to see their folders and tags. Pick the folder where such a note belongs (Research, Projects/<name>, Inbox); create one only if nothing fits.
2. `skein import markdown research.md --folder Research` for a file you wrote, or `skein create "Kafka research" - --folder Research < research.md`. Give it a title that says what it is; check `skein notes` that no note has that title.
3. Properties and tags the vault already uses: `skein property set "Kafka research" source agent`, `skein tag add "Kafka research" research`.
4. Connect it: `skein related` and `skein search` for notes on the same subject, then `skein link "Kafka research" "Kafka Streams"`; `skein link-all "Kafka research"` if other notes already name it.
5. If the person keeps daily notes, `skein capture "Added [[Kafka research]]"`.
6. Pictures you made: `skein attach chart.png --to "Kafka research"`.
7. Tell the person where it went (`skein open "Kafka research"` shows it in Skein).

## Skein's settings

```sh
skein settings                                  # every setting an agent may change, its values, and (Skein open) its current value
skein settings get text-width
skein settings set theme paper text-width wide  # Skein applies it and shows the person a banner with Undo
```

Skein must be open on this vault: the App Store app keeps its settings to itself, so skein asks it through the vault, and if nothing answers in a few seconds the command says so and changes nothing. Change settings only when the person asks, or as one item of a plan they agreed to.

## In and out

```sh
skein export "Plan" pdf --out ~/Desktop          # pdf html markdown rtf; a board: pdf png. Default: Downloads
skein import markdown ~/Downloads/Bear --folder "From Bear"     # a folder, a .zip, or one .md file; or: import notion export.zip
skein tidy trash-unused --dry-run                # files no note uses, to the Trash
skein open "Plan"                                # show it to the person in Skein
```

## Undo

```sh
skein log --limit 10
skein history list "Plan"        skein history restore "Plan"     # the restore is undoable too
```

Boards keep versions too. For a rename, restore the notes whose links changed, then rename back.

## Rules

1. Never rename, move or delete notes or folders with `mv`, `rm` or file tools, and never edit `.canvas` JSON by hand. Use skein, so links and cards follow.
2. Exit 3 means the person limited where you may write. Do not widen `--allow`, unset `SKEIN_ALLOW`, or go round it. Ask.
3. Some folders are private: skein leaves them out of every answer and says "(private)" where a link goes into one. Never open, list or search them with other tools (`cat`, `ls`, `grep`, file readers), and never edit `.skein/agents.json`. The person set that in Skein; respect it.
4. Before a change that touches several files (a folder move, a tag rename, link-all, a reorganisation), run it with `--dry-run`, show the person the plan, and wait for a yes.
5. Do not give a note a title another note already has; the reply warns you if you do.
6. Keep the person's words: prefer append, replace and format over rewriting a whole note.
7. After a batch, show `skein log` or say what changed.
8. To organise a vault, or when the person asks what you can do with their notes, follow the skein-organise skill.
