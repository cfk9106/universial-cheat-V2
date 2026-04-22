--[[
    Universal Cheat | DIX Edition
    ✅ Fly speed = 2500
    ✅ ScrollingFrame
    ✅ Вкладка "Анти" (Anti-AFK, Anti-Kick, Anti-Ban, Anti-Ragdoll)
    ✅ Вкладка "ХП - Регенерация" (Увеличение HP, Реген, Бог)
    ✅ Полное закрытие чита со сбросом
--]]

-- Сервисы
local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local CoreGui = game:GetService("CoreGui")
local Workspace = game:GetService("Workspace")
local TeleportService = game:GetService("TeleportService")
local HttpService = game:GetService("HttpService")

-- Переменные
local LocalPlayer = Players.LocalPlayer
local isDragging = false
local dragStartMouse = nil
local dragStartPanelPos = nil
local menuVisible = true
local isMinimized = false
local listVisible = true

-- Папка для телепортов
local TeleportFolder = Instance.new("Folder")
TeleportFolder.Name = "UniversalCheat_Teleports"
TeleportFolder.Parent = Workspace

-- Цветовая схема
local Colors = {
    Background = Color3.fromRGB(15, 15, 15),
    PanelBg = Color3.fromRGB(25, 25, 25),
    TitleBar = Color3.fromRGB(128, 0, 0),
    Accent = Color3.fromRGB(200, 20, 20),
    NeonAccent = Color3.fromRGB(255, 30, 30),
    Text = Color3.fromRGB(255, 255, 255),
    TeleportItem = Color3.fromRGB(40, 40, 40)
}

-- === ДАННЫЕ ESP ===
local playerESPEnabled = false
local espColor = Color3.fromRGB(255, 0, 0)
local playerHighlights = {}

-- === ДАННЫЕ WALKHACK / FLY ===
local walkhackEnabled = false
local walkhackConnection = nil
local flyEnabled = false
local flyConnection = nil
local flySpeed = 2500
local bodyVelocity = nil

-- === ДАННЫЕ АНТИ ===
local antiAFKEnabled = false
local antiAFKConnection = nil
local antiKickEnabled = false
local antiBanEnabled = false
local antiRagdollEnabled = false
local antiRagdollConnection = nil

-- === ДАННЫЕ ХП / РЕГЕН / БОГ ===
local godModeEnabled = false
local healthRegenEnabled = false
local healthRegenConnection = nil
local regenAmount = 5
local maxHealthMultiplier = 1
local originalMaxHealth = 100

-- Функция создания Highlight
local function createHighlight(target, color, namePrefix)
    local highlight = Instance.new("Highlight")
    highlight.Name = namePrefix .. target.Name
    highlight.FillColor = color
    highlight.OutlineColor = color
    highlight.FillTransparency = 0.5
    highlight.OutlineTransparency = 0
    highlight.Adornee = target
    highlight.Parent = CoreGui
    return highlight
end

-- Обновление подсветки игроков
local function updatePlayerESP()
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            local character = player.Character
            if character then
                local existing = playerHighlights[player]
                if playerESPEnabled then
                    if not existing then
                        playerHighlights[player] = createHighlight(character, espColor, "PlayerESP_")
                    else
                        existing.FillColor = espColor
                        existing.OutlineColor = espColor
                        existing.Adornee = character
                    end
                else
                    if existing then
                        existing:Destroy()
                        playerHighlights[player] = nil
                    end
                end
            end
        end
    end
end

local function togglePlayerESP(enabled)
    playerESPEnabled = enabled
    updatePlayerESP()
end

local function setPlayerESPColor(color)
    espColor = color
    if playerESPEnabled then
        updatePlayerESP()
    end
end

-- === ФУНКЦИИ ПОЛЁТА (FLY) ===
local function startFly()
    if flyConnection then flyConnection:Disconnect() end
    local character = LocalPlayer.Character
    if not character then return end
    local humanoid = character:FindFirstChild("Humanoid")
    local rootPart = character:FindFirstChild("HumanoidRootPart")
    if not humanoid or not rootPart then return end

    humanoid.PlatformStand = true
    for _, part in ipairs(character:GetDescendants()) do
        if part:IsA("BasePart") then
            part.CanCollide = false
        end
    end

    if bodyVelocity then bodyVelocity:Destroy() end
    bodyVelocity = Instance.new("BodyVelocity")
    bodyVelocity.MaxForce = Vector3.new(1e5, 1e5, 1e5)
    bodyVelocity.Velocity = Vector3.zero
    bodyVelocity.P = 1000
    bodyVelocity.Parent = rootPart

    flyConnection = RunService.RenderStepped:Connect(function()
        if not flyEnabled then return end
        local char = LocalPlayer.Character
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        if not hrp then return end

        for _, part in ipairs(char:GetDescendants()) do
            if part:IsA("BasePart") and part.CanCollide == true then
                part.CanCollide = false
            end
        end

        local camera = Workspace.CurrentCamera
        if not camera then return end

        local moveDirection = Vector3.zero
        if UserInputService:IsKeyDown(Enum.KeyCode.W) then
            moveDirection += camera.CFrame.LookVector
        end
        if UserInputService:IsKeyDown(Enum.KeyCode.S) then
            moveDirection -= camera.CFrame.LookVector
        end
        if UserInputService:IsKeyDown(Enum.KeyCode.D) then
            moveDirection += camera.CFrame.RightVector
        end
        if UserInputService:IsKeyDown(Enum.KeyCode.A) then
            moveDirection -= camera.CFrame.RightVector
        end
        if UserInputService:IsKeyDown(Enum.KeyCode.Space) then
            moveDirection += Vector3.new(0, 1, 0)
        end
        if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then
            moveDirection -= Vector3.new(0, 1, 0)
        end

        if moveDirection.Magnitude > 0 then
            moveDirection = moveDirection.Unit * flySpeed
        end

        bodyVelocity.Velocity = moveDirection
    end)
end

local function stopFly()
    if flyConnection then
        flyConnection:Disconnect()
        flyConnection = nil
    end
    if bodyVelocity then
        bodyVelocity:Destroy()
        bodyVelocity = nil
    end
    local character = LocalPlayer.Character
    if character then
        local humanoid = character:FindFirstChild("Humanoid")
        if humanoid then
            humanoid.PlatformStand = false
        end
    end
end

local function setFlyEnabled(enabled)
    flyEnabled = enabled
    if enabled then
        if walkhackEnabled then
            setWalkhackEnabled(false)
        end
        startFly()
    else
        stopFly()
    end
end

-- === ФУНКЦИЯ WALKHACK ===
local function setWalkhackEnabled(enabled)
    walkhackEnabled = enabled
    if enabled then
        if flyEnabled then
            setFlyEnabled(false)
        end
        if not walkhackConnection then
            walkhackConnection = RunService.Stepped:Connect(function()
                local char = LocalPlayer.Character
                if char then
                    for _, part in ipairs(char:GetDescendants()) do
                        if part:IsA("BasePart") and part.CanCollide == true then
                            part.CanCollide = false
                        end
                    end
                end
            end)
        end
    else
        if walkhackConnection then
            walkhackConnection:Disconnect()
            walkhackConnection = nil
        end
    end
end

-- === АНТИ-ФУНКЦИИ ===
local function startAntiAFK()
    if antiAFKConnection then antiAFKConnection:Disconnect() end
    local lastMove = tick()
    antiAFKConnection = RunService.RenderStepped:Connect(function()
        if not antiAFKEnabled then return end
        if tick() - lastMove > 180 then
            local char = LocalPlayer.Character
            if char and char:FindFirstChild("HumanoidRootPart") then
                local hrp = char.HumanoidRootPart
                hrp.CFrame = hrp.CFrame * CFrame.new(0.1, 0, 0)
                task.wait(0.1)
                hrp.CFrame = hrp.CFrame * CFrame.new(-0.1, 0, 0)
            end
            lastMove = tick()
        end
    end)
end

local function stopAntiAFK()
    if antiAFKConnection then
        antiAFKConnection:Disconnect()
        antiAFKConnection = nil
    end
end

local function setAntiAFKEnabled(enabled)
    antiAFKEnabled = enabled
    if enabled then
        startAntiAFK()
    else
        stopAntiAFK()
    end
end

local function setupAntiKick()
    if not antiKickEnabled then return end
    LocalPlayer.OnKicked:Connect(function(message)
        if antiKickEnabled then
            task.wait(1)
            TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, LocalPlayer)
        end
    end)
end

local function enableAntiBan()
    for _, child in ipairs(CoreGui:GetChildren()) do
        if child.Name:find("Log") or child.Name:find("Console") then
            child:Destroy()
        end
    end
    RunService.Heartbeat:Connect(function()
        if not antiBanEnabled then return end
    end)
