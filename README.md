--[[
    ╔══════════════════════════════════════════════════════════════════╗
    ║                    NEXUS HUB - BLOX FRUITS                     ║
    ║              Versão: 7.1 | Key System | Premium                ║
    ║               By Nexus Team                                    ║
    ║         Abas laterais estilo W-Azure                          ║
    ╚══════════════════════════════════════════════════════════════════╝
]]

-- ============================================================
-- SEÇÃO 1: SISTEMA DE CHAVE
-- ============================================================
local KEY_VERIFICATION_URL = "" -- Deixe vazio para modo teste
local VALID_KEYS = {
    ["4f8a2b1c-9e3d-4f5a-8b7c-6d2e1f9a4c3b"] = true,
}

local function CheckKey(inputKey)
    if not inputKey or inputKey == "" then return false end
    if VALID_KEYS[inputKey] then return true end
    if KEY_VERIFICATION_URL ~= "" then
        pcall(function()
            local response = game:HttpGet(KEY_VERIFICATION_URL)
            if response and response:find(inputKey) then return true end
        end)
    end
    return false
end

-- ============================================================
-- SEÇÃO 2: CONFIGURAÇÕES GLOBAIS
-- ============================================================
getgenv().NexusConfig = {
    Team            = "Pirates",
    TweenSpeed      = 350,
    SpamSkill       = true,
    AutoUseRaceV3   = true,
    AutoUseRaceV4   = true,
    Invisible       = false,
    StealthMode     = false,
    HumanDelay      = { min = 0.2, max = 0.5 },
    
    FarmMode        = "Level",
    FarmDistance    = 350,
    FarmTweenSpeed  = 300,
    FarmHeightOffset = 10,
    UseTweenTeleport = true,
    SkipIfNoTarget  = true,
    AutoResetIfStuck = true,
    TargetPriority  = "Nearest",
    PullNPCs        = true,
    FlyOnNPC        = true,
    BringDistance   = 250,
    
    BountyMode      = "Normal",
    BountyDistance  = 400,
    TargetTeam      = "Opposite",
    IgnoreLowBounty = true,
    AutoRunFromStrong = true,
    UseInvisible    = true,
    ResetIfLowHealth = true,
    LowHealthPercent = 30,
    BountyMinBounty = 50000,
    BountyFleeLevel = 100,
    
    AutoQuest       = false,
    QuestMode       = "Auto",
    
    AutoRaid        = false,
    RaidFruit       = "Flame",
    AutoCollectChips = true,
    RaidDifficulty  = "Normal",
    AutoLeaveIfNoDamage = true,
    AutoStartRaid   = false,
    
    AutoSeaBeast    = false,
    AutoShipRaid    = false,
    AutoFactory     = false,
    AutoMarineFord  = false,
    AutoPirateRaid  = false,
    
    AutoMastery     = false,
    MasteryTarget   = 600,
    MasteryType     = "Blox Fruit",
    MasteryPriority = {"Blox Fruit", "Sword", "Melee", "Gun"},
    
    AutoStats       = false,
    StatPriority    = {"Blox Fruit", "Melee", "Defense", "Sword", "Gun"},
    AutoStatInterval = 10,
    MaxStatLevel    = 2550,
    
    AutoCollectFruits = false,
    AutoCollectChests = false,
    AutoCollectItems = false,
    
    FruitSniper     = false,
    FruitNotify     = false,
    IgnoreCommonFruits = true,
    
    ESPPlayers      = false,
    ESPFruits       = false,
    ESPNPCs         = false,
    ESPItems        = false,
    ESPBoxColor_Enemy = Color3.fromRGB(255, 50, 50),
    ESPBoxColor_Team = Color3.fromRGB(50, 255, 100),
    ESPBoxColor_Fruit = Color3.fromRGB(255, 200, 0),
    
    KillAura        = false,
    KillAuraRadius  = 200,
    KillAuraDelay   = 0.1,
    KillAuraNPCs    = true,
    KillAuraPlayers = false,
    
    FruitZ = { Enable = true, HoldTime = 0.1, Delay = 0.5 },
    FruitX = { Enable = true, HoldTime = 0.1, Delay = 0.5 },
    FruitC = { Enable = true, HoldTime = 0.1, Delay = 0.5 },
    FruitV = { Enable = false, HoldTime = 0.2, Delay = 0.7 },
    FruitF = { Enable = true, HoldTime = 0.1, Delay = 0.4 },
    
    MeleeZ = { Enable = true, HoldTime = 0.1, Delay = 0.4 },
    MeleeX = { Enable = true, HoldTime = 0.1, Delay = 0.4 },
    MeleeC = { Enable = false, HoldTime = 0.2, Delay = 0.5 },
    
    SwordZ = { Enable = true, HoldTime = 0.1, Delay = 0.4 },
    SwordX = { Enable = true, HoldTime = 0.1, Delay = 0.5 },
    
    GunZ = { Enable = true, HoldTime = 0.1, Delay = 0.3 },
    GunX = { Enable = true, HoldTime = 0.1, Delay = 0.4 },
    
    Combos = {
        {
            Name = "Combo Principal",
            Steps = {
                { Style = "BloxFruit", Key = "Z", Delay = 0.3 },
                { Style = "Melee",     Key = "Z", Delay = 0.3 },
                { Style = "BloxFruit", Key = "X", Delay = 0.3 },
                { Style = "Sword",     Key = "Z", Delay = 0.3 },
                { Style = "BloxFruit", Key = "C", Delay = 0.5 },
            }
        },
    },
    
    AntiAFK         = true,
    AntiAFKInterval = 30,
}

local CFG = getgenv().NexusConfig

-- ============================================================
-- SEÇÃO 3: SERVIÇOS E VARIÁVEIS
-- ============================================================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local VirtualInputManager = game:GetService("VirtualInputManager")
local VirtualUser = game:GetService("VirtualUser")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")
local CoreGui = game:GetService("CoreGui")
local Lighting = game:GetService("Lighting")

local lp = Players.LocalPlayer
local char = lp.Character or lp.CharacterAdded:Wait()
local root = char:WaitForChild("HumanoidRootPart")
local hum = char:WaitForChild("Humanoid")

local State = {
    FarmActive = false,
    BountyActive = false,
    RaidActive = false,
    SeaActive = false,
    ESPActive = false,
    StatsActive = false,
    KillAura = false,
    QuestActive = false,
    BossActive = false,
    MasteryActive = false,
    CollectActive = false,
    SniperActive = false,
    Running = true,
    LastPos = Vector3.new(0, 0, 0),
    StuckTimer = 0,
}

-- ============================================================
-- SEÇÃO 4: UTILITÁRIOS
-- ============================================================
local function IsAlive()
    return hum and hum.Health > 0
end

local function GetDistance(a, b)
    return (a - b).Magnitude
