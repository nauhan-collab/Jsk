-- ============================================================
--           XOUHOOK | LOOT & CHANNEL EDITION 🚀
--           Vagrant Survival Pro - Loot Tracker
-- ============================================================

local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "XOUHOOK | LOOT EDITION",
   LoadingTitle = "Xouhook Mobile Pro",
   LoadingSubtitle = "by Jorge & Parceiro",
   ConfigurationSaving = { Enabled = true, FolderName = "XouhookConfigs", FileName = "VagrantLoot" },
   KeySystem = false
})

-- Serviços
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local SoundService = game:GetService("SoundService")
local Lighting = game:GetService("Lighting")
local Camera = workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer

-- Configurações
local Config = {
    AimbotEnabled = false,
    SilentAim = false,
    WallCheck = false,
    AimbotFOV = 80,
    SpinbotEnabled = false,
    SpinbotSpeed = 50,
    FullBright = false,
    -- ESP Players
    ESPBox = false,
    ESPLine = false,
    ESPName = false,
    ESPHealth = false,
    ESPDistance = false,
    ESPMaxDist = 1000,
    -- ESP Loot
    ESPLoot = false,
    ESPDeathBags = false,
    -- Player
    HitSoundEnabled = false,
    SelectedHitSound = "Bell",
    InfJump = false,
    WalkSpeed = 16,
    JumpPower = 50,
}

local HitSounds = {
    ["Bell"] = "rbxassetid://6042007447",
    ["Neverlose"] = "rbxassetid://6534447842",
    ["Minecraft"] = "rbxassetid://4018616850",
    ["Skeet"] = "rbxassetid://5633695679",
    ["Rust"] = "rbxassetid://1255697829"
}

-- ============================================================
--  FULL BRIGHT AGRESSIVO
-- ============================================================
local function ApplyFullBright()
    RunService.RenderStepped:Connect(function()
        if Config.FullBright then
            Lighting.Ambient = Color3.new(1, 1, 1)
            Lighting.OutdoorAmbient = Color3.new(1, 1, 1)
            Lighting.Brightness = 2
            Lighting.ClockTime = 14
            Lighting.GlobalShadows = false
            Lighting.FogEnd = 9e9
        end
    end)
end
ApplyFullBright()

-- ============================================================
--  SISTEMA ESP LOOT & DEATH BAGS (VAGRANT SURVIVAL)
-- ============================================================
local LootESPObjects = {}

local function createLootESP(obj, label, color)
    if LootESPObjects[obj] then return end
    local text = Drawing.new("Text")
    text.Visible = false
    text.Center = true
    text.Outline = true
    text.Size = 13
    text.Color = color or Color3.new(1, 1, 0) -- Amarelo para Loot
    text.Text = label
    LootESPObjects[obj] = text
end

RunService.RenderStepped:Connect(function()
    for obj, text in pairs(LootESPObjects) do
        if obj and obj.Parent then
            local pos = obj:IsA("Model") and obj:GetModelCFrame().Position or obj.Position
            local screenPos, onScreen = Camera:WorldToViewportPoint(pos)
            if onScreen and ((Config.ESPLoot and not obj.Name:lower():find("bag")) or (Config.ESPDeathBags and obj.Name:lower():find("bag"))) then
                local dist = math.floor((pos - LocalPlayer.Character.HumanoidRootPart.Position).Magnitude)
                if dist <= Config.ESPMaxDist then
                    text.Position = Vector2.new(screenPos.X, screenPos.Y)
                    text.Text = obj.Name .. " [" .. dist .. "m]"
                    text.Visible = true
                else text.Visible = false end
            else text.Visible = false end
        else
            text:Remove()
            LootESPObjects[obj] = nil
        end
    end
end)

-- Scan for Loot and Bags
task.spawn(function()
    while true do
        task.wait(2) -- Scan a cada 2s para não travar
        if Config.ESPLoot or Config.ESPDeathBags then
            -- Procura no workspace por itens e mochilas
            -- Nota: Jogos de survival geralmente colocam loot em pastas chamadas "DroppedItems", "Loot" ou "Debris"
            for _, v in pairs(workspace:GetDescendants()) do
                if v:IsA("BasePart") or v:IsA("Model") then
                    local name = v.Name:lower()
                    if Config.ESPLoot and (name:find("item") or name:find("pickup") or name:find("scrap") or name:find("gun") or name:find("ammo")) then
                        createLootESP(v, v.Name, Color3.new(0, 1, 0)) -- Verde para Itens
                    elseif Config.ESPDeathBags and (name:find("bag") or name:find("corpse") or name:find("death")) then
                        createLootESP(v, "🎒 " .. v.Name, Color3.new(1, 0.5, 0)) -- Laranja para Mochilas
                    end
                end
            end
        end
    end
end)

