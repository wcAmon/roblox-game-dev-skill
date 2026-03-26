---
name: roblox-game-dev
description: >
  Guide for developing Roblox games using the official Roblox Studio MCP server.
  Use this skill whenever the user mentions Roblox game development, Roblox Studio MCP,
  building a Roblox game, migrating a game to Roblox, creating NPCs or enemies in Roblox,
  setting up weapons/cameras/movement in Roblox, or any task involving the Roblox Studio
  MCP tools (execute_luau, multi_edit, search_game_tree, etc.). Also trigger when the user
  mentions Luau scripting, Roblox pathfinding, R15 characters, or Creator Store models.
---

# Roblox Game Development with Studio MCP

This skill captures battle-tested patterns for building Roblox games via the official Studio MCP, learned from migrating a full TPS shooter (Babylon.js → Roblox). It covers architecture, tool usage, common pitfalls, and verification strategies.

## MCP Setup

The official Roblox Studio MCP is built into Studio:

```json
{
  "mcpServers": {
    "Roblox_Studio": {
      "command": "/Applications/RobloxStudio.app/Contents/MacOS/StudioMCP"
    }
  }
}
```

Key tools and when to use them:
- **execute_luau**: Run code in Studio. Best for data queries (`return` values), bulk operations, and testing. Remember: runs in plugin/command-bar context, NOT the server script context during Play mode.
- **multi_edit**: Create or edit scripts. Use `className` param only for new scripts. First edit on new script uses empty `old_string`.
- **search_game_tree**: Explore hierarchy. Use `max_depth` to control detail. Default 3 levels.
- **inspect_instance**: Get all properties of a specific instance.
- **script_read/script_grep**: Read and search script contents.
- **insert_from_creator_store**: Insert free models. Only works in Edit mode, NOT during Play.
- **start_stop_play**: Toggle Play mode for testing.
- **get_console_output**: Read runtime errors and print statements.

## Architecture: Server-Authoritative Design

Roblox games should follow server-authoritative architecture:

```
ServerScriptService/
  ├── GameServer (Script)       — weapon distribution, damage validation
  ├── EnemyAI (Script)          — NPC spawning, AI state machine, pathfinding, boss mechanics
  ├── WaveManager (Script)      — wave progression, spawn control, victory/defeat
  ├── InteractableSystem (Script) — destructibles, loot drops, supply crates
  └── DBNOSystem (Script)       — down-but-not-out, bleedout, rescue, respawn invincibility

StarterPlayerScripts/
  └── GameClient (LocalScript)  — entry point
      ├── PlayerController      — movement, sprint, crouch
      ├── CameraController      — TPS camera, ADS, recoil
      ├── WeaponSystem          — shooting, reload, weapon switching
      ├── CombatHUD             — HP, ammo, hitmarker, kill feed, minimap
      ├── WaveUI                — wave state display
      ├── FXSystem              — VFX (muzzle flash, shells, trails) + audio
      ├── BossUI                — boss HP bar, phase transitions
      └── DBNOUI                — DBNO overlay, bleedout timer, rescue prompt

ReplicatedStorage/
  ├── Shared/                   — config ModuleScripts (both sides can read)
  │   ├── WeaponConfig
  │   ├── EnemyConfig
  │   └── WaveConfig
  └── Remotes/                  — RemoteEvents for client↔server

ServerStorage/
  ├── WeaponTemplates/          — Tool instances (cloned to players)
  ├── SpawnRequest (BindableEvent)     — WaveManager→EnemyAI
  ├── GetAliveCount (BindableFunction) — WaveManager→EnemyAI
  ├── ClearEnemies (BindableEvent)     — WaveManager→EnemyAI
  └── PlayerRealDeath (BindableEvent)  — DBNOSystem→WaveManager

StarterGui/
  ├── CrosshairGui              — dynamic crosshair
  ├── WaveGui                   — wave info panel
  ├── CombatHUD                 — battle HUD elements
  └── BossBarGui                — boss HP bar (hidden until boss spawns)
```

**Why this structure matters:** Client handles input and visuals. Server validates damage and runs AI. Config goes in ReplicatedStorage so both sides can read stats. Never trust client-sent damage values — always re-validate on server using config data.

