# swejay skills

Reusable instructions for coding agents. Each folder contains a standalone `SKILL.md`.

## [Show the fix](show-the-fix/SKILL.md)

Ask your agent for before-and-after evidence of a UI bug. The important part is the action after the apparent success. Does the change survive a reload? Can you keep typing after search results arrive?

Copy the `show-the-fix` directory into your project's `.agents/skills/` for Codex or `.claude/skills/` for Claude Code. Alternatively, attach the Markdown file to your agent. The agent needs a working test environment, a browser or simulator, and capture tools. The file contains instructions only.

### Try it

> Use show-the-fix on the Board filter. Click once, type “Mine”, wait for the results, then type “craft for” without clicking again. Record the failure, fix the focus loss locally, and repeat. Verify the query reads “Minecraft for” and only the matching card remains. Return both recordings and the first timestamp where they differ.

Seed a local board with “Minecraft for my friends”, “My Minecraft server” and an unrelated card. Use only data you can safely record. Review recordings before sharing them.
