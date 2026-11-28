# Skein for agents

Let Claude Code, Codex, Cursor and other agents work in your notes without breaking them.

A vault is a folder of Markdown files joined by `[[links]]`. An agent that renames `Plan.md` with `mv` leaves every `[[Plan]]` in your vault pointing at nothing. `skein` is the engine from [Skein](https://skeinnotes.app), the native Mac notes app, on the command line. It renames a note and rewrites every link to it in one step. It answers backlinks, broken links and orphans from an index instead of reading every file, and it keeps a version of anything it changes. The Skein app does not need to be open, or even installed. It works on any Obsidian-style vault.

What a person does in Skein, an agent can do with `skein`: write and edit notes, apply formatting the way the Format menu does, edit tables (add a column, sort, set a cell), tick tasks, tag and rename tags, link mentions, use templates, create, rename, move, colour and give icons to folders, build boards (cards, groups, labelled connections, colours, shapes), and export to PDF, HTML, rich text, Markdown or PNG with the app's own renderers. `skein help` lists it all.

This repository holds:

- **Agent skills** (`plugins/skein/skills`): `skein-cli` teaches an agent every command; `skein-markdown` teaches Skein's Markdown (links, embeds, properties, queries, boards); `skein-organise` tells the agent what Skein is and gives it a routine to look over a vault and propose improvements (folders, colours and icons, tags, links, boards) as a plan you approve before anything changes.
- **Releases**: the signed, notarised `skein` binary for macOS 14 or later (Apple silicon and Intel).

## Install the command

```sh
brew install teze-ltd/tap/skein
skein --version
```

Or download `skein-<version>-macos.zip` from [Releases](https://github.com/teze-ltd/skein-skills/releases), unzip it, and put the `skein` folder somewhere permanent with `skein/skein` on your `PATH` (the maths fonts for PDF export sit beside the binary).

## Install the skills

**Claude Code**

```sh
claude plugin marketplace add teze-ltd/skein-skills
claude plugin install skein@skein-skills
```

**Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode and others**

```sh
npx skills add https://github.com/teze-ltd/skein-skills
```

Or copy the folders in `plugins/skein/skills/` into your agent's skills folder (`~/.claude/skills`, `~/.codex/skills`, `~/.agents/skills`).

## Use it from a chat app (MCP)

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

## Keeping your own notes yours

- `--allow Agents` (or `SKEIN_ALLOW=Agents:Inbox` in the agent's environment) lets writes happen only inside those folders. A rename that would rewrite links in your other notes is refused, and the agent is told to ask you. Flags can narrow the environment's limit, never widen it.
- Every write keeps a version first. `skein history restore <note>` puts it back.
- `skein log` lists everything the command changed.
- Deletes go to the Trash. There is no permanent delete.
- `--dry-run` shows what a rename, move or delete would touch.

These are guardrails against mistakes, not a lock: an agent with a shell can still edit files with other tools.

## Privacy

`skein` sends nothing anywhere. It has no account, no analytics and no network code. A note an agent reads goes to whichever AI model that agent uses, so point it at what you are happy to share.

## Licence

The skills and documentation in this repository are MIT licensed (see LICENSE). The `skein` binary is free to use and redistribute unmodified; it is not open source.

Made by [Teze Ltd](https://skeinnotes.app) in Brighton.