end

-- Анти-Рагдолл
local function setupAntiRagdoll()
    if antiRagdollConnection then antiRagdollConnection:Disconnect() end
    local function onCharacter(character)
        local humanoid = character:WaitForChild("Humanoid")
        if humanoid then
            local stateConn = humanoid.StateChanged:Connect(function(oldState, newState)
                if not antiRagdollEnabled then return end
                if newState == Enum.HumanoidStateType.Dead or newState == Enum.HumanoidStateType.Physics then
                    -- Отменяем ragdoll, заставляем стоять
                    humanoid.PlatformStand = true
                    task.wait(0.1)
                    humanoid.PlatformStand = false
                end
            end)
            antiRagdollConnection = stateConn
        end
    end
    if LocalPlayer.Character then
        onCharacter(LocalPlayer.Character)
    end
    LocalPlayer.CharacterAdded:Connect(onCharacter)
end

local function setAntiRagdollEnabled(enabled)
    antiRagdollEnabled = enabled
    if enabled then
        setupAntiRagdoll()
    else
        if antiRagdollConnection then
            antiRagdollConnection:Disconnect()
            antiRagdollConnection = nil
        end
    end
end

-- === ФУНКЦИИ ХП / РЕГЕН / БОГ ===
local function applyMaxHealth(character)
    local humanoid = character and character:FindFirstChild("Humanoid")
    if humanoid then
        if not originalMaxHealth or originalMaxHealth == 0 then
            originalMaxHealth = humanoid.MaxHealth
        end
        humanoid.MaxHealth = originalMaxHealth * maxHealthMultiplier
    end
end

local function startHealthRegen()
    task.spawn(function()
        while healthRegenEnabled do
            local char = LocalPlayer.Character
            local humanoid = char and char:FindFirstChild("Humanoid")
            if humanoid and humanoid.Health > 0 and humanoid.Health < humanoid.MaxHealth then
                humanoid.Health = math.min(humanoid.Health + regenAmount, humanoid.MaxHealth)
            end
            task.wait(0.5)
        end
    end)
end

local function stopHealthRegen()
    healthRegenEnabled = false
end

local function setHealthRegenEnabled(enabled)
    healthRegenEnabled = enabled
    if enabled then
        startHealthRegen()
    end
end

local function setGodModeEnabled(enabled)
    godModeEnabled = enabled
    local char = LocalPlayer.Character
    if char then
        local humanoid = char:FindFirstChild("Humanoid")
        if humanoid then
            if enabled then
                humanoid.HealthChanged:Connect(function(health)
                    if godModeEnabled and health < humanoid.MaxHealth then
                        humanoid.Health = humanoid.MaxHealth
                    end
                end)
            end
        end
    end
end

-- Обработчик персонажа для HP-функций
local function onCharacterAddedHP(character)
    local humanoid = character:WaitForChild("Humanoid")
    if humanoid then
        originalMaxHealth = humanoid.MaxHealth
        applyMaxHealth(character)
        if godModeEnabled then
            humanoid.HealthChanged:Connect(function(health)
                if godModeEnabled and health < humanoid.MaxHealth then
                    humanoid.Health = humanoid.MaxHealth
                end
            end)
        end
    end
end

-- === ОБРАБОТКА ПЕРСОНАЖА (общая) ===
local function onCharacterAdded(character)
    local humanoid = character:WaitForChild("Humanoid")
    
    humanoid.WalkSpeed = walkSpeedSlider and tonumber(walkSpeedSlider.Text) or 16
    humanoid.JumpPower = jumpPowerSlider and tonumber(jumpPowerSlider.Text) or 50
    
    if flyEnabled then
        stopFly()
        startFly()
    end
    
    onCharacterAddedHP(character)
    if antiRagdollEnabled then
        setupAntiRagdoll()
    end
end

local characterAddedConnection
characterAddedConnection = LocalPlayer.CharacterAdded:Connect(onCharacterAdded)
if LocalPlayer.Character then
    onCharacterAdded(LocalPlayer.Character)
end

-- Создание GUI
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "UniversalCheatUI"
ScreenGui.Parent = CoreGui
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

-- === КНОПКА D ===
local ToggleButton = Instance.new("TextButton")
ToggleButton.Name = "ToggleButton"
ToggleButton.Size = UDim2.new(0, 55, 0, 55)
ToggleButton.Position = UDim2.new(0.1, 0, 0.5, 0)
ToggleButton.BackgroundColor3 = Colors.TitleBar
ToggleButton.Text = "D"
ToggleButton.TextColor3 = Colors.Text
ToggleButton.TextSize = 24
ToggleButton.Font = Enum.Font.GothamBold
ToggleButton.BorderSizePixel = 0
ToggleButton.Parent = ScreenGui

local ToggleCorner = Instance.new("UICorner")
ToggleCorner.CornerRadius = UDim.new(0, 12)
ToggleCorner.Parent = ToggleButton

-- === ОСНОВНАЯ ПАНЕЛЬ ===
local MainPanel = Instance.new("Frame")
MainPanel.Name = "MainPanel"
MainPanel.Size = UDim2.new(0, 400, 0, 500)
MainPanel.BackgroundColor3 = Colors.PanelBg
MainPanel.BackgroundTransparency = 0.05
MainPanel.BorderSizePixel = 0
MainPanel.Active = true
MainPanel.Visible = menuVisible
MainPanel.Parent = ScreenGui

local viewportSize = Workspace.CurrentCamera.ViewportSize
MainPanel.Position = UDim2.new(0, (viewportSize.X - 400)/2, 0, (viewportSize.Y - 500)/2)

local PanelCorner = Instance.new("UICorner")
PanelCorner.CornerRadius = UDim.new(0, 10)
PanelCorner.Parent = MainPanel

-- === ЗАГОЛОВОК ===
local TitleBar = Instance.new("Frame")
TitleBar.Name = "TitleBar"
TitleBar.Size = UDim2.new(1, 0, 0, 38)
TitleBar.BackgroundColor3 = Colors.TitleBar
TitleBar.BorderSizePixel = 0
TitleBar.Active = true
TitleBar.Parent = MainPanel

local TitleCorner = Instance.new("UICorner")
TitleCorner.CornerRadius = UDim.new(0, 10)
TitleCorner.Parent = TitleBar

local TitleText = Instance.new("TextLabel")
TitleText.Size = UDim2.new(1, -90, 1, 0)
TitleText.Position = UDim2.new(0, 15, 0, 0)
TitleText.BackgroundTransparency = 1
TitleText.Text = "Universal Cheat"
TitleText.TextColor3 = Colors.Text
TitleText.TextXAlignment = Enum.TextXAlignment.Left
TitleText.Font = Enum.Font.GothamBlack
TitleText.TextSize = 16
TitleText.Parent = TitleBar

-- Кнопка "Свернуть"
local MinimizeButton = Instance.new("TextButton")
MinimizeButton.Name = "MinimizeButton"
MinimizeButton.Size = UDim2.new(0, 32, 0, 32)
MinimizeButton.Position = UDim2.new(1, -72, 0, 3)
MinimizeButton.BackgroundColor3 = Colors.NeonAccent
MinimizeButton.Text = "—"
MinimizeButton.TextColor3 = Colors.Text
MinimizeButton.TextSize = 22
MinimizeButton.BorderSizePixel = 0
MinimizeButton.Parent = TitleBar

local MinCorner = Instance.new("UICorner")
MinCorner.CornerRadius = UDim.new(0, 8)
MinCorner.Parent = MinimizeButton

-- Кнопка закрытия панели
local CloseButton = Instance.new("TextButton")
CloseButton.Name = "CloseButton"
CloseButton.Size = UDim2.new(0, 32, 0, 32)
CloseButton.Position = UDim2.new(1, -36, 0, 3)
CloseButton.BackgroundColor3 = Colors.Accent
CloseButton.Text = "✕"
CloseButton.TextColor3 = Colors.Text
CloseButton.TextSize = 20
CloseButton.BorderSizePixel = 0
CloseButton.Parent = TitleBar

local CloseCorner = Instance.new("UICorner")
CloseCorner.CornerRadius = UDim.new(0, 8)
CloseCorner.Parent = CloseButton