-- ============================================================
--  COMBAT & MOVEMENT
-- ============================================================
local function getClosestEnemy()
    local closestPlayer = nil
    local closestDistance = math.huge
    local center = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    local fovRadius = (Config.AimbotFOV / 100) * (Camera.ViewportSize.Y / 2)
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild("Head") and player.Character.Humanoid.Health > 0 then
            local head = player.Character.Head
            local screenPos, onScreen = Camera:WorldToViewportPoint(head.Position)
            if onScreen then
                local dist = (Vector2.new(screenPos.X, screenPos.Y) - center).Magnitude
                if dist < fovRadius and dist < closestDistance then
                    closestDistance = dist
                    closestPlayer = player
                end
            end
        end
    end
    return closestPlayer
end

local mt = getrawmetatable(game)
local oldIndex = mt.__index
setreadonly(mt, false)
mt.__index = newcclosure(function(self, index)
    if not checkcaller() and Config.SilentAim and index == "Hit" and self == LocalPlayer:GetMouse() then
        local target = getClosestEnemy()
        if target and target.Character and target.Character:FindFirstChild("Head") then return target.Character.Head.CFrame end
    end
    return oldIndex(self, index)
end)
setreadonly(mt, true)

RunService.Heartbeat:Connect(function()
    if Config.AimbotEnabled then
        local target = getClosestEnemy()
        if target and target.Character:FindFirstChild("Head") then Camera.CFrame = CFrame.new(Camera.CFrame.Position, target.Character.Head.Position) end
    end
    if Config.SpinbotEnabled then
        local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
        if root then root.CFrame = root.CFrame * CFrame.Angles(0, math.rad(Config.SpinbotSpeed), 0) end
    end
    local hum = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
    if hum then hum.WalkSpeed = Config.WalkSpeed hum.JumpPower = Config.JumpPower end
end)

-- ESP Players
local ESPObjects = {}
local function removeESP(player) if ESPObjects[player] then for _, d in pairs(ESPObjects[player]) do if d.Remove then d:Remove() end end ESPObjects[player] = nil end end
Players.PlayerRemoving:Connect(removeESP)
RunService.RenderStepped:Connect(function()
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            if not ESPObjects[player] then
                ESPObjects[player] = { box = Drawing.new("Square"), line = Drawing.new("Line"), name = Drawing.new("Text"), health = Drawing.new("Text"), dist = Drawing.new("Text") }
                for _, d in pairs(ESPObjects[player]) do d.Visible = false d.Color = Color3.new(1,1,1) if d.Center ~= nil then d.Center = true d.Outline = true d.Size = 13 end end
            end
            local data = ESPObjects[player]
            local char = player.Character; local root = char and char:FindFirstChild("HumanoidRootPart")
            if char and root and char.Humanoid.Health > 0 then
                local dist = (root.Position - LocalPlayer.Character.HumanoidRootPart.Position).Magnitude
                local screenPos, onScreen = Camera:WorldToViewportPoint(root.Position)
                if onScreen and dist <= Config.ESPMaxDist then
                    local head = char.Head; local headPos = Camera:WorldToViewportPoint(head.Position + Vector3.new(0, 0.5, 0)); local legPos = Camera:WorldToViewportPoint(root.Position - Vector3.new(0, 3, 0))
                    local h = math.abs(headPos.Y - legPos.Y); local w = h / 1.5
                    data.box.Visible = Config.ESPBox; data.box.Size = Vector2.new(w, h); data.box.Position = Vector2.new(screenPos.X - w/2, screenPos.Y - h/2)
                    data.line.Visible = Config.ESPLine; data.line.From = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y); data.line.To = Vector2.new(screenPos.X, screenPos.Y + h/2)
                    data.name.Visible = Config.ESPName; data.name.Position = Vector2.new(screenPos.X, screenPos.Y - h/2 - 15); data.name.Text = player.DisplayName
                    data.health.Visible = Config.ESPHealth; data.health.Position = Vector2.new(screenPos.X, screenPos.Y + h/2 + 5); data.health.Text = math.floor(char.Humanoid.Health) .. " HP"
                    data.dist.Visible = Config.ESPDistance; data.dist.Position = Vector2.new(screenPos.X, screenPos.Y + h/2 + 18); data.dist.Text = "[" .. math.floor(dist) .. "m]"
                else for _, d in pairs(data) do d.Visible = false end end
            else for _, d in pairs(data) do d.Visible = false end end
        end
    end
