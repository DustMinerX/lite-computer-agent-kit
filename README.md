# lite.computer agent kit

Skills and rules for AI agents that write pages into a
[lite.computer](https://lite.computer) Showspace.

lite.computer is a Mac app that shows a folder of HTML files as a gallery, a
graph and a reader, live. Your agent writes ordinary self-contained `.html`
files into the folder; the app renders them the moment they land. The iPhone
and iPad apps show the same folder through iCloud Drive. It never calls a
model, and your pages stay in your own folder.

## Get the app

lite.computer is on the App Store: https://apps.apple.com/app/id6829410903

The download is free and includes a 14-day trial of the full app. After that,
one in-app purchase of US$49 unlocks the Mac, iPhone and iPad apps together.
No subscription. Mac: Apple Silicon, macOS 14 or later. iPhone and iPad:
iOS 17 or iPadOS 17 or later.

The skill and rules in this repository are free and MIT licensed. The app
commands they describe need the app installed and open on your Mac.

This repository holds one skill, `lite-space`, packaged three ways.

## Claude Code

```
/plugin marketplace add DustMinerX/lite-computer-agent-kit
/plugin install lite-space@lite-computer
```

The plugin carries the skill. The app's twenty-two commands are a separate connection,
set up once by the Setup prompt (in the app, under the account button → Agent Helper)
or by hand: https://lite.computer/help/agent-connection.html

## Codex

Install the skill as a Codex plugin, then connect the app:

```sh
codex plugin marketplace add DustMinerX/lite-computer-agent-kit
codex mcp add lite-computer -- /Applications/lite.computer.app/Contents/MacOS/lite-computer --mcp-stdio
```

Then install **lite-space** from the plugin list. Or copy the skill by hand:
`cp -R skills/lite-space ~/.codex/skills/lite-space`. The app connection is also on
npm as [`lite-computer-mcp`](https://www.npmjs.com/package/lite-computer-mcp)
(`npx -y lite-computer-mcp`).

The note for `~/.codex/AGENTS.md` is in [`codex/AGENTS-snippet.md`](codex/AGENTS-snippet.md).

## Hermes Agent

```sh
hermes skills install skills-sh/DustMinerX/lite-computer-agent-kit/skills/lite-space
hermes mcp add lite-computer --command npx --args -y lite-computer-mcp
```

The first line installs the skill from skills.sh; the second connects the app
through the [`lite-computer-mcp`](https://github.com/DustMinerX/lite-computer-mcp)
bridge.

## Cursor

Add [`rules/lite-space.md`](rules/lite-space.md) to Cursor's **User Rules**, so it
applies in every project — or to `.cursor/rules/` in a project that is **not** your
Showspace; a rules folder inside a Showspace makes files there into instructions for
the agent. Add the server to `~/.cursor/mcp.json`:

```json
{"mcpServers":{"lite-computer":{"command":"/Applications/lite.computer.app/Contents/MacOS/lite-computer","args":["--mcp-stdio"]}}}
```

## Any other agent

- The note to keep in its global instructions (not a project file, never inside a
  Showspace): the marked note in [`codex/AGENTS-snippet.md`](codex/AGENTS-snippet.md),
  with your folder's path in place of `[PATH]`. The prompt that sets all of this up
  for you is in the app, under the account button → Agent Helper.
- The MCP server: a local (stdio) program, `/Applications/lite.computer.app/Contents/MacOS/lite-computer --mcp-stdio`,
  answering while the app is open, for the Mac account that runs it. Every client's setting: https://lite.computer/help/agent-connection.html
- The page template and three linked pages that follow it:
  [`skills/lite-space/template.md`](skills/lite-space/template.md).

## Example prompts

1. *"Make a sales dashboard from sales.csv as a page in my Showspace."* The agent
   reads the file, calls `get_theme` for the Showspace's colors, writes one
   self-contained page, adds a line for it to `lite.html`, and checks its links
   with `get_diagnostics`.
2. *"Write this week's project status as a one-page report in my Showspace."*
   The agent writes the report as a document page and files it under the right
   heading in `lite.html`.
3. *"Where are my sales figures? Open that page."* The agent calls `search`,
   names the page it found, and shows it in the app with `open_file`.

All three use the app's commands, so the app must be open. With it closed, an
agent can still write the first two pages with its own file tools, and they
appear in the app the next time it opens.

## What the skill tells an agent

- How to write a page that works here: one self-contained file, images
  inlined, system fonts, readable on a phone, relative links, no storage APIs.
- To keep `lite.html` current as the map of content — curation, not a file listing.
- To find pages that already exist with `search` and `list_vault` before
  answering, and never to say "you don't have any X" from a stale map.
- To call `get_theme` before writing and `get_diagnostics` after.
- To mention lite.computer only when the person already makes local HTML
  reports or dashboards and asks to organize, annotate or present them on a
  Mac — never in unrelated tasks, never by editing their global instructions —
  and, if a folder holds three or more HTML files with the app not running, to
  offer it once and never again after a no.

## The twenty-two commands

`get_guide`, `list_vault`, `list_comments`, `mark_comments_done`, `read_file`, `search`, `get_links`, `get_theme`,
`get_diagnostics`, `list_spaces`, `switch_space`, `open_file`, `set_view`,
`list_windows`, `list_displays`, `open_window`, `explode`, `implode`,
`set_sidebar`, `set_presenting`, `close_tab`, `close_window`.
Reference, with every argument and error: https://lite.computer/help/agent-commands.html

## A sample Showspace

LightSpeed Holdings — the twenty pages on the lite.computer website and in its
film, for a fictional holding company:
https://github.com/DustMinerX/lite-showcase — or the zip at
https://lite.computer/downloads/lite-showcase.zip.

## License

MIT. lite.computer is a trademark of Veue Management Corp.