-- === СОДЕРЖИМОЕ С ПРОКРУТКОЙ ===
local ContentFrame = Instance.new("ScrollingFrame")
ContentFrame.Size = UDim2.new(1, -16, 1, -48)
ContentFrame.Position = UDim2.new(0, 8, 0, 44)
ContentFrame.BackgroundColor3 = Colors.Background
ContentFrame.BackgroundTransparency = 0.3
ContentFrame.BorderSizePixel = 0
ContentFrame.ScrollBarThickness = 6
ContentFrame.ScrollingEnabled = true
ContentFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
ContentFrame.Parent = MainPanel
ContentFrame.ScrollBarImageTransparency = 0.5
ContentFrame.AutomaticCanvasSize = Enum.AutomaticSize.Y

local ContentCorner = Instance.new("UICorner")
ContentCorner.CornerRadius = UDim.new(0, 8)
ContentCorner.Parent = ContentFrame

local UIListLayout = Instance.new("UIListLayout")
UIListLayout.Parent = ContentFrame
UIListLayout.SortOrder = Enum.SortOrder.LayoutOrder
UIListLayout.Padding = UDim.new(0, 6)
UIListLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center

local function updateCanvasSize()
    ContentFrame.CanvasSize = UDim2.new(0, 0, 0, UIListLayout.AbsoluteContentSize.Y + 10)
end

-- ========== ЭЛЕМЕНТЫ ИНТЕРФЕЙСА ==========
-- Мини-туториал
local TutorialLabel = Instance.new("TextLabel")
TutorialLabel.Name = "Tutorial"
TutorialLabel.Size = UDim2.new(1, -20, 0, 60)
TutorialLabel.BackgroundTransparency = 1
TutorialLabel.Text = "Управление:\n[G] — показать/скрыть\n[D] — кнопка доступа\n[—] — свернуть вверх"
TutorialLabel.TextColor3 = Color3.fromRGB(220, 220, 220)
TutorialLabel.Font = Enum.Font.Gotham
TutorialLabel.TextSize = 12
TutorialLabel.TextWrapped = true
TutorialLabel.TextXAlignment = Enum.TextXAlignment.Left
TutorialLabel.LayoutOrder = 10
TutorialLabel.Parent = ContentFrame

-- ========== РАЗДЕЛ ТЕЛЕПОРТОВ ==========
local TeleportHeader = Instance.new("TextLabel")
TeleportHeader.Name = "TeleportHeader"
TeleportHeader.Size = UDim2.new(1, -20, 0, 25)
TeleportHeader.BackgroundTransparency = 1
TeleportHeader.Text = "⚡ ТЕЛЕПОРТЫ"
TeleportHeader.TextColor3 = Colors.NeonAccent
TeleportHeader.Font = Enum.Font.GothamBlack
TeleportHeader.TextSize = 14
TeleportHeader.TextXAlignment = Enum.TextXAlignment.Left
TeleportHeader.LayoutOrder = 20
TeleportHeader.Parent = ContentFrame

local CreateTeleportButton = Instance.new("TextButton")
CreateTeleportButton.Name = "CreateButton"
CreateTeleportButton.Size = UDim2.new(1, -20, 0, 30)
CreateTeleportButton.BackgroundColor3 = Colors.Accent
CreateTeleportButton.Text = "➕ СОЗДАТЬ ТОЧКУ ТЕЛЕПОРТА"
CreateTeleportButton.TextColor3 = Colors.Text
CreateTeleportButton.Font = Enum.Font.GothamBold
CreateTeleportButton.TextSize = 12
CreateTeleportButton.BorderSizePixel = 0
CreateTeleportButton.LayoutOrder = 21
CreateTeleportButton.Parent = ContentFrame

local CreateCorner = Instance.new("UICorner")
CreateCorner.CornerRadius = UDim.new(0, 6)
CreateCorner.Parent = CreateTeleportButton

local SearchBox = Instance.new("TextBox")
SearchBox.Name = "SearchBox"
SearchBox.Size = UDim2.new(1, -20, 0, 28)
SearchBox.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
SearchBox.Text = ""
SearchBox.PlaceholderText = "🔍 Поиск по названию..."
SearchBox.PlaceholderColor3 = Color3.fromRGB(150, 150, 150)
SearchBox.TextColor3 = Colors.Text
SearchBox.Font = Enum.Font.Gotham
SearchBox.TextSize = 13
SearchBox.BorderSizePixel = 0
SearchBox.ClearTextOnFocus = false
SearchBox.LayoutOrder = 22
SearchBox.Parent = ContentFrame

local SearchCorner = Instance.new("UICorner")
SearchCorner.CornerRadius = UDim.new(0, 6)
SearchCorner.Parent = SearchBox

local ToggleListVisibilityButton = Instance.new("TextButton")
ToggleListVisibilityButton.Name = "ToggleListVisibilityButton"
ToggleListVisibilityButton.Size = UDim2.new(1, -20, 0, 28)
ToggleListVisibilityButton.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
ToggleListVisibilityButton.Text = "👁 СКРЫТЬ СПИСОК"
ToggleListVisibilityButton.TextColor3 = Colors.Text
ToggleListVisibilityButton.Font = Enum.Font.GothamBold
ToggleListVisibilityButton.TextSize = 12
ToggleListVisibilityButton.BorderSizePixel = 0
ToggleListVisibilityButton.LayoutOrder = 23
ToggleListVisibilityButton.Parent = ContentFrame

local ToggleVisCorner = Instance.new("UICorner")
ToggleVisCorner.CornerRadius = UDim.new(0, 6)
ToggleVisCorner.Parent = ToggleListVisibilityButton

local Separator = Instance.new("Frame")
Separator.Size = UDim2.new(1, -20, 0, 1)
Separator.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
Separator.BorderSizePixel = 0
Separator.LayoutOrder = 24
Separator.Parent = ContentFrame

local TeleportsListLabel = Instance.new("TextLabel")
TeleportsListLabel.Name = "ListHeader"
TeleportsListLabel.Size = UDim2.new(1, -20, 0, 20)
TeleportsListLabel.BackgroundTransparency = 1
TeleportsListLabel.Text = "Ваши точки:"
TeleportsListLabel.TextColor3 = Color3.fromRGB(180, 180, 180)
TeleportsListLabel.Font = Enum.Font.Gotham
TeleportsListLabel.TextSize = 12
TeleportsListLabel.TextXAlignment = Enum.TextXAlignment.Left
TeleportsListLabel.LayoutOrder = 25
TeleportsListLabel.Parent = ContentFrame

-- === ФУНКЦИИ ТЕЛЕПОРТОВ ===
local teleportItems = {}

local function filterTeleportItems(searchText)
    local lowerSearch = searchText:lower()
    for _, item in ipairs(teleportItems) do
        if item.frame and item.frame.Parent then
            local partName = item.part.Name:lower()
            item.frame.Visible = listVisible and (partName:find(lowerSearch, 1, true) ~= nil)
        end
    end
    updateCanvasSize()
end

local function toggleListVisibility()
    listVisible = not listVisible
    ToggleListVisibilityButton.Text = listVisible and "👁 СКРЫТЬ СПИСОК" or "👁 ПОКАЗАТЬ СПИСОК"
    filterTeleportItems(SearchBox.Text)
end