## Critical Patterns and Pitfalls

### 1. Script Context During Play Mode

`execute_luau` (MCP) runs in the **plugin/command-bar context**, which is separate from the server script context during Play mode. This means:
- Changes to instance properties from execute_luau may not be visible to server scripts (and vice versa)
- To test server-side logic, use RemoteEvents or read Attributes set by server scripts
- Print statements from server scripts appear in console output, not in execute_luau returns

**Verification pattern:** Instead of directly modifying values via execute_luau, fire RemoteEvents to trigger server-side actions, then read Attributes or console output to verify results.

### 2. Weapon System (Tool + WeldConstraint)

Roblox weapons must be Tool instances with a Handle part:
- All weapon parts must be WeldConstraint'd to the Handle — otherwise only Handle renders when equipped
- The Handle is the part Roblox attaches to the character's hand
- Add a Muzzle `Attachment` to Handle for muzzle flash and laser origin
- Store ammo state via Tool Attributes (replicate cleanly)

### 3. NPC Creation (R15)

Use `Players:CreateHumanoidModelFromDescription()` for R15 NPCs:

```lua
local desc = Instance.new("HumanoidDescription")
local model = Players:CreateHumanoidModelFromDescription(desc, Enum.HumanoidRigType.R15)
```

**Scaling NPCs:** Do NOT use `humanoid:ApplyDescription()` during runtime — it errors with "DataModel was not available". Instead, use NumberValue children of Humanoid:

```lua
local scaleNames = {"BodyHeightScale", "BodyWidthScale", "BodyDepthScale", "HeadScale"}
for _, name in ipairs(scaleNames) do
    local sv = humanoid:FindFirstChild(name)
    if sv then sv.Value = scaleMult end
end
```

**Body coloring:** Set `part.Color` on all BasePart descendants to differentiate enemy types.

### 4. Camera System (TPS)

For third-person shooter cameras:
- Camera must look **forward** (`CFrame.lookAt(cameraPos, cameraPos + lookDirection)`), NOT at the character — otherwise crosshair sits on the character's head
- Mouse Y-axis: use `pitch - input.Delta.Y` (negative), not positive
- Character offset: shift character left/right of center for over-shoulder view
- ADS: lerp FOV (e.g., 70→45) and offset closer
- Set `UserInputService.MouseBehavior = Enum.MouseBehavior.LockCenter`

### 5. Boss Systems

For boss fights with phase transitions:
- Use **nested state machine**: outer AI (PATROL/CHASE/ATTACK) + inner phase (1/2/3 based on HP%)
- Store phase config in a table: `{ hpThreshold, chargeCooldown, summonCooldown, slamCooldown }`
- Check phase BEFORE processing abilities each frame
- Give 0.5s invincibility during phase transitions to prevent one-frame kills
- Boss stun: slow (WalkSpeed × 0.3) instead of freeze — keeps boss threatening
- Boss summon: reuse existing BindableEvent spawn system — no new spawn logic needed
- Boss UI: separate ScreenGui with RemoteEvents (BossSpawn, BossHP, BossDeath)

### 6. DBNO (Down-But-Not-Out) Systems

**CRITICAL:** Roblox's Humanoid.Died fires in a race condition with HealthChanged. You CANNOT reliably prevent death by setting Health=1 in HealthChanged.

**Working approach:**
1. On HP ≤ 0: set Health=1 (best effort), then immediately set MaxHealth=9999, Health=9999
2. Enemy shots (8-25 dmg) are negligible against 9999 HP — player stays alive
3. Run bleedout timer in Heartbeat loop (30s countdown)
4. On bleedout expire: restore original MaxHealth, set Health=0 → real death
5. Notify WaveManager via BindableEvent (PlayerRealDeath), not Humanoid.Died
6. On respawn: ForceField for 3s invincibility, reset downs counter to 0

**Client effects:** ColorCorrectionEffect (Saturation=-0.8 for greyscale), red overlay with TweenService pulse, F-key self-rescue via RemoteEvent.

### 7. Inter-Script Communication