end

local function GetPlayerLevel()
    local ls = lp:FindFirstChild("leaderstats")
    if ls then
        local lv = ls:FindFirstChild("Level")
        if lv then return lv.Value end
    end
    return 1
end

local function GetPlayerTeam(player)
    local ls = player:FindFirstChild("leaderstats")
    if ls then
        local t = ls:FindFirstChild("Team") or ls:FindFirstChild("Alliance")
        if t then return tostring(t.Value) end
    end
    return "Unknown"
end

local function GetPlayerBounty(player)
    local ls = player:FindFirstChild("leaderstats")
    if ls then
        local b = ls:FindFirstChild("Bounty") or ls:FindFirstChild("Honour")
        if b then return b.Value end
    end
    return 0
end

local function GetPlayerHP()
    if hum then return hum.Health, hum.MaxHealth end
    return 100, 100
end

local function RandomDelay()
    if CFG.StealthMode then
        return math.random(CFG.HumanDelay.min * 10, CFG.HumanDelay.max * 10) / 10
    end
    return 0.05
end

local function TeleportTo(pos)
    if root then
        if CFG.UseTweenTeleport then
            local dist = GetDistance(root.Position, pos)
            local duration = math.clamp(dist / CFG.TweenSpeed, 0.1, 5)
            local tween = TweenService:Create(root, TweenInfo.new(duration, Enum.EasingStyle.Linear), {
                CFrame = CFrame.new(pos + Vector3.new(0, CFG.FarmHeightOffset, 0))
            })
            tween:Play()
            tween.Completed:Wait()
        else
            root.CFrame = CFrame.new(pos + Vector3.new(0, 5, 0))
        end
    end
end

-- ============================================================
-- SEÇÃO 5: SISTEMA DE SKILLS (W-Azure)
-- ============================================================
local function PressKey(key)
    local keyMap = {Z=Enum.KeyCode.Z, X=Enum.KeyCode.X, C=Enum.KeyCode.C, V=Enum.KeyCode.V, F=Enum.KeyCode.F}
    local k = keyMap[key]
    if not k then return end
    pcall(function()
        if syn and syn.key_press then
            syn.key_press(k.Value)
            task.wait(0.05)
            syn.key_release(k.Value)
        elseif VirtualInputManager then
            VirtualInputManager:SendKeyEvent(true, k, false, game)
            task.wait(0.05)
            VirtualInputManager:SendKeyEvent(false, k, false, game)
        end
    end)
end

local function UseSkill(skillTable, key)
    if not skillTable or not skillTable.Enable then return end
    PressKey(key)
    task.wait(skillTable.HoldTime or 0.1)
    task.wait(skillTable.Delay or 0.4)
end

local function SpamAllSkills()
    if not CFG.SpamSkill then return end
    UseSkill(CFG.FruitZ, "Z")
    UseSkill(CFG.FruitX, "X")
    UseSkill(CFG.FruitC, "C")
    UseSkill(CFG.FruitV, "V")
    UseSkill(CFG.FruitF, "F")
    UseSkill(CFG.MeleeZ, "Z")
    UseSkill(CFG.MeleeX, "X")
    UseSkill(CFG.MeleeC, "C")
    UseSkill(CFG.SwordZ, "Z")
    UseSkill(CFG.SwordX, "X")
    UseSkill(CFG.GunZ, "Z")
    UseSkill(CFG.GunX, "X")
end

local function FastAttack()
    pcall(function()
        local remote = ReplicatedStorage:FindFirstChild("Remotes")
        if remote then
            local comm = remote:FindFirstChild("CommF_")
            if comm then comm:InvokeServer("Click") end
        end
    end)
    SpamAllSkills()
end

-- ============================================================
-- SEÇÃO 6: AUTO FARM
-- ============================================================
local function GetNearestNPC()
    if not root then return nil end
    local closest = nil
    local minDist = CFG.FarmDistance
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if obj:IsA("Model") and obj ~= char then
            local hum2 = obj:FindFirstChildOfClass("Humanoid")
            local hrp = obj:FindFirstChild("HumanoidRootPart")
            if hum2 and hrp and hum2.Health > 0 then
                local isPlayer = false
                for _, pl in ipairs(Players:GetPlayers()) do
                    if pl.Character == obj then isPlayer = true break end
                end
                if not isPlayer then
                    local dist = GetDistance(root.Position, hrp.Position)
                    if dist < minDist then
                        minDist = dist
                        closest = obj
                    end
                end
            end
        end
    end
    return closest
end

local function AutoFarmLoop()
    while State.FarmActive do
        if not IsAlive() then task.wait(3) continue end
        local target = GetNearestNPC()
        if target then
            local hrp = target:FindFirstChild("HumanoidRootPart")
            if hrp then
                TeleportTo(hrp.Position)
                task.wait(RandomDelay())
                FastAttack()
                task.wait(RandomDelay())
            end
        else
            task.wait(0.5)
        end
        task.wait(0.3)
    end
end

-- ============================================================
-- SEÇÃO 7: AUTO BOUNTY
-- ============================================================
local function GetNearestPlayer()
    if not root then return nil end
    local closest = nil
    local minDist = CFG.BountyDistance
    local myTeam = GetPlayerTeam(lp)
    for _, pl in ipairs(Players:GetPlayers()) do
        if pl ~= lp and pl.Character then
            local hrp = pl.Character:FindFirstChild("HumanoidRootPart")
            local hum2 = pl.Character:FindFirstChildOfClass("Humanoid")
            if hrp and hum2 and hum2.Health > 0 then
                local theirTeam = GetPlayerTeam(pl)
                if myTeam ~= theirTeam then
                    local dist = GetDistance(root.Position, hrp.Position)
                    if dist < minDist then
                        local bounty = GetPlayerBounty(pl)
                        if not CFG.IgnoreLowBounty or bounty > CFG.BountyMinBounty then
                            minDist = dist
                            closest = pl
                        end
                    end
                end
            end
        end
    end
    return closest
end

local function AutoBountyLoop()
    while State.BountyActive do
        if not IsAlive() then task.wait(3) continue end
        local hp, maxHP = GetPlayerHP()
        if CFG.ResetIfLowHealth and (hp / maxHP * 100) < CFG.LowHealthPercent then
            hum.Health = 0
            task.wait(4)
            continue
        end
        local target = GetNearestPlayer()
        if target and target.Character then
            local hrp = target.Character:FindFirstChild("HumanoidRootPart")
            if hrp then
                if CFG.AutoRunFromStrong then
                    local myLv = GetPlayerLevel()
                    local theirLv = 1
                    pcall(function() theirLv = target.Data.Level.Value end)
                    if theirLv - myLv > CFG.BountyFleeLevel then
                        TeleportTo(root.Position + (root.Position - hrp.Position).Unit * 100)
                        task.wait(2)
                        continue
                    end
                end
                TeleportTo(hrp.Position)
                task.wait(RandomDelay())
                if CFG.BountyMode == "Fruit" then
                    SpamAllSkills()
                elseif CFG.BountyMode == "Sword" then
                    UseSkill(CFG.SwordZ, "Z")
                    UseSkill(CFG.SwordX, "X")
                elseif CFG.BountyMode == "Gun" then
                    UseSkill(CFG.GunZ, "Z")
                    UseSkill(CFG.GunX, "X")
                else
                    SpamAllSkills()
                end
                task.wait(RandomDelay())
            end
        else
            task.wait(0.5)
        end
    end