local function createTeleportItem(part)
    local itemFrame = Instance.new("Frame")
    itemFrame.Name = part.Name
    itemFrame.Size = UDim2.new(1, -20, 0, 45)
    itemFrame.BackgroundColor3 = Colors.TeleportItem
    itemFrame.BorderSizePixel = 0
    itemFrame.Visible = listVisible
    itemFrame.LayoutOrder = 50
    itemFrame.Parent = ContentFrame
    
    local itemCorner = Instance.new("UICorner")
    itemCorner.CornerRadius = UDim.new(0, 6)
    itemCorner.Parent = itemFrame
    
    local nameButton = Instance.new("TextButton")
    nameButton.Size = UDim2.new(0.55, -5, 1, -6)
    nameButton.Position = UDim2.new(0, 5, 0, 3)
    nameButton.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
    nameButton.Text = part.Name
    nameButton.TextColor3 = Colors.Text
    nameButton.Font = Enum.Font.Gotham
    nameButton.TextSize = 12
    nameButton.BorderSizePixel = 0
    nameButton.Parent = itemFrame
    
    local nameCorner = Instance.new("UICorner")
    nameCorner.CornerRadius = UDim.new(0, 4)
    nameCorner.Parent = nameButton
    
    local tpButton = Instance.new("TextButton")
    tpButton.Size = UDim2.new(0.2, -5, 1, -6)
    tpButton.Position = UDim2.new(0.57, 5, 0, 3)
    tpButton.BackgroundColor3 = Color3.fromRGB(0, 120, 0)
    tpButton.Text = "ТП"
    tpButton.TextColor3 = Colors.Text
    tpButton.Font = Enum.Font.GothamBold
    tpButton.TextSize = 12
    tpButton.BorderSizePixel = 0
    tpButton.Parent = itemFrame
    
    local tpCorner = Instance.new("UICorner")
    tpCorner.CornerRadius = UDim.new(0, 4)
    tpCorner.Parent = tpButton
    
    local delButton = Instance.new("TextButton")
    delButton.Size = UDim2.new(0.15, -5, 1, -6)
    delButton.Position = UDim2.new(0.79, 5, 0, 3)
    delButton.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
    delButton.Text = "✕"
    delButton.TextColor3 = Colors.Text
    delButton.Font = Enum.Font.GothamBold
    delButton.TextSize = 14
    delButton.BorderSizePixel = 0
    delButton.Parent = itemFrame
    
    local delCorner = Instance.new("UICorner")
    delCorner.CornerRadius = UDim.new(0, 4)
    delCorner.Parent = delButton
    
    table.insert(teleportItems, {frame = itemFrame, part = part})
    
    nameButton.MouseButton1Click:Connect(function()
        local inputBox = Instance.new("TextBox")
        inputBox.Size = UDim2.new(1, 0, 1, 0)
        inputBox.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
        inputBox.Text = part.Name
        inputBox.TextColor3 = Colors.Text
        inputBox.Font = Enum.Font.Gotham
        inputBox.TextSize = 12
        inputBox.PlaceholderText = "Новое имя"
        inputBox.Parent = itemFrame
        inputBox.Position = UDim2.new(0, 5, 0, 3)
        inputBox.ZIndex = 10
        
        local inputCorner = Instance.new("UICorner")
        inputCorner.CornerRadius = UDim.new(0, 4)
        inputCorner.Parent = inputBox
        
        nameButton.Visible = false
        inputBox:CaptureFocus()
        
        inputBox.FocusLost:Connect(function()
            local newName = inputBox.Text
            if newName ~= "" then
                part.Name = newName
                itemFrame.Name = newName
                nameButton.Text = newName
            end
            inputBox:Destroy()
            nameButton.Visible = true
            updateCanvasSize()
            filterTeleportItems(SearchBox.Text)
        end)
    end)
    
    tpButton.MouseButton1Click:Connect(function()
        local char = LocalPlayer.Character
        if char and char:FindFirstChild("HumanoidRootPart") then
            char:MoveTo(part.Position)
        end
    end)
    
    delButton.MouseButton1Click:Connect(function()
        for i, item in ipairs(teleportItems) do
            if item.frame == itemFrame then
                table.remove(teleportItems, i)
                break
            end
        end
        part:Destroy()
        itemFrame:Destroy()
        updateCanvasSize()
    end)
    
    updateCanvasSize()
end

local function createTeleportPart()
    local char = LocalPlayer.Character
    if not char or not char:FindFirstChild("HumanoidRootPart") then return end
    
    local pos = char.HumanoidRootPart.Position
    local part = Instance.new("Part")
    part.Name = "TP_" .. math.random(1000, 9999)
    part.Size = Vector3.new(1, 1, 1)
    part.Position = pos
    part.Anchored = true
    part.CanCollide = false
    part.Transparency = 1
    part.Parent = TeleportFolder
    
    createTeleportItem(part)
    filterTeleportItems(SearchBox.Text)
end

CreateTeleportButton.MouseButton1Click:Connect(createTeleportPart)

SearchBox:GetPropertyChangedSignal("Text"):Connect(function()
    filterTeleportItems(SearchBox.Text)
end)

ToggleListVisibilityButton.MouseButton1Click:Connect(toggleListVisibility)

-- ========== РАЗДЕЛ ESP ==========
local ESPHeader = Instance.new("TextLabel")
ESPHeader.Name = "ESPHeader"
ESPHeader.Size = UDim2.new(1, -20, 0, 25)
ESPHeader.BackgroundTransparency = 1
ESPHeader.Text = "👀 ESP"
ESPHeader.TextColor3 = Colors.NeonAccent
ESPHeader.Font = Enum.Font.GothamBlack
ESPHeader.TextSize = 14
ESPHeader.TextXAlignment = Enum.TextXAlignment.Left
ESPHeader.LayoutOrder = 100
ESPHeader.Parent = ContentFrame

local PlayerESPToggle = Instance.new("TextButton")
PlayerESPToggle.Name = "PlayerESPToggle"
PlayerESPToggle.Size = UDim2.new(1, -20, 0, 30)
PlayerESPToggle.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
PlayerESPToggle.Text = "👤 Подсветка игроков: ВЫКЛ"
PlayerESPToggle.TextColor3 = Colors.Text
PlayerESPToggle.Font = Enum.Font.GothamBold
PlayerESPToggle.TextSize = 12
PlayerESPToggle.BorderSizePixel = 0
PlayerESPToggle.LayoutOrder = 101
PlayerESPToggle.Parent = ContentFrame

local PlayerToggleCorner = Instance.new("UICorner")
PlayerToggleCorner.CornerRadius = UDim.new(0, 6)
PlayerToggleCorner.Parent = PlayerESPToggle

local ColorPreviewBox = Instance.new("Frame")
ColorPreviewBox.Size = UDim2.new(1, -20, 0, 30)
ColorPreviewBox.BackgroundColor3 = espColor
ColorPreviewBox.BorderSizePixel = 0
ColorPreviewBox.LayoutOrder = 102
ColorPreviewBox.Parent = ContentFrame

local PreviewBoxCorner = Instance.new("UICorner")
PreviewBoxCorner.CornerRadius = UDim.new(0, 6)
PreviewBoxCorner.Parent = ColorPreviewBox

local PreviewText = Instance.new("TextLabel")
PreviewText.Size = UDim2.new(1, 0, 1, 0)
PreviewText.BackgroundTransparency = 1
PreviewText.Text = "Текущий цвет"
PreviewText.TextColor3 = Color3.fromRGB(255, 255, 255)
PreviewText.Font = Enum.Font.GothamBold
PreviewText.TextSize = 12
PreviewText.Parent = ColorPreviewBox

local OpenRGBButton = Instance.new("TextButton")
OpenRGBButton.Size = UDim2.new(1, -20, 0, 30)
OpenRGBButton.BackgroundColor3 = Color3.fromRGB(70, 70, 70)
OpenRGBButton.Text = "🎨 Открыть панель RGB"
OpenRGBButton.TextColor3 = Colors.Text
OpenRGBButton.Font = Enum.Font.GothamBold
OpenRGBButton.TextSize = 12
OpenRGBButton.BorderSizePixel = 0
OpenRGBButton.LayoutOrder = 103
OpenRGBButton.Parent = ContentFrame

local OpenRGBCorner = Instance.new("UICorner")
OpenRGBCorner.CornerRadius = UDim.new(0, 6)
OpenRGBCorner.Parent = OpenRGBButton

local RGBPanel = Instance.new("Frame")
RGBPanel.Name = "RGBPanel"
RGBPanel.Size = UDim2.new(1, -20, 0, 80)
RGBPanel.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
RGBPanel.BorderSizePixel = 0
RGBPanel.Visible = false
RGBPanel.LayoutOrder = 104
RGBPanel.Parent = ContentFrame

local RGBCorner = Instance.new("UICorner")
RGBCorner.CornerRadius = UDim.new(0, 6)
RGBCorner.Parent = RGBPanel

local RGBInputFrame = Instance.new("Frame")
RGBInputFrame.Size = UDim2.new(1, -10, 1, -10)
RGBInputFrame.Position = UDim2.new(0, 5, 0, 5)
RGBInputFrame.BackgroundTransparency = 1
RGBInputFrame.Parent = RGBPanel

local RSliderFrame = Instance.new("Frame")
RSliderFrame.Size = UDim2.new(1, 0, 0, 20)
RSliderFrame.BackgroundTransparency = 1
RSliderFrame.Parent = RGBInputFrame

local RLabel = Instance.new("TextLabel")
RLabel.Size = UDim2.new(0, 20, 1, 0)
RLabel.BackgroundTransparency = 1
RLabel.Text = "R:"
RLabel.TextColor3 = Colors.Text
RLabel.Font = Enum.Font.Gotham
RLabel.TextSize = 12
RLabel.Parent = RSliderFrame

local RSlider = Instance.new("TextBox")
RSlider.Size = UDim2.new(1, -25, 1, 0)
RSlider.Position = UDim2.new(0, 25, 0, 0)
RSlider.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
RSlider.Text = "255"
RSlider.TextColor3 = Colors.Text
RSlider.Font = Enum.Font.Gotham
RSlider.TextSize = 12
RSlider.Parent = RSliderFrame

local RSliderCorner = Instance.new("UICorner")
RSliderCorner.CornerRadius = UDim.new(0, 4)
RSliderCorner.Parent = RSlider

