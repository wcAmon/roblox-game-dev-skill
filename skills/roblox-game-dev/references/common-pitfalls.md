# Roblox Studio MCP — Common Pitfalls & Solutions

## Instance Creation

### WeldConstraint Required for Multi-Part Tools
**Problem:** Weapon parts only show Handle when equipped.
**Cause:** Parts not welded to Handle.
**Fix:** Every part in a Tool must have a WeldConstraint with Part0=Handle, Part1=self.

### PivotTo Requires Model (not Folder)
**Problem:** `PivotTo()` errors on Folder instances.
**Cause:** Some Creator Store items are Folders, not Models.
**Fix:** Type-check before calling: `if obj:IsA("Model") then obj:PivotTo(...) end`

### Duplicate Workspace Folders
**Problem:** FindFirstChild returns wrong (empty) folder after Play restart.
**Cause:** Server script creates new folder each Play session; old one persists in Edit mode.
**Fix:** Check `workspace:FindFirstChild("Name")` before creating. Clear children on init.

## Humanoid & Character

### ApplyDescription Fails at Runtime
**Problem:** `Humanoid::ApplyDescription() DataModel was not available`
**Cause:** ApplyDescription needs special DataModel context not available during normal execution.
**Fix:** Use Humanoid NumberValue children instead (BodyHeightScale, BodyWidthScale, etc.)

### HumanoidDescription Invalid Properties
**Problem:** `ShirtAccessory is not a valid member of HumanoidDescription`
**Cause:** Not all HumanoidDescription properties exist in all API versions.
**Fix:** Only set properties that exist. Use pcall for safety, or just skip cosmetic properties for NPCs.

### ForceField Blocks Camera
**Problem:** TPS camera raycast hits ForceField instead of passing through.
**Cause:** SpawnLocation creates ForceField on spawn (default Duration=10s).
**Fix:** Set `SpawnLocation.Duration = 0`.

### Animation Override
**Problem:** Custom Motor6D.C0 changes get overridden each frame.
**Cause:** Roblox's built-in Animate script continuously writes to Motor6D transforms.
**Fix:** None with pure code. Need custom Animation assets uploaded to Roblox.

## Camera & Input

### Mouse Y-Axis Inverted
**Problem:** Camera moves opposite to mouse vertical movement.
**Cause:** Using `pitch + input.Delta.Y` instead of subtracting.
**Fix:** `pitch = pitch - input.Delta.Y * sensitivity`

### Crosshair on Character Head
**Problem:** Crosshair appears on character instead of at screen center target.
**Cause:** Camera uses `CFrame.lookAt(pos, characterPos)` — looks AT character.
**Fix:** `CFrame.lookAt(cameraPos, cameraPos + lookDirection)` — looks FORWARD from offset.

## MCP Tool Gotchas

### execute_luau Context Isolation
**Problem:** Changes made via execute_luau not visible to server scripts during Play.
**Cause:** execute_luau runs in command-bar context, separate from server.
**Fix:** Use RemoteEvents or Attributes for cross-context communication. Verify via console output.

### multi_edit Append on Existing Scripts
**Problem:** Using empty `old_string` on existing script appends content instead of replacing.
**Cause:** Empty old_string means "insert at beginning" for existing scripts.
**Fix:** For new scripts, use `className` param. For existing scripts, always provide specific old_string to replace.

### insert_from_creator_store in Play Mode
**Problem:** Creator Store insert fails during Play.
**Cause:** Studio API restriction.
**Fix:** Always stop Play mode before inserting from Creator Store.

### Console Output Timing
**Problem:** get_console_output doesn't show recent messages.
**Cause:** Console buffer updates may lag.
**Fix:** Wait a few seconds after triggering events before reading console.

## Health & Death System

### HealthChanged vs Died Race Condition (CRITICAL)
**Problem:** Setting `humanoid.Health = 1` in HealthChanged handler doesn't prevent death — Humanoid enters Dead state before handler can react.
**Cause:** When TakeDamage drops HP from low value (e.g., 1) to ≤0, Roblox may commit to Dead state in the same frame before HealthChanged can restore HP.
**Fix:** For DBNO (Down-But-Not-Out) systems, set `MaxHealth = 9999` and `Health = 9999` when entering downed state. Enemy damage (8-25 per shot) is negligible against 9999 HP. Restore original MaxHealth when exiting DBNO.

