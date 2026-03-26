# Roblox Game Architecture Patterns

## Pattern 1: Config-Driven Design

Store all game constants in ModuleScripts under ReplicatedStorage.Shared:

```lua
-- ReplicatedStorage.Shared.WeaponConfig
local WeaponConfig = {}

WeaponConfig.Weapons = {
    M4A1 = {
        slot = 1,
        weaponType = "AssaultRifle",
        damage = 28,
        headshotMult = 1.5,
        rpm = 700,
        magSize = 30,
        reloadTime = 2.0,
        range = 300,
        hipSpread = 0.03,
        adsSpread = 0.01,
        -- ... more stats
    },
}

WeaponConfig.DefaultLoadout = {"M4A1", "BaseballBat"}

function WeaponConfig.getBySlot(slot)
    for name, config in pairs(WeaponConfig.Weapons) do
        if config.slot == slot then return name, config end
    end
    return nil
end

return WeaponConfig
```

**Why:** Both client and server can `require()` the same config. Balance changes are one-file edits. Server validates using the same numbers the client displays.

## Pattern 2: Enemy AI State Machine

Server-side AI with Attributes for cross-context visibility:

```lua
-- States: PATROL → CHASE → ATTACK → DEAD
local function updateEnemy(model, enemy, dt)
    local humanoid = model:FindFirstChildWhichIsA("Humanoid")
    if not humanoid or humanoid.Health <= 0 then
        enemy.state = "DEAD"
        return
    end

    -- Always update visuals (health bar) before early returns
    updateHealthBar(model, humanoid)

    -- Stun check (early return)
    if tick() < enemy.stunUntil then
        humanoid.WalkSpeed = 0
        return
    end

    -- State transitions
    if enemy.state == "PATROL" then
        -- Random patrol, detect player → CHASE
    elseif enemy.state == "CHASE" then
        -- Pathfind to player, in range → ATTACK, lost → PATROL
    elseif enemy.state == "ATTACK" then
        -- Face target, shoot/melee, out of range → CHASE
    end

    model:SetAttribute("AIState", enemy.state) -- visible to client/debug
end

-- Single Heartbeat loop for ALL enemies (not individual coroutines)
RunService.Heartbeat:Connect(function(dt)
    for model, enemy in pairs(enemies) do
        if model and model.Parent then
            updateEnemy(model, enemy, dt)
        else
            enemies[model] = nil
        end
    end
end)
```

**Why:** Single loop is more predictable than coroutine-per-enemy. Attributes let you debug state via execute_luau without touching server context.

## Pattern 3: BillboardGui Health Bars

Create on server (auto-replicates to all clients):

```lua
local bbg = Instance.new("BillboardGui")
bbg.Name = "HealthBar"
bbg.Adornee = head
bbg.Size = UDim2.new(4, 0, 0.4, 0)
bbg.StudsOffset = Vector3.new(0, 2.5, 0)
bbg.AlwaysOnTop = true
bbg.MaxDistance = 80

local bg = Instance.new("Frame")
bg.Size = UDim2.new(1, 0, 1, 0)
bg.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
bg.Parent = bbg

local fill = Instance.new("Frame")
fill.Name = "Fill"
fill.Size = UDim2.new(1, 0, 1, 0) -- 1 = full health
fill.BackgroundColor3 = Color3.fromRGB(0, 200, 0)
fill.Parent = bg

bbg.Parent = head
```

Update fill size based on health percentage:
```lua
local pct = math.clamp(health / maxHealth, 0, 1)
fill.Size = UDim2.new(pct, 0, 1, 0)
-- Green > 60%, Yellow > 30%, Red otherwise
```

## Pattern 4: Hit Feedback with Highlight

```lua
local highlight = Instance.new("Highlight")
highlight.FillColor = Color3.fromRGB(255, 0, 0)
highlight.FillTransparency = 0.3
highlight.OutlineColor = Color3.fromRGB(255, 100, 100)
highlight.Parent = model
Debris:AddItem(highlight, 0.25) -- auto-cleanup
```

**Why:** Highlight affects the entire model without modifying individual parts. Debris handles cleanup so you never leak instances.

