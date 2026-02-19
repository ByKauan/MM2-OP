local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local player = Players.LocalPlayer

-- ScreenGui
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "Tps"
screenGui.Parent = player:WaitForChild("PlayerGui")
screenGui.ResetOnSpawn = false
screenGui.DisplayOrder = 10

-- ScrollFrame para botões
local scrollFrame = Instance.new("ScrollingFrame")
scrollFrame.Size = UDim2.new(1, -20, 1, -80)
scrollFrame.Position = UDim2.new(0, 10, 0, 70)
scrollFrame.BackgroundTransparency = 1
scrollFrame.BorderSizePixel = 1
scrollFrame.ScrollBarThickness = 8
scrollFrame.ScrollBarImageColor3 = Color3.fromRGB(150, 50, 200)
scrollFrame.Parent = nil

local scrollListLayout = Instance.new("UIListLayout")
scrollListLayout.SortOrder = Enum.SortOrder.LayoutOrder
scrollListLayout.Padding = UDim.new(0, 6)
scrollListLayout.Parent = scrollFrame

scrollFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
scrollListLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    scrollFrame.CanvasSize = UDim2.new(0, 0, 0, scrollListLayout.AbsoluteContentSize.Y + 10)
end)

-- Função de Teleporte
local function teleportToPosition(posName, position)
    if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
        player.Character.HumanoidRootPart.CFrame = CFrame.new(position)
        print("✨ TP " .. posName)
    end
end

-- BRING TIGHT (mantido igual)
local bringEnabled = false
local bringConnections = {}

local function toggleBring()
    bringEnabled = not bringEnabled
    
    if bringEnabled then
        for _, otherPlayer in pairs(Players:GetPlayers()) do
            if otherPlayer ~= player and otherPlayer.Character and otherPlayer.Character:FindFirstChild("HumanoidRootPart") then
                local conn
                conn = RunService.Heartbeat:Connect(function()
                    if otherPlayer.Character and otherPlayer.Character:FindFirstChild("HumanoidRootPart") and 
                       player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
                        local myPos = player.Character.HumanoidRootPart.Position
                        local lookDir = player.Character.HumanoidRootPart.CFrame.LookVector
                        local targetPos = myPos + (lookDir * 3)
                        otherPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(targetPos)
                    else
                        conn:Disconnect()
                    end
                end)
                bringConnections[otherPlayer] = conn
            end
        end
        print("👥 Bring TIGHT ATIVADO! (3 studs na frente)")
    else
        for _, conn in pairs(bringConnections) do
            if conn then conn:Disconnect() end
        end
        bringConnections = {}
        print("👥 Bring TIGHT DESATIVADO!")
    end
end

-- ESP Murder Mystery 2 (mantido)
local espEnabled = false
local espHighlights = {}

local function toggleMurderESP()
    espEnabled = not espEnabled
    
    if espEnabled then
        for _, otherPlayer in pairs(Players:GetPlayers()) do
            if otherPlayer ~= player and otherPlayer.Character then
                local highlight = Instance.new("Highlight")
                highlight.Name = "MurderESP"
                highlight.Adornee = otherPlayer.Character
                highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                highlight.Parent = workspace.CurrentCamera
                
                local function updateHighlight()
                    if otherPlayer.Character and otherPlayer.Character:FindFirstChild("HumanoidRootPart") then
                        local knife = otherPlayer.Backpack:FindFirstChild("Knife") or 
                                     otherPlayer.Character:FindFirstChild("Knife")
                        
                        local gun = otherPlayer.Backpack:FindFirstChild("Gun") or 
                                   otherPlayer.Character:FindFirstChild("Gun")
                        
                        if knife then
                            highlight.FillColor = Color3.fromRGB(255, 0, 0)
                            highlight.OutlineColor = Color3.fromRGB(255, 255, 0)
                            highlight.FillTransparency = 0.2
                            highlight.OutlineTransparency = 0
                        elseif gun then
                            highlight.FillColor = Color3.fromRGB(0, 100, 255)
                            highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
                            highlight.FillTransparency = 0.2
                            highlight.OutlineTransparency = 0
                        else
                            highlight.FillTransparency = 1
                            highlight.OutlineTransparency = 1
                        end
                    end
                end
                
                updateHighlight()
                espHighlights[otherPlayer] = {highlight, updateHighlight}
                
                local conn = RunService.Heartbeat:Connect(updateHighlight)
                espHighlights[otherPlayer].connection = conn
            end
        end
        print("🔍 Murder Mystery ESP ATIVADO!")
    else
        for playerObj, data in pairs(espHighlights) do
            if data[1] then data[1]:Destroy() end
            if data.connection then data.connection:Disconnect() end
        end
        espHighlights = {}
        print("🔍 Murder Mystery ESP DESATIVADO!")
    end
