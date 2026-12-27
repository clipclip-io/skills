# ClipClip's Roblox skills

Agent Skills for people who make Roblox games with AI coding assistants (Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI and the others that read `SKILL.md`), and for Roblox Studio's own Assistant.

| Skill | What it does |
|---|---|
| [`make-roblox-game`](plugins/clipclip/skills/make-roblox-game/SKILL.md) | From no idea to a first version on Roblox: what's rising on Roblox's charts, three game ideas and your pick, a one-page plan with the smallest first version, building it piece by piece in Roblox Studio through its own MCP server, the tests that catch what AI-written code gets wrong (saving, phones, cheating), and the first version on Roblox. |
| [`launch-roblox-game`](plugins/clipclip/skills/launch-roblox-game/SKILL.md) | The launch checklist for a finished Roblox game, with Roblox's 2026 rules: the checks before release (the first minute, early testers, saving, server-side security), the page Home needs, the 16+ release and Roblox Kids and Select, the first players, week one's numbers and weeks two to four. Your assistant works through it with you, does what it can in your code or in Studio, and gives you the clicks for the rest. |

The same steps for people, with every source linked: [how to make a Roblox game](https://clipclip.io/guides/make-roblox-game-with-ai) and [the launch checklist](https://clipclip.io/guides/roblox-game-launch-checklist).

## Install

- **Claude, the apps and Claude Code:** add [the ClipClip plugin from Claude's directory](https://claude.ai/customize/plugins/id/4e89550b-c30a-4e6b-a721-db1c0da7768a%40anthropic-plugin-directory?via=directory). It holds both checklists.
- **Claude Code, from this repository:** `/plugin marketplace add clipclip-io/skills`, then `/plugin install clipclip@clipclip`.
- **Any agent, through the skills CLI** ([skills.sh](https://skills.sh)): `npx skills add clipclip-io/skills`.
- **By hand:** copy the folders in `plugins/clipclip/skills` into your agent's skills folder: `.claude/skills/` (Claude Code), `.agents/skills/` (Codex, Cursor, GitHub Copilot, Gemini CLI, OpenCode, Goose and others), `.cursor/skills/`, `.github/skills/` or `.gemini/skills/`, in your project or in your home folder.
- **Roblox Studio's Assistant:** open Assistant's Skills tab, make a new skill and paste a `SKILL.md` as it is, one skill each (Assistant reads its name and description). If your agent is connected to Studio's MCP server, you can ask it to add the skill to Assistant for you.

Then ask for a Roblox game idea you can finish, or tell your assistant your game is done and ask what to do next.

## What's inside

One Markdown file each. No scripts, no commands, nothing downloaded: the checklists run nothing and ask for no permissions. Roblox changes its rules often, so every fact carries the date it was checked; a Roblox doc newer than the file wins.

At three steps, the checklists use ClipClip's connector, https://mcp.clipclip.io/claude, if you've connected it: optional, with a free ClipClip account. It reads what's rising on Roblox today, checks any Roblox game's page, and makes the clips and runs the Roblox ads of your own game. What it sends and what ClipClip keeps are in [the plugin's README](plugins/clipclip/README.md). It's in Claude's directory of connectors; for another assistant: [the ClipClip MCP](https://clipclip.io/mcp).

## Who makes it

[ClipClip](https://clipclip.io), the all-in-one marketing platform for Roblox games. Each checklist names ClipClip as one option beside the free ways to make clips, thumbnails, an icon and a page video, and tells your assistant to say who makes it. ClipClip doesn't build games, and isn't affiliated with Roblox Corporation.

Corrections are welcome: open an issue or write to support@clipclip.io.

## License

[MIT](LICENSE).