end

-- ============================================================
-- SEÇÃO 8: AUTO QUEST
-- ============================================================
local QuestNPCs = {
    {min=1, max=14, name="Military Detective", pos=Vector3.new(-2709,24,2104)},
    {min=15, max=29, name="Monkey Quest NPC", pos=Vector3.new(-1598,35,153)},
    {min=30, max=59, name="Pirate Quest NPC", pos=Vector3.new(-1141,4,3831)},
    {min=60, max=89, name="Desert Quest NPC", pos=Vector3.new(894,5,4392)},
    {min=90, max=119, name="Snow Quest NPC", pos=Vector3.new(1389,88,-1298)},
    {min=120, max=149, name="Navy Quest NPC", pos=Vector3.new(-5039,27,4324)},
    {min=150, max=199, name="Sky Quest NPC", pos=Vector3.new(-4839,716,-2619)},
    {min=200, max=299, name="Magma Quest NPC", pos=Vector3.new(-5313,10,8515)},
    {min=300, max=399, name="Ice Castle NPC", pos=Vector3.new(-5023,75,1421)},
    {min=400, max=524, name="Rose NPC", pos=Vector3.new(-217,186,-5591)},
    {min=525, max=724, name="Mansion NPC", pos=Vector3.new(3380,250,-5357)},
    {min=725, max=1024, name="Snow Mountain NPC", pos=Vector3.new(6162,376,-4673)},
    {min=1025, max=1199, name="Pirate Harbor NPC", pos=Vector3.new(-16803,52,-3547)},
    {min=1200, max=1499, name="Forest NPC", pos=Vector3.new(-2853,131,14715)},
    {min=1500, max=1799, name="Mansion NPC", pos=Vector3.new(-13706,372,3625)},
    {min=1800, max=2100, name="Castle Quest NPC", pos=Vector3.new(-19059,118,-7023)},
}

local function GetBestQuest()
    local level = GetPlayerLevel()
    for _, q in ipairs(QuestNPCs) do
        if level >= q.min and level <= q.max then return q end
    end
    return nil
end

local function AcceptQuest()
    local quest = GetBestQuest()
    if not quest then return end
    TeleportTo(quest.pos)
    task.wait(0.5)
    pcall(function()
        local remote = ReplicatedStorage:FindFirstChild("Remotes")
        if remote then
            local comm = remote:FindFirstChild("CommF_")
            if comm then comm:InvokeServer("StartQuest", quest.name, 1) end
        end
    end)
end

local function AutoQuestLoop()
    while State.QuestActive do
        if not IsAlive() then task.wait(3) continue end
        AcceptQuest()
        task.wait(30)
    end
end

-- ============================================================
-- SEÇÃO 9: AUTO RAID
-- ============================================================
local function AutoRaidLoop()
    while State.RaidActive do
        if not IsAlive() then task.wait(3) continue end
        local raidNPCs = {}
        for _, obj in ipairs(Workspace:GetDescendants()) do
            if obj:IsA("Model") and obj ~= char then
                local hum2 = obj:FindFirstChildOfClass("Humanoid")
                local hrp = obj:FindFirstChild("HumanoidRootPart")
                if hum2 and hrp and hum2.Health > 0 then
                    local isPlayer = false
                    for _, pl in ipairs(Players:GetPlayers()) do
                        if pl.Character == obj then isPlayer = true break end
                    end
                    if not isPlayer then
                        table.insert(raidNPCs, obj)
                    end
                end
            end
        end
        if #raidNPCs > 0 then
            local target = raidNPCs[1]
            local hrp = target:FindFirstChild("HumanoidRootPart")
            if hrp then
                TeleportTo(hrp.Position)
                task.wait(RandomDelay())
                FastAttack()
                task.wait(RandomDelay())
            end
        else
            task.wait(1)
        end
    end
end

-- ============================================================
-- SEÇÃO 10: AUTO SEA EVENT
-- ============================================================
local seaKeywords = {"SeaBeast", "Sea Beast", "Krakken", "Ship", "Boat", "FishBoat", "PirateBrigade", "MarineBrigade"}

local function DetectSeaEvent()
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if obj:IsA("Model") and obj ~= char then
            local h = obj:FindFirstChildOfClass("Humanoid")
            local r = obj:FindFirstChild("HumanoidRootPart")
            if h and r and h.Health > 0 then
                for _, kw in ipairs(seaKeywords) do
                    if obj.Name:find(kw) then return obj end
                end
            end
        end
    end
    return nil
end

local function AutoSeaLoop()
    while State.SeaActive do
        if not IsAlive() then task.wait(3) continue end
        local target = DetectSeaEvent()
        if target then
            local r = target:FindFirstChild("HumanoidRootPart")
            if r then
                TeleportTo(r.Position + Vector3.new(0, 30, 0))
                task.wait(RandomDelay())
                FastAttack()
                task.wait(RandomDelay())
            end
        end
        task.wait(0.5)
    end
end

-- ============================================================
-- SEÇÃO 11: KILL AURA
-- ============================================================
local function KillAuraLoop()
    while State.KillAura do
        if not IsAlive() then task.wait(3) continue end
        for _, obj in ipairs(Workspace:GetDescendants()) do
            if obj:IsA("Model") and obj ~= char then
                local h = obj:FindFirstChildOfClass("Humanoid")
                local r = obj:FindFirstChild("HumanoidRootPart")
                if h and r and h.Health > 0 then
                    local dist = GetDistance(root.Position, r.Position)
                    if dist < CFG.KillAuraRadius then
                        local isPlayer = false
                        for _, pl in ipairs(Players:GetPlayers()) do
                            if pl.Character == obj then isPlayer = true break end
                        end
                        if (CFG.KillAuraNPCs and not isPlayer) or (CFG.KillAuraPlayers and isPlayer) then
                            FastAttack()
                        end
                    end
                end
            end
        end
        task.wait(CFG.KillAuraDelay)
    end
end

