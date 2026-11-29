# Skein for AI apps

Let Claude, ChatGPT, Cursor, Antigravity and other AI apps work in your notes without breaking them.

A vault is a folder of Markdown notes joined by `[[links]]`. An AI that renames `Plan.md` the way it renames any file leaves every `[[Plan]]` in your vault pointing at nothing. Skein's engine renames the note and rewrites every link to it in one step, keeps a version of anything it changes, and answers "what links here" and "what is broken" from an index instead of reading every file. It works on any Obsidian-style vault, and the [Skein](https://skeinnotes.app) app does not need to be open.

## What you can ask

- "File the research above in my vault, linked to my related notes."
- "Organise my Projects folder and give the folders colours." It looks first, proposes a short plan, and changes nothing until you say yes.
- "Map the garden project on a board."
- "Find broken links and fix them."
- "Add a Status column to the table in Budget and sort it by date."
- "Change every bold in this note to italic."
- "What did I work on this week?"

Everything a person does to their notes in Skein, an AI can do: write and edit notes, apply formatting, edit tables, tick tasks, rename tags, link mentions, use templates, create, rename, move, colour and give icons to folders, build boards, and export to PDF, HTML, rich text or PNG.

## Connect it

**The easy way, on a Mac with Skein:** open Skein, go to Settings > Agents and click Connect next to each AI app you use. The first time, Skein asks you to install Skein Tools: [download it](https://github.com/teze-ltd/skein-skills/releases/latest/download/Skein-Tools.dmg), open it and click Install. No Terminal, no password.

**Claude Desktop without the Skein app:** download [Skein.mcpb](https://github.com/teze-ltd/skein-skills/releases/latest/download/Skein.mcpb) and double-click it. Claude shows an install sheet and asks which folder holds your notes.

**From Terminal**, for any of them:

```sh
brew install teze-ltd/tap/skein      # or install Skein Tools, above
skein connect                        # which AI apps are on this Mac, and which reach Skein
skein connect claude-desktop --vault ~/Notes
```

`skein connect` knows Claude Desktop, ChatGPT and Codex (one entry serves the ChatGPT desktop app, Codex CLI and the Codex IDE extension), Claude Code, Antigravity, Gemini CLI, Cursor, VS Code, Cline, Kiro, LM Studio, Windsurf, Hermes, Goose and Raycast. It adds only Skein's entry to the app's settings, keeps a copy of the old file beside it (`<file>.skein-backup`), and installs Skein's skills where the app reads them. `skein connect <app> --remove` takes it out again. Each app then tells you its one next step, such as "Quit Claude and open it again". For any other app that takes an MCP server, `skein connect other --vault <folder>` prints the setup to paste into it.

ChatGPT on the web and on phones can only reach servers on the internet, so it cannot reach a vault on your Mac; use the ChatGPT desktop app.

## Ready-made requests

Apps that show a server's prompts (type `/` in Claude Desktop and Cursor, `/mcp__skein__` in Claude Code) offer six: **What can Skein do?**, **Organise my vault**, **File this in my vault**, **Map a project on a board**, **Weekly review** and **Tidy loose ends**.

## The skills

Agents that read skill folders learn Skein from three skills, which `skein connect` installs for you: `skein-cli` (every command), `skein-markdown` (links, embeds, properties, queries, boards) and `skein-organise` (what Skein is, and a routine to look over a vault and propose improvements as a plan you approve). To install them yourself:

```sh
claude plugin marketplace add teze-ltd/skein-skills     # Claude Code
claude plugin install skein@skein-skills
npx skills add https://github.com/teze-ltd/skein-skills  # Codex, Cursor, Copilot, OpenCode and others
```

## Setting it up by hand (MCP)

`skein mcp` is an MCP server on stdio. The vault and the folders it may write to are set here, by you, not by the model:

```json
{
  "mcpServers": {
    "skein": {
      "command": "/opt/homebrew/bin/skein",
      "args": ["mcp", "--vault", "/Users/you/Notes", "--allow", "Agents"]
    }
  }
}
```

Every command is a tool, except `attach` and `import`: they copy files from elsewhere on your Mac into the vault, which a model connected only through MCP should not be able to do. Exports over MCP go to your Downloads folder.

## Keeping your notes yours

- `--allow Agents` (or "Agents may write in" in Skein's settings) lets writes happen only inside that folder. A rename that would rewrite links in your other notes is refused, and the AI is told to ask you.
- Every write keeps a version first. Skein's Settings > Agents lists what agents changed, with Undo for each change to a note's text; `skein log` and `skein history restore <note>` do the same from Terminal.
- Deletes go to the Trash. There is no permanent delete.
- Agents change Skein's own settings only if you allow it, and each change shows a banner with Undo.

These are guardrails against mistakes, not a lock: an agent with a shell can still edit files with other tools.

## Privacy

`skein` sends nothing anywhere: no account, no analytics, no network code. A note an AI reads goes to that AI's model provider, as anything you paste into it would. With a local model (LM Studio, or Hermes or Goose set up with one) nothing leaves your Mac.

## Licence

The skills and documentation in this repository are MIT licensed (see LICENSE). The `skein` binary and Skein Tools are free to use and redistribute unmodified; they are not open source.

Made by [Teze Ltd](https://skeinnotes.app) in Brighton.