local GSliderFrame = Instance.new("Frame")
GSliderFrame.Size = UDim2.new(1, 0, 0, 20)
GSliderFrame.Position = UDim2.new(0, 0, 0, 25)
GSliderFrame.BackgroundTransparency = 1
GSliderFrame.Parent = RGBInputFrame

local GLabel = Instance.new("TextLabel")
GLabel.Size = UDim2.new(0, 20, 1, 0)
GLabel.BackgroundTransparency = 1
GLabel.Text = "G:"
GLabel.TextColor3 = Colors.Text
GLabel.Font = Enum.Font.Gotham
GLabel.TextSize = 12
GLabel.Parent = GSliderFrame

local GSlider = Instance.new("TextBox")
GSlider.Size = UDim2.new(1, -25, 1, 0)
GSlider.Position = UDim2.new(0, 25, 0, 0)
GSlider.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
GSlider.Text = "0"
GSlider.TextColor3 = Colors.Text
GSlider.Font = Enum.Font.Gotham
GSlider.TextSize = 12
GSlider.Parent = GSliderFrame

local GSliderCorner = Instance.new("UICorner")
GSliderCorner.CornerRadius = UDim.new(0, 4)
GSliderCorner.Parent = GSlider

local BSliderFrame = Instance.new("Frame")
BSliderFrame.Size = UDim2.new(1, 0, 0, 20)
BSliderFrame.Position = UDim2.new(0, 0, 0, 50)
BSliderFrame.BackgroundTransparency = 1
BSliderFrame.Parent = RGBInputFrame

local BLabel = Instance.new("TextLabel")
BLabel.Size = UDim2.new(0, 20, 1, 0)
BLabel.BackgroundTransparency = 1
BLabel.Text = "B:"
BLabel.TextColor3 = Colors.Text
BLabel.Font = Enum.Font.Gotham
BLabel.TextSize = 12
BLabel.Parent = BSliderFrame

local BSlider = Instance.new("TextBox")
BSlider.Size = UDim2.new(1, -25, 1, 0)
BSlider.Position = UDim2.new(0, 25, 0, 0)
BSlider.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
BSlider.Text = "0"
BSlider.TextColor3 = Colors.Text
BSlider.Font = Enum.Font.Gotham
BSlider.TextSize = 12
BSlider.Parent = BSliderFrame

local BSliderCorner = Instance.new("UICorner")
BSliderCorner.CornerRadius = UDim.new(0, 4)
BSliderCorner.Parent = BSlider

local function updateColorFromText()
    local r = math.clamp(tonumber(RSlider.Text) or 255, 0, 255)
    local g = math.clamp(tonumber(GSlider.Text) or 0, 0, 255)
    local b = math.clamp(tonumber(BSlider.Text) or 0, 0, 255)
    RSlider.Text = tostring(r)
    GSlider.Text = tostring(g)
    BSlider.Text = tostring(b)
    local newColor = Color3.fromRGB(r, g, b)
    ColorPreviewBox.BackgroundColor3 = newColor
    setPlayerESPColor(newColor)
end

RSlider.FocusLost:Connect(updateColorFromText)
GSlider.FocusLost:Connect(updateColorFromText)
BSlider.FocusLost:Connect(updateColorFromText)

OpenRGBButton.MouseButton1Click:Connect(function()
    RGBPanel.Visible = not RGBPanel.Visible
    updateCanvasSize()
end)

PlayerESPToggle.MouseButton1Click:Connect(function()
    playerESPEnabled = not playerESPEnabled
    PlayerESPToggle.Text = playerESPEnabled and "👤 Подсветка игроков: ВКЛ" or "👤 Подсветка игроков: ВЫКЛ"
    PlayerESPToggle.BackgroundColor3 = playerESPEnabled and Color3.fromRGB(0, 120, 0) or Color3.fromRGB(60, 60, 60)
    togglePlayerESP(playerESPEnabled)
end)

-- ========== РАЗДЕЛ ПЕРЕМЕЩЕНИЕ ==========
local MovementHeader = Instance.new("TextLabel")
MovementHeader.Name = "MovementHeader"
MovementHeader.Size = UDim2.new(1, -20, 0, 25)
MovementHeader.BackgroundTransparency = 1
MovementHeader.Text = "🚀 ПЕРЕМЕЩЕНИЕ"
MovementHeader.TextColor3 = Colors.NeonAccent
MovementHeader.Font = Enum.Font.GothamBlack
MovementHeader.TextSize = 14
MovementHeader.TextXAlignment = Enum.TextXAlignment.Left
MovementHeader.LayoutOrder = 110
MovementHeader.Parent = ContentFrame

local walkhackToggle = Instance.new("TextButton")
walkhackToggle.Size = UDim2.new(1, -20, 0, 30)
walkhackToggle.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
walkhackToggle.Text = "🚶 Walkhack: ВЫКЛ"
walkhackToggle.TextColor3 = Colors.Text
walkhackToggle.Font = Enum.Font.GothamBold
walkhackToggle.TextSize = 12
walkhackToggle.BorderSizePixel = 0
walkhackToggle.LayoutOrder = 111
walkhackToggle.Parent = ContentFrame

local walkhackCorner = Instance.new("UICorner")
walkhackCorner.CornerRadius = UDim.new(0, 6)
walkhackCorner.Parent = walkhackToggle

local noclipToggle = Instance.new("TextButton")
noclipToggle.Size = UDim2.new(1, -20, 0, 30)
noclipToggle.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
noclipToggle.Text = "✈️ Fly: ВЫКЛ"
noclipToggle.TextColor3 = Colors.Text
noclipToggle.Font = Enum.Font.GothamBold
noclipToggle.TextSize = 12
noclipToggle.BorderSizePixel = 0
noclipToggle.LayoutOrder = 112
noclipToggle.Parent = ContentFrame

local noclipCorner = Instance.new("UICorner")
noclipCorner.CornerRadius = UDim.new(0, 6)
noclipCorner.Parent = noclipToggle

-- Слайдер скорости полёта
local flySpeedLabel = Instance.new("TextLabel")
flySpeedLabel.Size = UDim2.new(1, -20, 0, 20)
flySpeedLabel.BackgroundTransparency = 1
flySpeedLabel.Text = "Скорость полёта: 2500"
flySpeedLabel.TextColor3 = Color3.fromRGB(180, 180, 180)
flySpeedLabel.Font = Enum.Font.Gotham
flySpeedLabel.TextSize = 12
flySpeedLabel.TextXAlignment = Enum.TextXAlignment.Left
flySpeedLabel.LayoutOrder = 113
flySpeedLabel.Parent = ContentFrame

local flySpeedSlider = Instance.new("TextBox")
flySpeedSlider.Size = UDim2.new(1, -20, 0, 28)
flySpeedSlider.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
flySpeedSlider.Text = "2500"
flySpeedSlider.TextColor3 = Colors.Text
flySpeedSlider.Font = Enum.Font.Gotham
flySpeedSlider.TextSize = 12
flySpeedSlider.BorderSizePixel = 0
flySpeedSlider.LayoutOrder = 114
flySpeedSlider.Parent = ContentFrame

local flySpeedCorner = Instance.new("UICorner")
flySpeedCorner.CornerRadius = UDim.new(0, 6)
flySpeedCorner.Parent = flySpeedSlider

flySpeedSlider.FocusLost:Connect(function()
    local val = tonumber(flySpeedSlider.Text) or 2500
    val = math.clamp(val, 10, 10000)
    flySpeedSlider.Text = tostring(val)
    flySpeed = val
    flySpeedLabel.Text = "Скорость полёта: " .. val
end)

walkhackToggle.MouseButton1Click:Connect(function()
    setWalkhackEnabled(not walkhackEnabled)
    walkhackToggle.Text = walkhackEnabled and "🚶 Walkhack: ВКЛ" or "🚶 Walkhack: ВЫКЛ"
    walkhackToggle.BackgroundColor3 = walkhackEnabled and Color3.fromRGB(0, 120, 0) or Color3.fromRGB(60, 60, 60)
end)

noclipToggle.MouseButton1Click:Connect(function()
    setFlyEnabled(not flyEnabled)
    noclipToggle.Text = flyEnabled and "✈️ Fly: ВКЛ" or "✈️ Fly: ВЫКЛ"
    noclipToggle.BackgroundColor3 = flyEnabled and Color3.fromRGB(0, 120, 0) or Color3.fromRGB(60, 60, 60)
end)