-- ============================================================
-- SEÇÃO 12: AUTO STATS
-- ============================================================
local function AutoStatsLoop()
    while State.StatsActive do
        pcall(function()
            local points = lp:FindFirstChild("Data") and lp.Data:FindFirstChild("Points")
            if points and points.Value > 0 then
                local remote = ReplicatedStorage:FindFirstChild("Remotes")
                if remote then
                    local comm = remote:FindFirstChild("CommF_")
                    if comm then
                        local stats = {"Melee", "Defense", "Sword", "Gun", "Blox Fruit"}
                        for _, s in ipairs(stats) do
                            if points.Value > 0 then
                                comm:InvokeServer("AddPoint", s, 1)
                                task.wait(0.05)
                            end
                        end
                    end
                end
            end
        end)
        task.wait(CFG.AutoStatInterval)
    end
end

-- ============================================================
-- SEÇÃO 13: AUTO MASTERY
-- ============================================================
local function AutoMasteryLoop()
    while State.MasteryActive do
        if not IsAlive() then task.wait(3) continue end
        local target = GetNearestNPC()
        if target then
            local hrp = target:FindFirstChild("HumanoidRootPart")
            if hrp then
                TeleportTo(hrp.Position)
                task.wait(RandomDelay())
                FastAttack()
                task.wait(RandomDelay())
            end
        end
        task.wait(0.3)
    end
end

-- ============================================================
-- SEÇÃO 14: AUTO COLLECT
-- ============================================================
local function AutoCollectLoop()
    while State.CollectActive do
        if not IsAlive() then task.wait(3) continue end
        for _, obj in ipairs(Workspace:GetDescendants()) do
            if not State.CollectActive then break end
            local shouldCollect = false
            local part = nil
            
            if CFG.AutoCollectFruits and obj:IsA("Model") and obj.Name:find("Fruit") then
                part = obj:FindFirstChild("Handle") or obj.PrimaryPart
                shouldCollect = true
            end
            
            if CFG.AutoCollectChests and (obj.Name == "Chest" or obj.Name:find("Chest")) then
                part = obj:IsA("BasePart") and obj or obj.PrimaryPart
                shouldCollect = true
            end
            
            if CFG.AutoCollectItems and (obj.Name == "Fragment" or obj.Name == "RaidChip" or obj.Name == "Money") then
                part = obj:IsA("BasePart") and obj or obj.PrimaryPart
                shouldCollect = true
            end
            
            if shouldCollect and part then
                local dist = GetDistance(root.Position, part.Position)
                if dist < 200 then
                    TeleportTo(part.Position)
                    task.wait(0.3)
                    pcall(function()
                        local click = part:FindFirstChildOfClass("ClickDetector")
                        if click then fireclickdetector(click) end
                    end)
                end
            end
        end
        task.wait(1)
    end
end

-- ============================================================
-- SEÇÃO 15: FRUIT SNIPER
-- ============================================================
local commonFruits = {"Bomb", "Spike", "Spring", "Kilo", "Spin", "Chop", "Barrier", "Rubber", "Falcon", "Smoke"}

local function IsFruitRare(name)
    for _, fruit in ipairs(commonFruits) do
        if name:find(fruit) then return false end
    end
    return true
end

local function FindFruits()
    local fruits = {}
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if obj:IsA("Model") and obj.Name:find("Fruit") then
            local part = obj:FindFirstChild("Handle") or obj.PrimaryPart
            if part then
                local name = obj.Name
                if not CFG.IgnoreCommonFruits or IsFruitRare(name) then
                    table.insert(fruits, { Object = obj, Name = name, Position = part.Position })
                end
            end
        end
    end
    return fruits
end

local function FruitSniperLoop()
    while State.SniperActive do
        if not IsAlive() then task.wait(3) continue end
        local fruits = FindFruits()
        for _, fruit in ipairs(fruits) do
            if State.SniperActive then
                local dist = GetDistance(root.Position, fruit.Position)
                if dist < 500 then
                    TeleportTo(fruit.Position)
                    task.wait(0.5)
                    pcall(function()
                        local click = fruit.Object:FindFirstChildOfClass("ClickDetector")
                        if click then fireclickdetector(click) end
                    end)
                    if CFG.FruitNotify then
                        game:GetService("StarterGui"):SetCore("SendNotification", {
                            Title = "🍎 Fruit Sniper",
                            Text = fruit.Name .. " coletada!",
                            Duration = 3,
                        })
                    end
                end
            end
        end
        task.wait(2)
    end
end

-- ============================================================
-- SEÇÃO 16: ESP
-- ============================================================
local ESPFolder = Instance.new("Folder")
ESPFolder.Name = "NexusESP"
ESPFolder.Parent = CoreGui

local function ClearESP()
    for _, child in ipairs(ESPFolder:GetChildren()) do child:Destroy() end
end

local function UpdateESP()
    ClearESP()
    if not State.ESPActive then return end
    local myTeam = GetPlayerTeam(lp)
    
    if CFG.ESPPlayers then
        for _, pl in ipairs(Players:GetPlayers()) do
            if pl ~= lp and pl.Character then
                local r = pl.Character:FindFirstChild("HumanoidRootPart")
                if r then
                    local team = GetPlayerTeam(pl)
                    local color = (team == myTeam) and CFG.ESPBoxColor_Team or CFG.ESPBoxColor_Enemy
                    local bounty = GetPlayerBounty(pl)
                    local dist = math.floor(GetDistance(root.Position, r.Position))
                    
                    local bb = Instance.new("BillboardGui")
                    bb.Size = UDim2.new(0, 150, 0, 40)
                    bb.StudsOffset = Vector3.new(0, 3, 0)
                    bb.AlwaysOnTop = true
                    bb.Parent = r
                    
                    local lbl = Instance.new("TextLabel")
                    lbl.Size = UDim2.new(1, 0, 1, 0)
                    lbl.TextColor3 = color
                    lbl.BackgroundTransparency = 1
                    lbl.Font = Enum.Font.GothamBold
                    lbl.TextSize = 13
                    lbl.Text = string.format("%s\n❤️ %d | B: %d | %dm", pl.Name, math.floor(pl.Character.Humanoid.Health), bounty, dist)
                    lbl.Parent = bb
                    bb.Parent = ESPFolder
                end
            end
        end
    end
    
    if CFG.ESPFruits then
        for _, obj in ipairs(Workspace:GetDescendants()) do
            if obj:IsA("Model") and obj.Name:find("Fruit") then
                local part = obj:FindFirstChild("Handle") or obj.PrimaryPart
                if part then
                    local dist = math.floor(GetDistance(root.Position, part.Position))
                    local bb = Instance.new("BillboardGui")
                    bb.Size = UDim2.new(0, 100, 0, 30)
                    bb.StudsOffset = Vector3.new(0, 3, 0)
                    bb.AlwaysOnTop = true
                    bb.Parent = part
                    
                    local lbl = Instance.new("TextLabel")
                    lbl.Size = UDim2.new(1, 0, 1, 0)
                    lbl.TextColor3 = CFG.ESPBoxColor_Fruit
                    lbl.BackgroundTransparency = 1
                    lbl.Font = Enum.Font.GothamBold
                    lbl.TextSize = 12
                    lbl.Text = "🍎 " .. obj.Name .. "\n" .. dist .. "m"
                    lbl.Parent = bb
                    bb.Parent = ESPFolder
                end
            end
        end
    end