## Pattern 5: Spawn System with Weighted Random

```lua
local function getWeightedRandom(weights)
    local total = 0
    for _, w in pairs(weights) do total = total + w end

    local roll = math.random() * total
    local accum = 0
    for name, w in pairs(weights) do
        accum = accum + w
        if roll <= accum then return name end
    end
end

local function getSpawnPosition(config)
    for attempt = 1, 10 do
        local angle = math.random() * math.pi * 2
        local radius = math.random(60, config.spawnRadius)
        local pos = Vector3.new(math.cos(angle) * radius, 30, math.sin(angle) * radius)

        -- Ensure minimum distance from players
        local tooClose = false
        for _, player in ipairs(Players:GetPlayers()) do
            local hrp = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
            if hrp and (hrp.Position - pos).Magnitude < config.minPlayerDist then
                tooClose = true
                break
            end
        end

        if not tooClose then
            -- Raycast to find ground
            local result = workspace:Raycast(pos, Vector3.new(0, -100, 0))
            return result and result.Position + Vector3.new(0, 3, 0) or pos
        end
    end
end
```

## Pattern 6: RemoteEvent Communication

```
Client                          Server
  |                               |
  |-- FireWeapon(weaponName) ---->|  (inform, no response needed)
  |                               |
  |-- HitRegister(hum,wpn,hs) -->|  Server validates & applies damage
  |                               |
  |<-- DamageEffect(model,dmg) --|  Server broadcasts hit effects
  |<-- EnemyDamage(dmg,origin) --|  Server tells client they were hit
```

**Key rule:** Client sends intent + target. Server validates using config data and applies changes. Server broadcasts results to all clients for visual feedback.

## Pattern 7: PathfindingService with Throttling

```lua
local function computePath(enemy, model, targetPos)
    if tick() - enemy.lastPathCalc < 0.5 then return end -- throttle
    enemy.lastPathCalc = tick()

    local path = PathfindingService:CreatePath({
        AgentRadius = 2,
        AgentHeight = 5,
        AgentCanJump = true,
    })

    local ok = pcall(function()
        path:ComputeAsync(model.HumanoidRootPart.Position, targetPos)
    end)

    if ok and path.Status == Enum.PathStatus.Success then
        enemy.waypoints = path:GetWaypoints()
        enemy.currentWaypointIdx = 2 -- skip start
    end
end
```

**Why:** ComputeAsync is expensive. 0.5s throttle prevents frame drops with many enemies. Always pcall because paths can fail silently.

## Pattern 8: Boss State Machine (Nested Phases)

Boss enemies use a two-layer state machine: the outer AI layer (PATROL/CHASE/ATTACK) and an inner phase layer (1/2/3) that unlocks abilities based on HP percentage.

```lua
-- Phase config: what abilities are available at each phase
local BOSS_PHASES = {
    [1] = { hpThreshold = 0.6, chargeCooldown = 999, summonCooldown = 999, slamCooldown = 6 },
    [2] = { hpThreshold = 0.3, chargeCooldown = 12, summonCooldown = 20, slamCooldown = 4 },
    [3] = { hpThreshold = 0.0, chargeCooldown = 8, summonCooldown = 15, slamCooldown = 2.5 },
}

-- Boss data (extends normal enemy data)
enemyData.bossPhase = 1
enemyData.lastCharge = 0
enemyData.lastSummon = 0
enemyData.lastSlam = 0
enemyData.isCharging = false
enemyData.phaseInvincibleUntil = 0

-- Phase detection (runs every frame in updateBoss)
local function getBossPhase(humanoid)
    local pct = humanoid.Health / humanoid.MaxHealth
    if pct > 0.6 then return 1
    elseif pct > 0.3 then return 2
    else return 3 end
end

-- Phase transition with invincibility + visual feedback
local function bossPhaseTransition(model, enemy, humanoid, newPhase)
    if newPhase == enemy.bossPhase then return end
    enemy.bossPhase = newPhase
    enemy.phaseInvincibleUntil = tick() + 0.5 -- brief invincibility
    if newPhase == 3 then
        -- Rage mode: red glow + speed boost
        local glow = Instance.new("Highlight")
        glow.FillColor = Color3.fromRGB(255, 0, 0)
        glow.FillTransparency = 0.5
        glow.Parent = model
        humanoid.WalkSpeed = baseSpeed * 1.5
    end
    bossHPRemote:FireAllClients(humanoid.Health, humanoid.MaxHealth, newPhase)
end
```