end

-- Botão Lobby (FUNDOS INVISÍVEIS)
local lobbyBtn = Instance.new("TextButton")
lobbyBtn.Size = UDim2.new(1, -20, 0, 60)
lobbyBtn.BackgroundTransparency = 1 -- INVISÍVEL
lobbyBtn.Text = "Ｌｏｂｂｙ"
lobbyBtn.TextColor3 = Color3.new(1, 1, 1)
lobbyBtn.TextScaled = true
lobbyBtn.Font = Enum.Font.GothamBold
lobbyBtn.TextStrokeTransparency = 0
lobbyBtn.TextStrokeColor3 = Color3.new(0, 0, 0)
lobbyBtn.LayoutOrder = 1
lobbyBtn.Parent = scrollFrame

lobbyBtn.MouseButton1Click:Connect(function()
    teleportToPosition("Ｌｏｂｂｙ", Vector3.new(362, 521, 11))
end)

-- Botão Bring TIGHT (FUNDOS INVISÍVEIS)
local bringBtn = Instance.new("TextButton")
bringBtn.Size = UDim2.new(1, -20, 0, 60)
bringBtn.BackgroundTransparency = 1 -- INVISÍVEL
bringBtn.Text = "Ｂｒｉｎｇ　ＯＦＦ"
bringBtn.TextColor3 = Color3.new(1, 1, 1)
bringBtn.TextScaled = true
bringBtn.Font = Enum.Font.GothamBold
bringBtn.TextStrokeTransparency = 0
bringBtn.TextStrokeColor3 = Color3.new(0, 0, 0)
bringBtn.LayoutOrder = 2
bringBtn.Parent = scrollFrame

bringBtn.MouseButton1Click:Connect(function()
    toggleBring()
    if bringEnabled then
        bringBtn.Text = "Ｂｒｉｎｇ　ＯＮ"
        bringBtn.TextColor3 = Color3.new(0, 1, 0)
    else
        bringBtn.Text = "Ｂｒｉｎｇ　ＯＦＦ"
        bringBtn.TextColor3 = Color3.new(1, 1, 1)
    end
end)

-- Botão Murder Mystery ESP (FUNDOS INVISÍVEIS)
local murderEspBtn = Instance.new("TextButton")
murderEspBtn.Size = UDim2.new(1, -20, 0, 60)
murderEspBtn.BackgroundTransparency = 1 -- INVISÍVEL
murderEspBtn.Text = "ＥＳＰ　ＯＦＦ"
murderEspBtn.TextColor3 = Color3.new(1, 1, 1)
murderEspBtn.TextScaled = true
murderEspBtn.Font = Enum.Font.GothamBold
murderEspBtn.TextStrokeTransparency = 0
murderEspBtn.TextStrokeColor3 = Color3.new(0, 0, 0)
murderEspBtn.LayoutOrder = 3
murderEspBtn.Parent = scrollFrame

murderEspBtn.MouseButton1Click:Connect(function()
    toggleMurderESP()
    if espEnabled then
        murderEspBtn.Text = "ＥＳＰ　ＯＮ"
        murderEspBtn.TextColor3 = Color3.new(1, 0.5, 0)
    else
        murderEspBtn.Text = "ＥＳＰ　ＯＦＦ"
        murderEspBtn.TextColor3 = Color3.new(1, 1, 1)
    end
end)

-- Botão Vote Room (FUNDOS INVISÍVEIS)
local voteRoomBtn = Instance.new("TextButton")
voteRoomBtn.Size = UDim2.new(1, -20, 0, 60)
voteRoomBtn.BackgroundTransparency = 1 -- INVISÍVEL
voteRoomBtn.Text = "Ｖｏｔｅ　Ｒｏｏｍ"
voteRoomBtn.TextColor3 = Color3.new(1, 1, 1)
voteRoomBtn.TextScaled = true
voteRoomBtn.Font = Enum.Font.GothamBold
voteRoomBtn.TextStrokeTransparency = 0
voteRoomBtn.TextStrokeColor3 = Color3.new(0, 0, 0)
voteRoomBtn.LayoutOrder = 4
voteRoomBtn.Parent = scrollFrame