end

task.spawn(function()
    while State.Running do
        if State.ESPActive then UpdateESP() end
        task.wait(1)
    end
end)

-- ============================================================
-- SEÇÃO 17: ANTI-AFK
-- ============================================================
task.spawn(function()
    while State.Running do
        task.wait(CFG.AntiAFKInterval)
        if CFG.AntiAFK and (State.FarmActive or State.BountyActive or State.KillAura or State.RaidActive) then
            pcall(function()
                VirtualUser:CaptureController()
                VirtualUser:ClickButton2(Vector2.new())
            end)
        end
    end
end)

-- ============================================================
-- SEÇÃO 18: TELEPORTS
-- ============================================================
local IslandTeleports = {
    {"Marine Starter", Vector3.new(976, 125, 1817)},
    {"Pirate Starter", Vector3.new(-1265, 33, -1197)},
    {"Jungle", Vector3.new(-1536, 218, -287)},
    {"Pirate Village", Vector3.new(-863, 35, 1160)},
    {"Desert", Vector3.new(940, 127, 4183)},
    {"Frozen Village", Vector3.new(1208, 57, 2540)},
    {"Skylands", Vector3.new(-2031, 1005, 263)},
    {"Magma Village", Vector3.new(-5018, 35, 2082)},
    {"Prison", Vector3.new(4868, 15, -339)},
    {"Ice Castle", Vector3.new(-5023, 75, 1421)},
    {"Kingdom of Rose", Vector3.new(-217, 186, -5591)},
    {"Haunted Castle", Vector3.new(3380, 250, -5357)},
    {"Snow Mountain", Vector3.new(6162, 376, -4673)},
    {"Port Town", Vector3.new(-16803, 52, -3547)},
    {"Hydra Island", Vector3.new(-2853, 131, 14715)},
    {"Mansion", Vector3.new(-13706, 372, 3625)},
    {"Castle on the Sea", Vector3.new(-19059, 118, -7023)},
    {"Sea of Treats", Vector3.new(-21978, 45, -5456)},
}

local BossTeleports = {
    {"Saber Expert", Vector3.new(3380, 67, 3300)},
    {"Darkbeard", Vector3.new(-1437, 50, -7800)},
    {"Don Swan", Vector3.new(-1300, 100, -16000)},
    {"Tide Keeper", Vector3.new(-7700, 155, -9900)},
    {"Cyborg", Vector3.new(5200, 83, -2700)},
    {"Ice Admiral", Vector3.new(-4400, 233, -5000)},
    {"Diamond", Vector3.new(2700, 280, -18000)},
    {"Wysper", Vector3.new(-1170, 900, 4690)},
    {"God of Destruction", Vector3.new(-2800, 380, -22000)},
    {"Cake Prince", Vector3.new(-1800, 50, -13000)},
    {"Longma", Vector3.new(-19500, 110, 3100)},
    {"Soul Reaper", Vector3.new(4100, 45, -8700)},
    {"Mihawk", Vector3.new(-4860, 33, 900)},
    {"Phoenix (Awakening)", Vector3.new(-21700, 70, 5800)},
}

local function TeleportToIsland(name)
    for _, data in ipairs(IslandTeleports) do
        if data[1] == name then TeleportTo(data[2]); return end
    end
end

local function TeleportToBoss(name)
    for _, data in ipairs(BossTeleports) do
        if data[1] == name then TeleportTo(data[2]); return end
    end
end

-- ============================================================
-- SEÇÃO 19: INTERFACE COM ABAS LATERAIS (ESTILO W-AZURE)
-- ============================================================
local gui = Instance.new("ScreenGui")
gui.Name = "NexusHubPremium"
gui.ResetOnSpawn = false
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.Parent = CoreGui

-- Janela Principal
local main = Instance.new("Frame")
main.Size = UDim2.new(0, 620, 0, 480)
main.Position = UDim2.new(0.5, -310, 0.5, -240)
main.BackgroundColor3 = Color3.fromRGB(8, 8, 20)
main.BackgroundTransparency = 0.08
main.BorderSizePixel = 0
main.ClipsDescendants = true
main.Parent = gui

local mainCorner = Instance.new("UICorner")
mainCorner.CornerRadius = UDim.new(0, 14)
mainCorner.Parent = main

local mainStroke = Instance.new("UIStroke")
mainStroke.Color = Color3.fromRGB(0, 200, 255)
mainStroke.Thickness = 2
mainStroke.Transparency = 0.3
mainStroke.Parent = main

local gradient = Instance.new("UIGradient")
gradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(8, 8, 25)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(20, 5, 35)),
})
gradient.Rotation = 135
gradient.Parent = main

-- Header
local header = Instance.new("Frame")
header.Size = UDim2.new(1, 0, 0, 50)
header.Position = UDim2.new(0, 0, 0, 0)
header.BackgroundColor3 = Color3.fromRGB(4, 4, 15)
header.BorderSizePixel = 0
header.Parent = main

local headerGrad = Instance.new("UIGradient")
headerGrad.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(0, 40, 70)),
    ColorSequenceKeypoint.new(0.5, Color3.fromRGB(25, 0, 55)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(0, 40, 70)),
})
headerGrad.Rotation = 90
headerGrad.Parent = header

local icon = Instance.new("TextLabel")
icon.Size = UDim2.new(0, 35, 1, 0)
icon.Position = UDim2.new(0, 10, 0, 0)
icon.BackgroundTransparency = 1
icon.Text = "⬡"
icon.TextColor3 = Color3.fromRGB(0, 200, 255)
icon.Font = Enum.Font.GothamBold
icon.TextSize = 24
icon.TextXAlignment = Enum.TextXAlignment.Center
icon.Parent = header

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -100, 0, 28)
title.Position = UDim2.new(0, 50, 0, 6)
title.BackgroundTransparency = 1
title.Text = "✦ NEXUS HUB ✦"
title.TextColor3 = Color3.fromRGB(0, 220, 255)
title.Font = Enum.Font.GothamBold
title.TextSize = 20
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = header

local subtitle = Instance.new("TextLabel")
subtitle.Size = UDim2.new(1, -100, 0, 14)
subtitle.Position = UDim2.new(0, 50, 0, 30)
subtitle.BackgroundTransparency = 1
subtitle.Text = "Versão 7.1 • Fusão Redz + W-Azure • PC + Mobile"
subtitle.TextColor3 = Color3.fromRGB(140, 140, 190)
subtitle.Font = Enum.Font.Gotham
subtitle.TextSize = 10
subtitle.TextXAlignment = Enum.TextXAlignment.Left
subtitle.Parent = header

