# ClipClip's Roblox skills

Agent Skills for people who make Roblox games with AI coding assistants (Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI and the others that read `SKILL.md`), and for Roblox Studio's own Assistant.

| Skill | What it does |
|---|---|
| [`launch-roblox-game`](plugins/clipclip/skills/launch-roblox-game/SKILL.md) | The launch checklist for a finished Roblox game, with Roblox's 2026 rules: the checks before release (the first minute, early testers, saving, server-side security), the page Home needs, the 16+ release and Roblox Kids and Select, the first players, week one's numbers and weeks two to four. Your assistant works through it with you, does what it can in your code or in Studio, and gives you the clicks for the rest. |

The same checklist for people, with every source linked: [clipclip.io/guides/roblox-game-launch-checklist](https://clipclip.io/guides/roblox-game-launch-checklist).

## Install

- **Claude Code:** `/plugin marketplace add clipclip-io/skills`, then `/plugin install clipclip@clipclip`.
- **Any agent, through the skills CLI** ([skills.sh](https://skills.sh)): `npx skills add clipclip-io/skills`.
- **By hand:** copy `plugins/clipclip/skills/launch-roblox-game` into your agent's skills folder: `.claude/skills/` (Claude Code), `.agents/skills/` (Codex, Cursor, GitHub Copilot, Gemini CLI, OpenCode, Goose and others), `.cursor/skills/`, `.github/skills/` or `.gemini/skills/`, in your project or in your home folder.
- **Claude apps (claude.ai):** zip the `launch-roblox-game` folder and upload it in Customize, Skills (code execution must be on).
- **Roblox Studio's Assistant:** open Assistant's Skills tab, make a new skill and paste [`SKILL.md`](plugins/clipclip/skills/launch-roblox-game/SKILL.md) as it is (Assistant reads its name and description). If your agent is connected to Studio's MCP server, you can ask it to add the skill to Assistant for you.

Then tell your assistant your game is done and ask what to do next.

## What's inside

One Markdown file. No scripts, no commands, nothing downloaded: it runs nothing and asks for no permissions. Roblox changes its rules often, so every fact carries the date it was checked; a Roblox doc newer than the file wins.

## Who makes it

[ClipClip](https://clipclip.io), the all-in-one marketing platform for Roblox games. The checklist names ClipClip once, in its tools section, as one option beside the free ways to make clips, thumbnails, an icon and a page video, and tells your assistant to say so. ClipClip isn't affiliated with Roblox Corporation.

Corrections are welcome: open an issue or write to support@clipclip.io.

## License

[MIT](LICENSE).