Three tiers matching security and performance needs:
- **Tier 1 (server↔server):** BindableEvent/Function in ServerStorage — invisible to clients, secure
- **Tier 2 (server↔client):** RemoteEvent in ReplicatedStorage.Remotes — crosses network boundary
- **Tier 3 (shared state):** Attributes on instances + ModuleScripts in ReplicatedStorage.Shared

Use Tier 1 for WaveManager↔EnemyAI (SpawnRequest), DBNOSystem↔WaveManager (PlayerRealDeath). Use Tier 2 for UI updates (BossHP, WaveState, DBNOState). Use Tier 3 for config data and debuggable state (AIState attribute).

### 8. Roblox-Specific Limitations

- **No DirectionalLight** — moonlight/sunlight controlled by `Lighting.ClockTime` and `GeographicLatitude`
- **ForceField from SpawnLocation** — blocks camera raycast. Set `SpawnLocation.Duration = 0`
- **Two-handed grip animation** — cannot be achieved with pure code. Roblox's Animate script overrides Motor6D transforms. Needs custom Animation asset
- **multi_edit append bug** — using empty `old_string` on existing scripts APPENDS instead of replacing. Use execute_luau to truncate if needed
- **Creator Store in Play mode** — `insert_from_creator_store` fails during Play. Stop Play first

### 9. Avoiding Context Explosion

MCP screen_capture returns images that accumulate in context. For routine visual checks, use an external vision agent instead:

```bash
python3 scripts/vision_check.py "question about the scene"
```

This captures the Studio window → compresses to JPEG → sends to Gemini Flash → returns text only (~20 tokens vs ~50KB per screenshot). Reserve MCP screen_capture for critical design decisions only.

Prefer `execute_luau` with `return` for data verification (positions, counts, property values) over screenshots.

### 10. Workspace Folder Duplication

When creating folders via server scripts (e.g., enemy container), always check for existing ones first:

```lua
local folder = workspace:FindFirstChild("Enemies")
if not folder then
    folder = Instance.new("Folder")
    folder.Name = "Enemies"
    folder.Parent = workspace
end
```

Otherwise, stopping and restarting Play creates duplicate folders, and `FindFirstChild` may return the wrong (empty) one.

## Scale Conversion

When migrating from other engines:
- 1 Babylon.js/Unity meter ≈ **3 Roblox studs**
- Roblox default character height: ~5.3 studs (~1.8m)
- Default WalkSpeed: 16 studs/s (~5.3 m/s)
- Sprint: typically 24-28 studs/s

## Task Decomposition Strategy

Break large game development into small, testable phases:
1. **Cleanup & Setup** — lighting, terrain, spawn points
2. **Scene Construction** — ground, roads, buildings (Creator Store models)
3. **Player Character** — movement, camera, sprint, crouch
4. **Weapons** — config data, shooting, reload, switching
5. **Enemy AI** — NPC templates, state machine, pathfinding, health bars
6. **Wave System** — spawn waves, difficulty scaling, BindableEvent interface
7. **HUD/UI** — ammo display, health, hitmarker, damage numbers, minimap
8. **Interactables** — destructibles, loot drops, supply crates, weapon pickups
9. **FX & Audio** — muzzle flash, shells, trails, impact effects, BGM, SoundGroups
10. **Boss Fight** — phase state machine, charge/summon/slam abilities, boss HP bar UI
11. **DBNO & Respawn** — HealthChanged interception, bleedout timer, self-rescue, ForceField

Each phase should be independently testable. Use `get_console_output` to check for errors after each change. Use Attributes on instances to expose internal state for debugging.

## Verification Checklist

After implementing any feature:
1. Check console output for errors (`get_console_output`)
2. Verify instance counts with `execute_luau` + `return`
3. Check property values via `inspect_instance` or `execute_luau`
4. Use vision agent for visual confirmation (not MCP screen_capture)
5. Test interactions via RemoteEvents (not direct execute_luau manipulation)

## Reference Files

For detailed patterns, read:
- `references/common-pitfalls.md` — Extended list of Roblox gotchas with solutions (20+ issues including Health/Died race condition, Boss mechanics, DBNO state management)
- `references/architecture-patterns.md` — 10 detailed architecture patterns with code examples (Config-driven, AI state machine, Boss phases, DBNO system, inter-script communication)