**Ability priority:** Charge > Summon > Slam > Normal attack. During charge (`isCharging=true`), skip all other abilities. Boss summon reuses existing SpawnRequest BindableEvent — no new spawn system needed.

**Why:** Nested state machines keep complexity manageable. Phase config tables make it easy to tweak ability cooldowns without touching logic code. Invincibility during transition prevents "one-frame kill" exploits.

## Pattern 9: DBNO (Down-But-Not-Out) System

Intercept player death to create a downed state with bleedout timer and self-rescue:

```lua
-- Server: DBNOSystem
-- Key insight: can't just set Health=1 in HealthChanged (race condition with Died)
-- Solution: HP buffer — set MaxHealth=9999 during DBNO

humanoid.HealthChanged:Connect(function(newHealth)
    if data.isDBNO then return end -- HP buffered at 9999, ignore
    if newHealth <= 0 then
        if data.downs < MAX_DOWNS then
            humanoid.Health = 1       -- prevent immediate Died
            enterDBNO(player, char)   -- sets MaxHealth=9999, Health=9999
        else
            realDeath(player)
        end
    end
end)

-- Bleedout runs in Heartbeat loop, not coroutine
RunService.Heartbeat:Connect(function(dt)
    for player, data in pairs(playerData) do
        if data.isDBNO then
            data.bleedTimer = data.bleedTimer - dt
            if data.bleedTimer <= 0 then realDeath(player) end
        end
    end
end)

-- Real death: restore MaxHP, kill humanoid, notify WaveManager via BindableEvent
local function realDeath(player)
    if data.isDying then return end -- prevent double death
    data.isDying = true
    humanoid.MaxHealth = data.originalMaxHP
    humanoid.Health = 0 -- now actually die
    realDeathEvent:Fire(player) -- WaveManager listens to this
    task.delay(RESPAWN_DELAY, function() player:LoadCharacter() end)
end
```

**Client DBNO UI:**
```lua
-- Greyscale: ColorCorrectionEffect in Lighting
local cc = Instance.new("ColorCorrectionEffect")
cc.Saturation = -0.8 -- desaturated
cc.Parent = Lighting

-- Red pulse: TweenService on overlay BackgroundTransparency (0.5 ↔ 0.85)
-- Timer: large red TextLabel with math.ceil(bleedTimer)
-- Rescue: F key hold → DBNORescue RemoteEvent → server tracks progress
```

**Why:** BindableEvent decouples DBNOSystem from WaveManager. The WaveManager only counts "real deaths" (bleedout expired), not DBNO downs. HP buffer (9999) is the only reliable way to prevent Roblox's Died race condition.

## Pattern 10: Inter-Script Communication Patterns

Three tiers of communication in Roblox:

```
Tier 1: Same context (server↔server)
  └── BindableEvent / BindableFunction in ServerStorage
  └── Example: WaveManager → EnemyAI (SpawnRequest, GetAliveCount, ClearEnemies)
  └── Example: DBNOSystem → WaveManager (PlayerRealDeath)

Tier 2: Cross context (server↔client)
  └── RemoteEvent / RemoteFunction in ReplicatedStorage.Remotes
  └── Example: HitRegister (client→server), DamageEffect (server→client)
  └── Example: BossSpawn/BossHP/BossDeath (server→client, UI updates)

Tier 3: Shared state (read by both sides)
  └── Attributes on instances: model:SetAttribute("AIState", "CHASE")
  └── ModuleScripts in ReplicatedStorage.Shared: WeaponConfig, EnemyConfig
```

**Why:** Tier 1 is invisible to clients (secure). Tier 2 crosses the network boundary. Tier 3 avoids RemoteEvent overhead for frequently-read data. Match communication tier to security and performance needs.