voteRoomBtn.MouseButton1Click:Connect(function()
    teleportToPosition("Ｖｏｔｅ　Ｒｏｏｍ", Vector3.new(362, 524, 60))
end)

-- GUI PRINCIPAL (igual)
local toggleBtn = Instance.new("ImageButton")
toggleBtn.Name = "ToggleBtn"
toggleBtn.Size = UDim2.new(0, 100, 0, 100)
toggleBtn.Position = UDim2.new(0, 20, 0.5, -50)
toggleBtn.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
toggleBtn.Image = "rbxassetid://113040653096663"
toggleBtn.ImageColor3 = Color3.new(1,1,1)
toggleBtn.ImageTransparency = 0
toggleBtn.ScaleType = Enum.ScaleType.Fit
toggleBtn.ZIndex = 1
toggleBtn.Parent = screenGui

local toggleCorner = Instance.new("UICorner")
toggleCorner.CornerRadius = UDim.new(0, 50)
toggleCorner.Parent = toggleBtn

local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 400, 0, 350)
mainFrame.Position = UDim2.new(0.5, -200, 0.5, -175)
mainFrame.BackgroundColor3 = Color3.new(0.15, 0.15, 0.2)
mainFrame.BackgroundTransparency = 0.1
mainFrame.BorderSizePixel = 0
mainFrame.Visible = false
mainFrame.ZIndex = 0
mainFrame.Parent = screenGui

local mainCorner = Instance.new("UICorner")
mainCorner.CornerRadius = UDim.new(0, 18)
mainCorner.Parent = mainFrame

local backgroundImage = Instance.new("ImageLabel")
backgroundImage.Name = "BackgroundImage"
backgroundImage.Size = UDim2.new(1, 0, 1, 0)
backgroundImage.Position = UDim2.new(0, 0, 0, 0)
backgroundImage.BackgroundTransparency = 1
backgroundImage.Image = "rbxassetid://104454262528830"
backgroundImage.ImageTransparency = 0
backgroundImage.ScaleType = Enum.ScaleType.Tile
backgroundImage.ZIndex = 1
backgroundImage.Parent = mainFrame

local gradient = Instance.new("UIGradient")
gradient.Color = ColorSequence.new{
    ColorSequenceKeypoint.new(0, Color3.fromRGB(25, 25, 35)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(45, 45, 60))
}
gradient.Rotation = 45
gradient.Parent = mainFrame

local header = Instance.new("Frame")
header.Name = "Header"
header.Size = UDim2.new(1, 0, 0, 65)
header.BackgroundTransparency = 1
header.Parent = mainFrame

local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 40, 0, 40)
closeBtn.Position = UDim2.new(1, -50, 0, 12)
closeBtn.BackgroundColor3 = Color3.fromRGB(255, 80, 80)
closeBtn.Text = "X"
closeBtn.TextColor3 = Color3.new(1,1,1)
closeBtn.TextScaled = true
closeBtn.Font = Enum.Font.GothamBold
closeBtn.ZIndex = 600
closeBtn.Parent = header

local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(0, 20)
closeCorner.Parent = closeBtn

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -60, 1, 0)
title.Position = UDim2.new(0, 20, 0, 0)
title.BackgroundTransparency = 1
title.Text = "Bucetinha Hub"
title.TextColor3 = Color3.new(1,1,1)
title.TextScaled = true
title.Font = Enum.Font.GothamBold
title.TextXAlignment = Enum.TextXAlignment.Left
title.ZIndex = 600
title.Parent = header

scrollFrame.Parent = mainFrame

-- EVENTOS GUI
toggleBtn.MouseButton1Click:Connect(function()
    mainFrame.Visible = not mainFrame.Visible
    toggleBtn.BackgroundColor3 = mainFrame.Visible and Color3.fromRGB(50, 255, 50) or Color3.fromRGB(255, 50, 50)
end)

closeBtn.MouseButton1Click:Connect(function()
    mainFrame.Visible = false
    toggleBtn.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
end)

-- ARRASTO
local dragging, dragStart, startPos = false
header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = mainFrame.Position
    end
end)

header.InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - dragStart
        mainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)

header.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = false
    end
end)