-- ========== РАЗДЕЛ СКОРОСТЬ ==========
local SpeedHeader = Instance.new("TextLabel")
SpeedHeader.Name = "SpeedHeader"
SpeedHeader.Size = UDim2.new(1, -20, 0, 25)
SpeedHeader.BackgroundTransparency = 1
SpeedHeader.Text = "⚡ СКОРОСТЬ"
SpeedHeader.TextColor3 = Colors.NeonAccent
SpeedHeader.Font = Enum.Font.GothamBlack
SpeedHeader.TextSize = 14
SpeedHeader.TextXAlignment = Enum.TextXAlignment.Left
SpeedHeader.LayoutOrder = 120
SpeedHeader.Parent = ContentFrame

local walkSpeedLabel = Instance.new("TextLabel")
walkSpeedLabel.Size = UDim2.new(1, -20, 0, 20)
walkSpeedLabel.BackgroundTransparency = 1
walkSpeedLabel.Text = "Скорость ходьбы: 16"
walkSpeedLabel.TextColor3 = Color3.fromRGB(180, 180, 180)
walkSpeedLabel.Font = Enum.Font.Gotham
walkSpeedLabel.TextSize = 12
walkSpeedLabel.TextXAlignment = Enum.TextXAlignment.Left
walkSpeedLabel.LayoutOrder = 121
walkSpeedLabel.Parent = ContentFrame

local walkSpeedSlider = Instance.new("TextBox")
walkSpeedSlider.Size = UDim2.new(1, -20, 0, 28)
walkSpeedSlider.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
walkSpeedSlider.Text = "16"
walkSpeedSlider.TextColor3 = Colors.Text
walkSpeedSlider.Font = Enum.Font.Gotham
walkSpeedSlider.TextSize = 12
walkSpeedSlider.BorderSizePixel = 0
walkSpeedSlider.LayoutOrder = 122
walkSpeedSlider.Parent = ContentFrame

local walkSpeedCorner = Instance.new("UICorner")
walkSpeedCorner.CornerRadius = UDim.new(0, 6)
walkSpeedCorner.Parent = walkSpeedSlider

walkSpeedSlider.FocusLost:Connect(function()
    local val = tonumber(walkSpeedSlider.Text) or 16
    val = math.clamp(val, 0, 500)
    walkSpeedSlider.Text = tostring(val)
    walkSpeedLabel.Text = "Скорость ходьбы: " .. val
    local char = LocalPlayer.Character
    if char then
        local humanoid = char:FindFirstChild("Humanoid")
        if humanoid then humanoid.WalkSpeed = val end
    end
end)

local jumpPowerLabel = Instance.new("TextLabel")
jumpPowerLabel.Size = UDim2.new(1, -20, 0, 20)
jumpPowerLabel.BackgroundTransparency = 1
jumpPowerLabel.Text = "Высота прыжка: 50"
jumpPowerLabel.TextColor3 = Color3.fromRGB(180, 180, 180)
jumpPowerLabel.Font = Enum.Font.Gotham
jumpPowerLabel.TextSize = 12
jumpPowerLabel.TextXAlignment = Enum.TextXAlignment.Left
jumpPowerLabel.LayoutOrder = 123
jumpPowerLabel.Parent = ContentFrame

local jumpPowerSlider = Instance.new("TextBox")
jumpPowerSlider.Size = UDim2.new(1, -20, 0, 28)
jumpPowerSlider.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
jumpPowerSlider.Text = "50"
jumpPowerSlider.TextColor3 = Colors.Text
jumpPowerSlider.Font = Enum.Font.Gotham
jumpPowerSlider.TextSize = 12
jumpPowerSlider.BorderSizePixel = 0
jumpPowerSlider.LayoutOrder = 124
jumpPowerSlider.Parent = ContentFrame

local jumpPowerCorner = Instance.new("UICorner")
jumpPowerCorner.CornerRadius = UDim.new(0, 6)
jumpPowerCorner.Parent = jumpPowerSlider

jumpPowerSlider.FocusLost:Connect(function()
    local val = tonumber(jumpPowerSlider.Text) or 50
    val = math.clamp(val, 0, 500)
    jumpPowerSlider.Text = tostring(val)
    jumpPowerLabel.Text = "Высота прыжка: " .. val
    local char = LocalPlayer.Character
    if char then
        local humanoid = char:FindFirstChild("Humanoid")
        if humanoid then humanoid.JumpPower = val end
    end
end)

-- ========== РАЗДЕЛ ХП - РЕГЕНЕРАЦИЯ ==========
local HPHeader = Instance.new("TextLabel")
HPHeader.Name = "HPHeader"
HPHeader.Size = UDim2.new(1, -20, 0, 25)
HPHeader.BackgroundTransparency = 1
HPHeader.Text = "❤️ ХП — РЕГЕНЕРАЦИЯ"
HPHeader.TextColor3 = Colors.NeonAccent
HPHeader.Font = Enum.Font.GothamBlack
HPHeader.TextSize = 14
HPHeader.TextXAlignment = Enum.TextXAlignment.Left
HPHeader.LayoutOrder = 125
HPHeader.Parent = ContentFrame

local maxHealthLabel = Instance.new("TextLabel")
maxHealthLabel.Size = UDim2.new(1, -20, 0, 20)
maxHealthLabel.BackgroundTransparency = 1
maxHealthLabel.Text = "Множитель макс. HP: x1"
maxHealthLabel.TextColor3 = Color3.fromRGB(180, 180, 180)
maxHealthLabel.Font = Enum.Font.Gotham
maxHealthLabel.TextSize = 12
maxHealthLabel.TextXAlignment = Enum.TextXAlignment.Left
maxHealthLabel.LayoutOrder = 126
maxHealthLabel.Parent = ContentFrame

local maxHealthSlider = Instance.new("TextBox")
maxHealthSlider.Size = UDim2.new(1, -20, 0, 28)
maxHealthSlider.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
maxHealthSlider.Text = "1"
maxHealthSlider.TextColor3 = Colors.Text
maxHealthSlider.Font = Enum.Font.Gotham
maxHealthSlider.TextSize = 12
maxHealthSlider.BorderSizePixel = 0
maxHealthSlider.LayoutOrder = 127
maxHealthSlider.Parent = ContentFrame

local maxHealthCorner = Instance.new("UICorner")
maxHealthCorner.CornerRadius = UDim.new(0, 6)
maxHealthCorner.Parent = maxHealthSlider

maxHealthSlider.FocusLost:Connect(function()
    local val = tonumber(maxHealthSlider.Text) or 1
    val = math.clamp(val, 1, 100)
    maxHealthSlider.Text = tostring(val)
    maxHealthMultiplier = val
    maxHealthLabel.Text = "Множитель макс. HP: x" .. val
    local char = LocalPlayer.Character
    if char then
        applyMaxHealth(char)
    end
end)

local regenToggle = Instance.new("TextButton")
regenToggle.Size = UDim2.new(1, -20, 0, 30)
regenToggle.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
regenToggle.Text = "💚 Регенерация HP: ВЫКЛ"
regenToggle.TextColor3 = Colors.Text
regenToggle.Font = Enum.Font.GothamBold
regenToggle.TextSize = 12
regenToggle.BorderSizePixel = 0
regenToggle.LayoutOrder = 128
regenToggle.Parent = ContentFrame

local regenCorner = Instance.new("UICorner")
regenCorner.CornerRadius = UDim.new(0, 6)
regenCorner.Parent = regenToggle

regenToggle.MouseButton1Click:Connect(function()
    setHealthRegenEnabled(not healthRegenEnabled)
    regenToggle.Text = healthRegenEnabled and "💚 Регенерация HP: ВКЛ" or "💚 Регенерация HP: ВЫКЛ"
    regenToggle.BackgroundColor3 = healthRegenEnabled and Color3.fromRGB(0, 120, 0) or Color3.fromRGB(60, 60, 60)
end)

local regenAmountLabel = Instance.new("TextLabel")
regenAmountLabel.Size = UDim2.new(1, -20, 0, 20)
regenAmountLabel.BackgroundTransparency = 1
regenAmountLabel.Text = "Восстановление за тик: 5"
regenAmountLabel.TextColor3 = Color3.fromRGB(180, 180, 180)
regenAmountLabel.Font = Enum.Font.Gotham
regenAmountLabel.TextSize = 12
regenAmountLabel.TextXAlignment = Enum.TextXAlignment.Left
regenAmountLabel.LayoutOrder = 129
regenAmountLabel.Parent = ContentFrame

local regenAmountSlider = Instance.new("TextBox")
regenAmountSlider.Size = UDim2.new(1, -20, 0, 28)
regenAmountSlider.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
regenAmountSlider.Text = "5"
regenAmountSlider.TextColor3 = Colors.Text
regenAmountSlider.Font = Enum.Font.Gotham
regenAmountSlider.TextSize = 12
regenAmountSlider.BorderSizePixel = 0
regenAmountSlider.LayoutOrder = 130
regenAmountSlider.Parent = ContentFrame