-- Fechar
local close = Instance.new("TextButton")
close.Size = UDim2.new(0, 34, 0, 30)
close.Position = UDim2.new(1, -42, 0, 10)
close.BackgroundColor3 = Color3.fromRGB(180, 30, 30)
close.Text = "✕"
close.TextColor3 = Color3.fromRGB(255, 255, 255)
close.Font = Enum.Font.GothamBold
close.TextSize = 15
close.BorderSizePixel = 0
close.Parent = header
local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(0, 6)
closeCorner.Parent = close
close.MouseButton1Click:Connect(function() main.Visible = false end)

-- Minimizar
local min = Instance.new("TextButton")
min.Size = UDim2.new(0, 34, 0, 30)
min.Position = UDim2.new(1, -80, 0, 10)
min.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
min.Text = "─"
min.TextColor3 = Color3.fromRGB(255, 255, 255)
min.Font = Enum.Font.GothamBold
min.TextSize = 16
min.BorderSizePixel = 0
min.Parent = header
local minCorner = Instance.new("UICorner")
minCorner.CornerRadius = UDim.new(0, 6)
minCorner.Parent = min

local minimized = false
min.MouseButton1Click:Connect(function()
    minimized = not minimized
    if minimized then
        TweenService:Create(main, TweenInfo.new(0.3, Enum.EasingStyle.Quart), {
            Size = UDim2.new(0, 620, 0, 50)
        }):Play()
    else
        TweenService:Create(main, TweenInfo.new(0.3, Enum.EasingStyle.Quart), {
            Size = UDim2.new(0, 620, 0, 480)
        }):Play()
    end
end)

-- ============================================================
-- ABAS LATERAIS (ESTILO W-AZURE)
-- ============================================================
-- Barra de abas na lateral esquerda
local tabBar = Instance.new("Frame")
tabBar.Size = UDim2.new(0, 150, 1, -50)
tabBar.Position = UDim2.new(0, 0, 0, 50)
tabBar.BackgroundColor3 = Color3.fromRGB(4, 4, 12)
tabBar.BorderSizePixel = 0
tabBar.ClipsDescendants = true
tabBar.Parent = main

local tabBarCorner = Instance.new("UICorner")
tabBarCorner.CornerRadius = UDim.new(0, 0)
tabBarCorner.Parent = tabBar

local tabLayout = Instance.new("UIListLayout")
tabLayout.SortOrder = Enum.SortOrder.LayoutOrder
tabLayout.Padding = UDim.new(0, 2)
tabLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
tabLayout.Parent = tabBar

local tabPadding = Instance.new("UIPadding")
tabPadding.PaddingTop = UDim.new(0, 6)
tabPadding.PaddingLeft = UDim.new(0, 4)
tabPadding.PaddingRight = UDim.new(0, 4)
tabPadding.Parent = tabBar

-- Área de conteúdo
local contentArea = Instance.new("Frame")
contentArea.Size = UDim2.new(1, -155, 1, -55)
contentArea.Position = UDim2.new(0, 155, 0, 52)
contentArea.BackgroundTransparency = 1
contentArea.Parent = main

-- Nomes das abas (estilo W-Azure)
local tabNames = {"Farm", "Bounty", "Quest", "Raid", "Sea", "Teleports", "ESP", "Stats", "Settings"}
local tabButtons = {}
local tabPages = {}

for i, name in ipairs(tabNames) do
    -- Botão da aba (lateral)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 0, 36)
    btn.BackgroundColor3 = Color3.fromRGB(15, 15, 30)
    btn.Text = "  " .. name
    btn.TextColor3 = Color3.fromRGB(160, 160, 190)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 12
    btn.TextXAlignment = Enum.TextXAlignment.Left
    btn.BorderSizePixel = 0
    btn.Parent = tabBar
    
    local btnCorner = Instance.new("UICorner")
    btnCorner.CornerRadius = UDim.new(0, 6)
    btnCorner.Parent = btn
    
    -- Indicador lateral (estilo W-Azure)
    local indicator = Instance.new("Frame")
    indicator.Size = UDim2.new(0, 3, 1, 0)
    indicator.Position = UDim2.new(0, 0, 0, 0)
    indicator.BackgroundColor3 = Color3.fromRGB(0, 200, 255)
    indicator.BorderSizePixel = 0
    indicator.Visible = false
    indicator.Parent = btn
    
    -- Página da aba
    local page = Instance.new("ScrollingFrame")
    page.Size = UDim2.new(1, 0, 1, 0)
    page.BackgroundTransparency = 1
    page.BorderSizePixel = 0
    page.ScrollBarThickness = 4
    page.ScrollBarImageColor3 = Color3.fromRGB(0, 200, 255)
    page.CanvasSize = UDim2.new(0, 0, 0, 0)
    page.AutomaticCanvasSize = Enum.AutomaticSize.Y
    page.Visible = (i == 1)
    page.Parent = contentArea
    
    local pageLayout = Instance.new("UIListLayout")
    pageLayout.Padding = UDim.new(0, 6)
    pageLayout.Parent = page
    
    local pagePad = Instance.new("UIPadding")
    pagePad.PaddingTop = UDim.new(0, 8)
    pagePad.PaddingLeft = UDim.new(0, 10)
    pagePad.PaddingRight = UDim.new(0, 10)
    pagePad.Parent = page
    
    pageLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
        page.CanvasSize = UDim2.new(0, 0, 0, pageLayout.AbsoluteContentSize.Y + 20)
    end)
    
    tabButtons[name] = { Button = btn, Indicator = indicator }
    tabPages[name] = page
    
    btn.MouseButton1Click:Connect(function()
        for _, p in pairs(tabPages) do p.Visible = false end
        page.Visible = true
        for _, b in pairs(tabButtons) do
            b.Button.BackgroundColor3 = Color3.fromRGB(15, 15, 30)
            b.Button.TextColor3 = Color3.fromRGB(160, 160, 190)
            b.Indicator.Visible = false
        end
        btn.BackgroundColor3 = Color3.fromRGB(0, 40, 70)
        btn.TextColor3 = Color3.fromRGB(0, 200, 255)
        indicator.Visible = true
    end)
end

-- Ativa a primeira aba
if tabButtons[tabNames[1]] then
    tabButtons[tabNames[1]].Button.BackgroundColor3 = Color3.fromRGB(0, 40, 70)
    tabButtons[tabNames[1]].Button.TextColor3 = Color3.fromRGB(0, 200, 255)
    tabButtons[tabNames[1]].Indicator.Visible = true
end

