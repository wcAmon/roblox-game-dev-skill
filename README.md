# Roblox Game Development - Claude Code Plugin

A Claude Code plugin/skill for developing Roblox games using the official Roblox Studio MCP server. Based on battle-tested patterns from migrating a full TPS survival shooter (Babylon.js → Roblox).

## What's Included

- **SKILL.md** — Main skill guide: MCP setup, server-authoritative architecture, 10 critical patterns & pitfalls, task decomposition strategy
- **references/common-pitfalls.md** — 20+ Roblox gotchas with solutions (Health/Died race condition, GUI click interception, context isolation, etc.)
- **references/architecture-patterns.md** — 10 detailed architecture patterns with Luau code examples (AI state machine, Boss phases, DBNO system, inter-script communication, etc.)

## Installation

### As a Claude Code Plugin

```bash
# Clone to your Claude plugins directory
git clone https://github.com/wcAmon/roblox-game-dev-skill.git ~/.claude/plugins/roblox-dev
```

### As a Standalone Reference

You can also just read the markdown files directly for Roblox development patterns.

## Key Topics Covered

| Topic | Description |
|-------|-------------|
| Studio MCP | execute_luau, multi_edit, search_game_tree, context isolation |
| Server-Authoritative | Damage validation, AI on server, RemoteEvent patterns |
| Enemy AI | State machine (PATROL→CHASE→ATTACK), pathfinding throttling |
| Boss System | Nested phase state machine, charge/summon/slam abilities |
| DBNO | Health/Died race condition fix (HP buffer approach) |
| Weapons | Tool + WeldConstraint, bloom/recoil, server-validated hits |
| Camera | TPS camera, ADS, UI mode cursor toggle |
| Campaign | Mission config, objective tracking, DataStore persistence |
| Multiplayer | Co-op HP scaling, Ping system, BindableEvent communication |
| UI Patterns | ProximityPrompt lobbies, GUI Active flag, overlay click-through |

## Trigger Keywords

This skill activates when you mention:
- Roblox game development, Roblox Studio MCP
- Building/migrating a Roblox game
- NPCs, enemies, weapons, cameras in Roblox
- Luau scripting, R15 characters, Creator Store
- execute_luau, multi_edit, search_game_tree

## License

MIT