end)

-- ============================================================
--  TABS RAYFIELD
-- ============================================================
local CombatTab = Window:CreateTab("Combat", 4483362458)
CombatTab:CreateToggle({ Name = "Strong Lock (Head)", CurrentValue = false, Callback = function(V) Config.AimbotEnabled = V end })
CombatTab:CreateSlider({ Name = "FOV Size", Range = {0, 150}, Increment = 1, Suffix = "Radius", CurrentValue = 80, Callback = function(V) Config.AimbotFOV = V end })
CombatTab:CreateToggle({ Name = "Wall Check", CurrentValue = false, Callback = function(V) Config.WallCheck = V end })

local RageTab = Window:CreateTab("Rage", 4483362458)
RageTab:CreateToggle({ Name = "Silent Aim (Mouse Hook)", CurrentValue = false, Callback = function(V) Config.SilentAim = V end })
RageTab:CreateToggle({ Name = "Full Bright (Day Mode)", CurrentValue = false, Callback = function(V) Config.FullBright = V end })
RageTab:CreateSection("Spinbot")
RageTab:CreateToggle({ Name = "Spinbot Enabled", CurrentValue = false, Callback = function(V) Config.SpinbotEnabled = V end })
RageTab:CreateSlider({ Name = "Spinbot Speed", Range = {0, 100}, Increment = 1, Suffix = "Speed", CurrentValue = 50, Callback = function(V) Config.SpinbotSpeed = V end })

local VisualTab = Window:CreateTab("Visuals", 4483362458)
VisualTab:CreateSection("Player ESP")
VisualTab:CreateToggle({ Name = "ESP Box", CurrentValue = false, Callback = function(V) Config.ESPBox = V end })
VisualTab:CreateToggle({ Name = "ESP Line", CurrentValue = false, Callback = function(V) Config.ESPLine = V end })
VisualTab:CreateToggle({ Name = "ESP Name", CurrentValue = false, Callback = function(V) Config.ESPName = V end })
VisualTab:CreateToggle({ Name = "ESP Health", CurrentValue = false, Callback = function(V) Config.ESPHealth = V end })
VisualTab:CreateToggle({ Name = "ESP Distance", CurrentValue = false, Callback = function(V) Config.ESPDistance = V end })
VisualTab:CreateSection("Loot ESP")
VisualTab:CreateToggle({ Name = "ESP Loot (Items)", CurrentValue = false, Callback = function(V) Config.ESPLoot = V end })
VisualTab:CreateToggle({ Name = "ESP Death Bags", CurrentValue = false, Callback = function(V) Config.ESPDeathBags = V end })
VisualTab:CreateSlider({ Name = "Max Distance", Range = {0, 10000}, Increment = 100, Suffix = "m", CurrentValue = 1000, Callback = function(V) Config.ESPMaxDist = V end })

local PlayerTab = Window:CreateTab("Player", 4483362458)
PlayerTab:CreateSection("Hit Sound")
PlayerTab:CreateToggle({ Name = "Hit Sound Enabled", CurrentValue = false, Callback = function(V) Config.HitSoundEnabled = V end })
PlayerTab:CreateDropdown({ Name = "Select Hit Sound", Options = {"Bell", "Neverlose", "Minecraft", "Skeet", "Rust"}, CurrentOption = "Bell", Callback = function(Option) Config.SelectedHitSound = Option end })
PlayerTab:CreateSection("Movement")
PlayerTab:CreateToggle({ Name = "Infinite Jump", CurrentValue = false, Callback = function(V) Config.InfJump = V end })
PlayerTab:CreateSlider({ Name = "Walk Speed", Range = {16, 29}, Increment = 1, Suffix = "Speed", CurrentValue = 16, Callback = function(V) Config.WalkSpeed = V end })
PlayerTab:CreateSlider({ Name = "Jump Power", Range = {50, 200}, Increment = 1, Suffix = "Power", CurrentValue = 50, Callback = function(V) Config.JumpPower = V end })

Rayfield:Notify({ Title = "Xouhook Loot Loaded", Content = "ESP Loot e Mochilas ativa!", Duration = 5, Image = 4483362458 })