```lua
-- WRONG: race condition
humanoid.HealthChanged:Connect(function(newHP)
    if newHP <= 0 and canDBNO then
        humanoid.Health = 1 -- too late, Died already queued
    end
end)

-- RIGHT: HP buffer approach
local function enterDBNO(humanoid, data)
    data.originalMaxHP = humanoid.MaxHealth
    humanoid.MaxHealth = 9999
    humanoid.Health = 9999  -- enemies can't kill through 9999 HP
end
```

### ForceField Damage Prevention
**Problem:** Need temporary invincibility on respawn.
**Cause:** Enemies attack immediately when player respawns near combat.
**Fix:** Use `ForceField` instance (built-in Roblox damage prevention):
```lua
local ff = Instance.new("ForceField")
ff.Visible = true
ff.Parent = character
task.delay(3, function() ff:Destroy() end)
```
ForceField automatically blocks all TakeDamage calls. Also restore HP in HealthChanged during invincibility.

### State Reset on Respawn
**Problem:** DBNO downs counter, isDying flag, etc. persist across respawn → instant death loop.
**Cause:** playerData table not fully reset when CharacterAdded fires.
**Fix:** Reset ALL state flags in setupCharacter: `data.downs = 0`, `data.isDying = false`, `data.isDBNO = false`.

### CombatHUD Shows Internal HP (9999)
**Problem:** HP bar shows 9991/9999 during DBNO because CombatHUD reads raw Humanoid.Health.
**Fix:** Check character Attribute before displaying:
```lua
local isDBNO = character and character:GetAttribute("DBNO")
if isDBNO then
    hpText.Text = "0/100"
    return
end
```

## Boss Mechanics

### Boss Phase Transition Timing
**Problem:** Boss phase abilities trigger before phase is fully confirmed.
**Fix:** Check and transition phase BEFORE processing abilities in the same frame:
```lua
local function updateBoss(model, enemy, dt)
    -- 1. Phase transition first
    local newPhase = getBossPhase(humanoid)
    bossPhaseTransition(model, enemy, humanoid, newPhase)
    -- 2. Then abilities (which depend on phase config)
    local phaseConfig = BOSS_PHASES[enemy.bossPhase]
    -- ...
end
```

### Boss Stun Resistance
**Problem:** Boss gets stunned like normal enemies, trivializing the fight.
**Fix:** Boss only slows (WalkSpeed × 0.3) during stun, never stops completely:
```lua
if enemy.typeName == "BOSS" then
    humanoid.WalkSpeed = baseSpeed * 0.3 -- slow, not stop
else
    humanoid.WalkSpeed = 0 -- normal enemies freeze
end
```

## Performance

### High Part Count Models
**Problem:** Creator Store models with 400+ parts cause lag.
**Cause:** Each BasePart has physics and rendering overhead.
**Fix:** Consider using UnionOperation to merge static parts, or replace with simpler models.

### Heartbeat AI Loop
**Problem:** Per-frame AI updates for many enemies causes stutter.
**Cause:** PathfindingService.ComputeAsync is expensive.
**Fix:** Throttle path computation (0.5s+ cooldown per enemy). Only update AI for enemies near players.

## Networking

### Server-Client Data Flow
**Problem:** Client needs enemy state but server owns it.
**Fix pattern:**
- Use Attributes on instances (auto-replicate): `model:SetAttribute("AIState", "CHASE")`
- Use RemoteEvents for one-time actions: damage, shoot, reload
- Config in ReplicatedStorage (both sides read): WeaponConfig, EnemyConfig

### Hit Registration
**Problem:** Client raycasts can be spoofed.
**Fix:** Client sends hit target + weapon name → Server re-validates damage using config → Server applies TakeDamage. Never trust client-sent damage amounts.