-- ============================================================
-- HELPERS PARA CRIAR ELEMENTOS DA GUI
-- ============================================================
local function CreateToggle(parent, label, description, callback, default)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, -10, 0, 40)
    frame.BackgroundColor3 = Color3.fromRGB(16, 16, 32)
    frame.BackgroundTransparency = 0.3
    frame.Parent = parent
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = frame

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, -60, 0, 18)
    lbl.Position = UDim2.new(0, 12, 0, 4)
    lbl.Text = label
    lbl.TextColor3 = Color3.fromRGB(220, 220, 235)
    lbl.BackgroundTransparency = 1
    lbl.Font = Enum.Font.GothamBold
    lbl.TextSize = 13
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = frame

    if description then
        local desc = Instance.new("TextLabel")
        desc.Size = UDim2.new(1, -60, 0, 14)
        desc.Position = UDim2.new(0, 12, 0, 22)
        desc.Text = description
        desc.TextColor3 = Color3.fromRGB(150, 150, 180)
        desc.BackgroundTransparency = 1
        desc.Font = Enum.Font.Gotham
        desc.TextSize = 10
        desc.TextXAlignment = Enum.TextXAlignment.Left
        desc.Parent = frame
    end

    local toggle = Instance.new("Frame")
    toggle.Size = UDim2.new(0, 44, 0, 22)
    toggle.Position = UDim2.new(1, -52, 0.5, -11)
    toggle.BackgroundColor3 = default and Color3.fromRGB(0, 180, 100) or Color3.fromRGB(60, 60, 80)
    toggle.Parent = frame
    local toggleCorner = Instance.new("UICorner")
    toggleCorner.CornerRadius = UDim.new(1, 0)
    toggleCorner.Parent = toggle

    local circle = Instance.new("Frame")
    circle.Size = UDim2.new(0, 18, 0, 18)
    circle.Position = default and UDim2.new(1, -20, 0.5, -9) or UDim2.new(0, 2, 0.5, -9)
    circle.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    circle.Parent = toggle
    local circleCorner = Instance.new("UICorner")
    circleCorner.CornerRadius = UDim.new(1, 0)
    circleCorner.Parent = circle

    local value = default or false
    local function ToggleFunc()
        value = not value
        toggle.BackgroundColor3 = value and Color3.fromRGB(0, 180, 100) or Color3.fromRGB(60, 60, 80)
        circle.Position = value and UDim2.new(1, -20, 0.5, -9) or UDim2.new(0, 2, 0.5, -9)
        callback(value)
    end
    frame.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 then ToggleFunc() end
    end)
    toggle.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 then ToggleFunc() end
    end)
end

local function CreateButton(parent, label, callback, color)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -10, 0, 32)
    btn.BackgroundColor3 = color or Color3.fromRGB(0, 60, 110)
    btn.Text = label
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 12
    btn.Parent = parent
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 6)
    corner.Parent = btn
    btn.MouseButton1Click:Connect(callback)
end

local function CreateLabel(parent, text, color)
    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, -10, 0, 20)
    lbl.Text = text
    lbl.TextColor3 = color or Color3.fromRGB(180, 180, 200)
    lbl.BackgroundTransparency = 1
    lbl.Font = Enum.Font.Gotham
    lbl.TextSize = 11
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = parent
end

local function CreateSection(parent, title)
    local section = Instance.new("Frame")
    section.Size = UDim2.new(1, 0, 0, 26)
    section.BackgroundTransparency = 1
    section.Parent = parent

    local line = Instance.new("Frame")
    line.Size = UDim2.new(1, 0, 0, 1)
    line.Position = UDim2.new(0, 0, 0.5, 0)
    line.BackgroundColor3 = Color3.fromRGB(0, 200, 255)
    line.BackgroundTransparency = 0.6
    line.BorderSizePixel = 0
    line.Parent = section

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0, 180, 1, 0)
    label.Position = UDim2.new(0, 0, 0, 0)
    label.BackgroundColor3 = Color3.fromRGB(8, 8, 20)
    label.BackgroundTransparency = 0
    label.Text = "  " .. title .. "  "
    label.TextColor3 = Color3.fromRGB(0, 200, 255)
    label.Font = Enum.Font.GothamBold
    label.TextSize = 12
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = section
end

-- ============================================================
-- CONTEÚDO DAS ABAS
-- ============================================================

-- ABA FARM
local farmPage = tabPages["Farm"]
CreateSection(farmPage, "AUTO FARM")
CreateToggle(farmPage, "Auto Farm", "Farm NPCs (Redz + W-Azure)", function(v)
    State.FarmActive = v
    if v then task.spawn(AutoFarmLoop) end
end)
CreateToggle(farmPage, "Auto Boss", "Caça bosses automaticamente", function(v)
    State.BossActive = v
    if v then task.spawn(AutoFarmLoop) end
end)
CreateToggle(farmPage, "Auto Mastery", "Farm de maestria (todos os estilos)", function(v)
    State.MasteryActive = v
    if v then task.spawn(AutoMasteryLoop) end
end)
CreateToggle(farmPage, "Puxar NPCs", "Puxa NPCs para perto (Redz)", function(v)
    CFG.PullNPCs = v
end)
CreateLabel(farmPage, "Distância: " .. CFG.FarmDistance .. " studs")
CreateLabel(farmPage, "Modo: " .. CFG.FarmMode)

-- ABA BOUNTY
local bountyPage = tabPages["Bounty"]
CreateSection(bountyPage, "AUTO BOUNTY")
CreateToggle(bountyPage, "Auto Bounty", "Caça players (W-Azure)", function(v)
    State.BountyActive = v
    if v then task.spawn(AutoBountyLoop) end
end)
CreateToggle(bountyPage, "Reset se Vida Baixa", "Reseta se HP < 30%", function(v)
    CFG.ResetIfLowHealth = v
end)
CreateLabel(bountyPage, "Distância: " .. CFG.BountyDistance .. " studs")
CreateLabel(bountyPage, "Modo: " .. CFG.BountyMode)

-- ABA QUEST
local questPage = tabPages["Quest"]
CreateSection(questPage, "AUTO QUEST")
CreateToggle(questPage, "Auto Quest", "Aceita e entrega quests (Redz)", function(v)
    State.QuestActive = v
    if v then task.spawn(AutoQuestLoop) end
end)
CreateButton(questPage, "📋 Aceitar Quest Agora", AcceptQuest, Color3.fromRGB(0, 100, 80))

-- ABA RAID
local raidPage = tabPages["Raid"]
CreateSection(raidPage, "AUTO RAID")
CreateToggle(raidPage, "Auto Raid", "Participa de raids (todas as frutas)", function(v)
    State.RaidActive = v
    if v then task.spawn(AutoRaidLoop) end
end)
CreateToggle(raidPage, "Auto Start Raid", "Inicia raid automaticamente", function(v)
    CFG.AutoStartRaid = v
end)
CreateToggle(raidPage, "Coletar Chips", "Coleta chips durante a raid", function(v)
    CFG.AutoCollectChips = v
end)
CreateLabel(raidPage, "Fruta: " .. CFG.RaidFruit)