local regenAmountCorner = Instance.new("UICorner")
regenAmountCorner.CornerRadius = UDim.new(0, 6)
regenAmountCorner.Parent = regenAmountSlider

regenAmountSlider.FocusLost:Connect(function()
    local val = tonumber(regenAmountSlider.Text) or 5
    val = math.clamp(val, 1, 1000)
    regenAmountSlider.Text = tostring(val)
    regenAmount = val
    regenAmountLabel.Text = "Восстановление за тик: " .. val
end)

local godModeToggle = Instance.new("TextButton")
godModeToggle.Size = UDim2.new(1, -20, 0, 30)
godModeToggle.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
godModeToggle.Text = "🛡️ Режим Бога: ВЫКЛ"
godModeToggle.TextColor3 = Colors.Text
godModeToggle.Font = Enum.Font.GothamBold
godModeToggle.TextSize = 12
godModeToggle.BorderSizePixel = 0
godModeToggle.LayoutOrder = 131
godModeToggle.Parent = ContentFrame

local godCorner = Instance.new("UICorner")
godCorner.CornerRadius = UDim.new(0, 6)
godCorner.Parent = godModeToggle

godModeToggle.MouseButton1Click:Connect(function()
    setGodModeEnabled(not godModeEnabled)
    godModeToggle.Text = godModeEnabled and "🛡️ Режим Бога: ВКЛ" or "🛡️ Режим Бога: ВЫКЛ"
    godModeToggle.BackgroundColor3 = godModeEnabled and Color3.fromRGB(0, 120, 0) or Color3.fromRGB(60, 60, 60)
end)

-- ========== РАЗДЕЛ АНТИ ==========
local AntiHeader = Instance.new("TextLabel")
AntiHeader.Name = "AntiHeader"
AntiHeader.Size = UDim2.new(1, -20, 0, 25)
AntiHeader.BackgroundTransparency = 1
AntiHeader.Text = "🛡️ АНТИ"
AntiHeader.TextColor3 = Colors.NeonAccent
AntiHeader.Font = Enum.Font.GothamBlack
AntiHeader.TextSize = 14
AntiHeader.TextXAlignment = Enum.TextXAlignment.Left
AntiHeader.LayoutOrder = 140
AntiHeader.Parent = ContentFrame

local antiAFKToggle = Instance.new("TextButton")
antiAFKToggle.Size = UDim2.new(1, -20, 0, 30)
antiAFKToggle.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
antiAFKToggle.Text = "⏳ Анти-АФК: ВЫКЛ"
antiAFKToggle.TextColor3 = Colors.Text
antiAFKToggle.Font = Enum.Font.GothamBold
antiAFKToggle.TextSize = 12
antiAFKToggle.BorderSizePixel = 0
antiAFKToggle.LayoutOrder = 141
antiAFKToggle.Parent = ContentFrame

local antiAFKCorner = Instance.new("UICorner")
antiAFKCorner.CornerRadius = UDim.new(0, 6)
antiAFKCorner.Parent = antiAFKToggle

local antiKickToggle = Instance.new("TextButton")
antiKickToggle.Size = UDim2.new(1, -20, 0, 30)
antiKickToggle.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
antiKickToggle.Text = "🚫 Анти-Кик: ВЫКЛ"
antiKickToggle.TextColor3 = Colors.Text
antiKickToggle.Font = Enum.Font.GothamBold
antiKickToggle.TextSize = 12
antiKickToggle.BorderSizePixel = 0
antiKickToggle.LayoutOrder = 142
antiKickToggle.Parent = ContentFrame

local antiKickCorner = Instance.new("UICorner")
antiKickCorner.CornerRadius = UDim.new(0, 6)
antiKickCorner.Parent = antiKickToggle

local antiBanToggle = Instance.new("TextButton")
antiBanToggle.Size = UDim2.new(1, -20, 0, 30)
antiBanToggle.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
antiBanToggle.Text = "🔒 Анти-Бан: ВЫКЛ"
antiBanToggle.TextColor3 = Colors.Text
antiBanToggle.Font = Enum.Font.GothamBold
antiBanToggle.TextSize = 12
antiBanToggle.BorderSizePixel = 0
antiBanToggle.LayoutOrder = 143
antiBanToggle.Parent = ContentFrame

local antiBanCorner = Instance.new("UICorner")
antiBanCorner.CornerRadius = UDim.new(0, 6)
antiBanCorner.Parent = antiBanToggle

-- Новая кнопка Анти-Рагдолл
local antiRagdollToggle = Instance.new("TextButton")
antiRagdollToggle.Size = UDim2.new(1, -20, 0, 30)
antiRagdollToggle.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
antiRagdollToggle.Text = "🧟 Анти-Рагдолл: ВЫКЛ"
antiRagdollToggle.TextColor3 = Colors.Text
antiRagdollToggle.Font = Enum.Font.GothamBold
antiRagdollToggle.TextSize = 12
antiRagdollToggle.BorderSizePixel = 0
antiRagdollToggle.LayoutOrder = 144
antiRagdollToggle.Parent = ContentFrame

local antiRagdollCorner = Instance.new("UICorner")
antiRagdollCorner.CornerRadius = UDim.new(0, 6)
antiRagdollCorner.Parent = antiRagdollToggle

-- Обработчики анти-функций
antiAFKToggle.MouseButton1Click:Connect(function()
    setAntiAFKEnabled(not antiAFKEnabled)
    antiAFKToggle.Text = antiAFKEnabled and "⏳ Анти-АФК: ВКЛ" or "⏳ Анти-АФК: ВЫКЛ"
    antiAFKToggle.BackgroundColor3 = antiAFKEnabled and Color3.fromRGB(0, 120, 0) or Color3.fromRGB(60, 60, 60)
end)

antiKickToggle.MouseButton1Click:Connect(function()
    antiKickEnabled = not antiKickEnabled
    antiKickToggle.Text = antiKickEnabled and "🚫 Анти-Кик: ВКЛ" or "🚫 Анти-Кик: ВЫКЛ"
    antiKickToggle.BackgroundColor3 = antiKickEnabled and Color3.fromRGB(0, 120, 0) or Color3.fromRGB(60, 60, 60)
    if antiKickEnabled then
        setupAntiKick()
    end
end)

antiBanToggle.MouseButton1Click:Connect(function()
    antiBanEnabled = not antiBanEnabled
    antiBanToggle.Text = antiBanEnabled and "🔒 Анти-Бан: ВКЛ" or "🔒 Анти-Бан: ВЫКЛ"
    antiBanToggle.BackgroundColor3 = antiBanEnabled and Color3.fromRGB(0, 120, 0) or Color3.fromRGB(60, 60, 60)
    if antiBanEnabled then
        enableAntiBan()
    end
end)

antiRagdollToggle.MouseButton1Click:Connect(function()
    setAntiRagdollEnabled(not antiRagdollEnabled)
    antiRagdollToggle.Text = antiRagdollEnabled and "🧟 Анти-Рагдолл: ВКЛ" or "🧟 Анти-Рагдолл: ВЫКЛ"
    antiRagdollToggle.BackgroundColor3 = antiRagdollEnabled and Color3.fromRGB(0, 120, 0) or Color3.fromRGB(60, 60, 60)
end)

-- === КНОПКА "ЗАКРЫТЬ ЧИТ" ===
local CloseCheatButton = Instance.new("TextButton")
CloseCheatButton.Name = "CloseCheatButton"
CloseCheatButton.Size = UDim2.new(1, -20, 0, 35)
CloseCheatButton.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
CloseCheatButton.Text = "❌ ЗАКРЫТЬ ЧИТ (ПОЛНОСТЬЮ)"
CloseCheatButton.TextColor3 = Colors.Text
CloseCheatButton.Font = Enum.Font.GothamBlack
CloseCheatButton.TextSize = 13
CloseCheatButton.BorderSizePixel = 0
CloseCheatButton.LayoutOrder = 200
CloseCheatButton.Parent = ContentFrame

local CloseCheatCorner = Instance.new("UICorner")
CloseCheatCorner.CornerRadius = UDim.new(0, 8)
CloseCheatCorner.Parent = CloseCheatButton

