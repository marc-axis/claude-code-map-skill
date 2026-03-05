# Claude Code Map Skill

A skill for Claude Code that generates and maintains structural index maps of your codebase. Maps list every file with its exported symbols (functions, types, interfaces, constants) so Claude can quickly navigate unfamiliar code.

## Install

Copy the skill file into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/map
curl -o ~/.claude/skills/map/SKILL.md https://raw.githubusercontent.com/marc-axis/claude-code-map-skill/main/SKILL.md
```

## Usage

In any Claude Code session:

- `/map init` — Auto-detect directories and generate maps for the current project
- `/map` — Show the project overview (component list with file/symbol counts)
- `/map frontend` — Load the structural index for a specific component

Maps are stored in `.maps/` in your project root. Add `.maps/` to `.gitignore` if you don't want to commit them.

## What gets generated

- `.maps/config.json` — Which directories to index and what languages
- `.maps/index.md` — Summary table of components, file counts, symbol counts
- `.maps/{component}.md` — Full structural index per component

## Example output

```
## src/lib/api.ts
- fetchSessions(): Promise<Session[]>
- createSession(params: CreateSessionParams): Promise<Session>
- type Session
- (internal) buildUrl(path: string): string
```