-- ABA SEA
local seaPage = tabPages["Sea"]
CreateSection(seaPage, "EVENTOS DO MAR")
CreateToggle(seaPage, "Auto Sea Event", "Detecta e ataca eventos (Redz)", function(v)
    State.SeaActive = v
    if v then task.spawn(AutoSeaLoop) end
end)
CreateToggle(seaPage, "Auto Sea Beast", "Ataca feras do mar", function(v)
    CFG.AutoSeaBeast = v
end)
CreateToggle(seaPage, "Auto Ship Raid", "Ataca navios inimigos", function(v)
    CFG.AutoShipRaid = v
end)
CreateToggle(seaPage, "Auto Factory", "Captura a fábrica", function(v)
    CFG.AutoFactory = v
end)

-- ABA TELEPORTS
local telePage = tabPages["Teleports"]
CreateSection(telePage, "ILHAS")
for _, data in ipairs(IslandTeleports) do
    CreateButton(telePage, "📍 " .. data[1], function()
        TeleportToIsland(data[1])
    end, Color3.fromRGB(0, 50, 80))
end

CreateSection(telePage, "BOSSES")
for _, data in ipairs(BossTeleports) do
    CreateButton(telePage, "👹 " .. data[1], function()
        TeleportToBoss(data[1])
    end, Color3.fromRGB(100, 30, 30))
end

-- ABA ESP
local espPage = tabPages["ESP"]
CreateSection(espPage, "ESP")
CreateToggle(espPage, "ESP Players", "Mostra jogadores no mapa", function(v)
    State.ESPActive = v
    CFG.ESPPlayers = v
    if v then UpdateESP() else ClearESP() end
end)
CreateToggle(espPage, "ESP Frutas", "Mostra frutas no mapa", function(v)
    CFG.ESPFruits = v
    if State.ESPActive then UpdateESP() end
end)
CreateSection(espPage, "KILL AURA")
CreateToggle(espPage, "Kill Aura", "Ataca automaticamente inimigos (Redz)", function(v)
    State.KillAura = v
    if v then task.spawn(KillAuraLoop) end
end)
CreateLabel(espPage, "Raio: " .. CFG.KillAuraRadius .. " studs")

-- ABA STATS
local statsPage = tabPages["Stats"]
CreateSection(statsPage, "AUTO STATS")
CreateToggle(statsPage, "Auto Stats", "Distribui pontos (W-Azure)", function(v)
    State.StatsActive = v
    if v then task.spawn(AutoStatsLoop) end
end)
CreateSection(statsPage, "FRUIT SNIPER")
CreateToggle(statsPage, "Fruit Sniper", "Caça frutas automaticamente (Redz)", function(v)
    State.SniperActive = v
    if v then task.spawn(FruitSniperLoop) end
end)
CreateToggle(statsPage, "Notificar Frutas", "Mostra notificação quando encontrar", function(v)
    CFG.FruitNotify = v
end)
CreateSection(statsPage, "AUTO COLLECT")
CreateToggle(statsPage, "Auto Collect", "Coleta frutas, baús e itens", function(v)
    State.CollectActive = v
    if v then task.spawn(AutoCollectLoop) end
end)

-- ABA SETTINGS
local settingsPage = tabPages["Settings"]
CreateSection(settingsPage, "CONFIGURAÇÕES")
CreateToggle(settingsPage, "Spam Skills", "Ativa spam de habilidades", function(v)
    CFG.SpamSkill = v
end)
CreateToggle(settingsPage, "Auto Use Race V3", "Ativa V3 automaticamente", function(v)
    CFG.AutoUseRaceV3 = v
end)
CreateToggle(settingsPage, "Auto Use Race V4", "Ativa V4 automaticamente", function(v)
    CFG.AutoUseRaceV4 = v
end)
CreateToggle(settingsPage, "Anti-AFK", "Previne desconexão", function(v)
    CFG.AntiAFK = v
end)
CreateToggle(settingsPage, "Stealth Mode", "Modo furtivo (reduz detecção)", function(v)
    CFG.StealthMode = v
end)
CreateSection(settingsPage, "AÇÕES")
CreateButton(settingsPage, "🔄 Resetar Personagem", function()
    if hum then hum.Health = 0 end
end, Color3.fromRGB(180, 40, 40))

-- ============================================================
-- RODAPÉ NEXUS HUB
-- ============================================================
local footer = Instance.new("Frame")
footer.Size = UDim2.new(1, -155, 0, 26)
footer.Position = UDim2.new(0, 155, 1, -26)
footer.BackgroundColor3 = Color3.fromRGB(3, 3, 10)
footer.BorderSizePixel = 0
footer.Parent = main

local footerGrad = Instance.new("UIGradient")
footerGrad.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(0, 30, 60)),
    ColorSequenceKeypoint.new(0.5, Color3.fromRGB(20, 0, 50)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(0, 30, 60)),
})
footerGrad.Parent = footer

local footerLine = Instance.new("Frame")
footerLine.Size = UDim2.new(1, 0, 0, 1)
footerLine.BackgroundColor3 = Color3.fromRGB(0, 200, 255)
footerLine.BackgroundTransparency = 0.6
footerLine.Parent = footer

local footerLabel = Instance.new("TextLabel")
footerLabel.Size = UDim2.new(1, 0, 1, 0)
footerLabel.BackgroundTransparency = 1
footerLabel.Text = "✦ NEXUS HUB - By Nexus Team ✦  |  v7.1  |  Abas laterais estilo W-Azure"
footerLabel.TextColor3 = Color3.fromRGB(0, 200, 255)
footerLabel.Font = Enum.Font.GothamBold
footerLabel.TextSize = 11
footerLabel.Parent = footer

-- ============================================================
-- MOSTRAR/ESCONDER GUI
-- ============================================================
UserInputService.InputBegan:Connect(function(input, gpe)
    if gpe then return end
    if input.KeyCode == Enum.KeyCode.RightControl then
        main.Visible = not main.Visible
    end
end)

-- ============================================================
-- NOTIFICAÇÃO DE CARREGAMENTO
-- ============================================================
game:GetService("StarterGui"):SetCore("SendNotification", {
    Title = "✦ NEXUS HUB ✦",
    Text = "Versão 7.1 carregada! Abas laterais estilo W-Azure.",
    Duration = 5,
})

-- ============================================================
-- INICIALIZAÇÃO
-- ============================================================
print("✦ NEXUS HUB v7.1 - Abas laterais estilo W-Azure carregado!")