-- Функция полного закрытия и сброса
local function fullCleanup()
    setFlyEnabled(false)
    setWalkhackEnabled(false)
    setAntiAFKEnabled(false)
    setHealthRegenEnabled(false)
    setGodModeEnabled(false)
    setAntiRagdollEnabled(false)
    togglePlayerESP(false)
    PlayerESPToggle.Text = "👤 Подсветка игроков: ВЫКЛ"
    PlayerESPToggle.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
    
    for _, hl in pairs(playerHighlights) do
        hl:Destroy()
    end
    playerHighlights = {}
    
    local char = LocalPlayer.Character
    if char then
        local humanoid = char:FindFirstChild("Humanoid")
        if humanoid then
            humanoid.WalkSpeed = 16
            humanoid.JumpPower = 50
            humanoid.MaxHealth = originalMaxHealth
            humanoid.Health = math.min(humanoid.Health, originalMaxHealth)
            humanoid.PlatformStand = false
        end
        for _, part in ipairs(char:GetDescendants()) do
            if part:IsA("BasePart") then
                part.CanCollide = true
            end
        end
    end
    
    if characterAddedConnection then characterAddedConnection:Disconnect() end
    if walkhackConnection then walkhackConnection:Disconnect() end
    if flyConnection then flyConnection:Disconnect() end
    if antiAFKConnection then antiAFKConnection:Disconnect() end
    if healthRegenConnection then healthRegenConnection:Disconnect() end
    if antiRagdollConnection then antiRagdollConnection:Disconnect() end
    if bodyVelocity then bodyVelocity:Destroy() end
    
    TeleportFolder:Destroy()
    ScreenGui:Destroy()
    
    print("[Universal Cheat] Чит полностью закрыт и сброшен.")
end

CloseCheatButton.MouseButton1Click:Connect(fullCleanup)

-- Загрузка существующих точек
for _, part in ipairs(TeleportFolder:GetChildren()) do
    if part:IsA("BasePart") then
        createTeleportItem(part)
        part.Transparency = 1
    end
end

-- === СВЁРНУТАЯ ПАНЕЛЬ ===
local MinimizedBar = Instance.new("Frame")
MinimizedBar.Name = "MinimizedBar"
MinimizedBar.Size = UDim2.new(0, 220, 0, 28)
MinimizedBar.Position = UDim2.new(0.5, -110, 0, 8)
MinimizedBar.BackgroundColor3 = Colors.TitleBar
MinimizedBar.BorderSizePixel = 0
MinimizedBar.Visible = false
MinimizedBar.Parent = ScreenGui

local MinBarCorner = Instance.new("UICorner")
MinBarCorner.CornerRadius = UDim.new(0, 8)
MinBarCorner.Parent = MinimizedBar

local MinBarText = Instance.new("TextLabel")
MinBarText.Size = UDim2.new(1, 0, 1, 0)
MinBarText.BackgroundTransparency = 1
MinBarText.Text = "Universal Cheat (нажмите)"
MinBarText.TextColor3 = Colors.Text
MinBarText.Font = Enum.Font.GothamBold
MinBarText.TextSize = 13
MinBarText.Parent = MinimizedBar

local RestoreButton = Instance.new("TextButton")
RestoreButton.Size = UDim2.new(1, 0, 1, 0)
RestoreButton.BackgroundTransparency = 1
RestoreButton.Text = ""
RestoreButton.Parent = MinimizedBar

local originalPanelPos = MainPanel.Position
local originalPanelSize = MainPanel.Size

local function minimizePanel()
    if isMinimized then return end
    isMinimized = true
    menuVisible = false
    originalPanelPos = MainPanel.Position
    originalPanelSize = MainPanel.Size
    MainPanel.Visible = false
    MinimizedBar.Visible = true
    MinimizedBar.BackgroundTransparency = 1
    TweenService:Create(MinimizedBar, TweenInfo.new(0.2), {BackgroundTransparency = 0}):Play()
    TweenService:Create(MinimizedBar, TweenInfo.new(0.25, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
        Size = UDim2.new(0, 260, 0, 40)
    }):Play()
    TweenService:Create(MinBarText, TweenInfo.new(0.25), {TextSize = 16}):Play()
end

local function restorePanel()
    if not isMinimized then return end
    isMinimized = false
    menuVisible = true
    TweenService:Create(MinimizedBar, TweenInfo.new(0.2), {
        Size = UDim2.new(0, 220, 0, 28),
        BackgroundTransparency = 1
    }):Play()
    TweenService:Create(MinBarText, TweenInfo.new(0.2), {TextSize = 13}):Play()
    task.wait(0.2)
    MinimizedBar.Visible = false
    MainPanel.Visible = true
    MainPanel.Size = originalPanelSize
    MainPanel.Position = originalPanelPos
end

local function toggleVisibility()
    if isMinimized then
        restorePanel()
        return
    end
    menuVisible = not menuVisible
    MainPanel.Visible = menuVisible
    if not menuVisible then
        originalPanelPos = MainPanel.Position
    end
end

-- === ПЕРЕТАСКИВАНИЕ ===
TitleBar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 and not isMinimized then
        isDragging = true
        dragStartMouse = UserInputService:GetMouseLocation()
        dragStartPanelPos = MainPanel.AbsolutePosition
        input.UserInputState = Enum.UserInputState.Begin
    end
end)

TitleBar.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        isDragging = false
    end
end)

RunService.RenderStepped:Connect(function()
    if isDragging and not isMinimized then
        local currentMouse = UserInputService:GetMouseLocation()
        local delta = currentMouse - dragStartMouse
        local newPos = dragStartPanelPos + delta
        local screenSize = Workspace.CurrentCamera.ViewportSize
        newPos = Vector2.new(
            math.clamp(newPos.X, 0, screenSize.X - MainPanel.AbsoluteSize.X),
            math.clamp(newPos.Y, 0, screenSize.Y - MainPanel.AbsoluteSize.Y)
        )
        MainPanel.Position = UDim2.new(0, newPos.X, 0, newPos.Y)
    end
end)

local toggleDragging = false
local toggleDragStartMouse = nil
local toggleDragStartPos = nil

ToggleButton.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        toggleDragging = true
        toggleDragStartMouse = UserInputService:GetMouseLocation()
        toggleDragStartPos = ToggleButton.AbsolutePosition
        input.UserInputState = Enum.UserInputState.Begin
    end
end)

ToggleButton.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        toggleDragging = false
    end
end)

RunService.RenderStepped:Connect(function()
    if toggleDragging then
        local currentMouse = UserInputService:GetMouseLocation()
        local delta = currentMouse - toggleDragStartMouse
        local newPos = toggleDragStartPos + delta
        local screenSize = Workspace.CurrentCamera.ViewportSize
        local btnSize = ToggleButton.AbsoluteSize
        newPos = Vector2.new(
            math.clamp(newPos.X, 0, screenSize.X - btnSize.X),
            math.clamp(newPos.Y, 0, screenSize.Y - btnSize.Y)
        )
        ToggleButton.Position = UDim2.new(0, newPos.X, 0, newPos.Y)
    end
end)

ToggleButton.MouseButton1Click:Connect(function()
    toggleVisibility()
    TweenService:Create(ToggleButton, TweenInfo.new(0.1), {Size = UDim2.new(0, 60, 0, 60)}):Play()
    task.wait(0.1)
    TweenService:Create(ToggleButton, TweenInfo.new(0.1), {Size = UDim2.new(0, 55, 0, 55)}):Play()
end)

CloseButton.MouseButton1Click:Connect(function()
    menuVisible = false
    MainPanel.Visible = false
    isMinimized = false
    MinimizedBar.Visible = false
end)

MinimizeButton.MouseButton1Click:Connect(minimizePanel)
RestoreButton.MouseButton1Click:Connect(restorePanel)

UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.G then
        toggleVisibility()
    end
end)

-- Обработка игроков для ESP
local playerAddedMainConn
local playerRemovingConn

local function onPlayerAdded(player)
    if player == LocalPlayer then return end
    player.CharacterAdded:Connect(function(character)
        if playerESPEnabled then
            local existing = playerHighlights[player]
            if existing then
                existing.Adornee = character
            else
                playerHighlights[player] = createHighlight(character, espColor, "PlayerESP_")
            end
        end
    end)
end

for _, player in ipairs(Players:GetPlayers()) do
    onPlayerAdded(player)
end
playerAddedMainConn = Players.PlayerAdded:Connect(onPlayerAdded)

playerRemovingConn = Players.PlayerRemoving:Connect(function(player)
    local hl = playerHighlights[player]
    if hl then
        hl:Destroy()
        playerHighlights[player] = nil
    end
end)

-- Автоматическое обновление CanvasSize
ContentFrame.ChildAdded:Connect(updateCanvasSize)
ContentFrame.ChildRemoved:Connect(updateCanvasSize)
UIListLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(updateCanvasSize)

updateCanvasSize()

print("[Universal Cheat] Загружен. Анти-Рагдолл добавлен.")
