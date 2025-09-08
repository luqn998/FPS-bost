-- Checar se a GUI já existe
if game.CoreGui:FindFirstChild("⚡BoostGUI") then
    game.CoreGui["⚡BoostGUI"]:Destroy()
end

local player = game.Players.LocalPlayer
local CoreGui = game:GetService("CoreGui")
local UserInputService = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")
local RunService = game:GetService("RunService")
local Players = game:GetService("Players")

-- Criar ScreenGui
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "⚡BoostGUI"
screenGui.ResetOnSpawn = false
screenGui.Parent = CoreGui

-- Frame principal
local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 220, 0, 230)
mainFrame.Position = UDim2.new(0.5, -110, 0.5, -115)
mainFrame.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
mainFrame.BorderSizePixel = 0
mainFrame.AnchorPoint = Vector2.new(0.5, 0.5)
mainFrame.Visible = false
mainFrame.Parent = screenGui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 15)
corner.Parent = mainFrame

-- Ícone ⚡ arrastável
local icon = Instance.new("TextButton")
icon.Name = "BoostIcon"
icon.Size = UDim2.new(0, 50, 0, 50)
icon.Position = UDim2.new(0, 100, 0, 100)
icon.BackgroundColor3 = Color3.fromRGB(0,0,0)
icon.BorderSizePixel = 2
icon.BorderColor3 = Color3.fromRGB(255, 255, 255)
icon.Text = "⚡"
icon.TextColor3 = Color3.fromRGB(255, 255, 255)
icon.TextScaled = true
icon.Font = Enum.Font.GothamBold
icon.Parent = screenGui

local iconCorner = Instance.new("UICorner")
iconCorner.CornerRadius = UDim.new(1,0)
iconCorner.Parent = icon

-- Abrir / Fechar GUI
icon.MouseButton1Click:Connect(function()
    mainFrame.Visible = not mainFrame.Visible
end)

-- Função criar botões
local function createButton(name, pos, parent)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, 200, 0, 40)
    btn.Position = pos
    btn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    btn.BorderColor3 = Color3.fromRGB(0, 0, 0)
    btn.BorderSizePixel = 2
    btn.Text = name
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.Font = Enum.Font.GothamBold
    btn.TextScaled = true
    btn.Parent = parent

    local btnCorner = Instance.new("UICorner")
    btnCorner.CornerRadius = UDim.new(0, 10)
    btnCorner.Parent = btn

    return btn
end

-- Botões
local btn1 = createButton("Diminuir Texturas", UDim2.new(0, 10, 0, 60), mainFrame)
local btn2 = createButton("FPS Boost", UDim2.new(0, 10, 0, 110), mainFrame)
local btn3 = createButton("Tela Esticada", UDim2.new(0, 10, 0, 160), mainFrame)
local btn4 = createButton("FPS", UDim2.new(0, 10, 0, 210), mainFrame)

-- Funções dos botões
btn1.MouseButton1Click:Connect(function()
    for _, v in pairs(Workspace:GetDescendants()) do
        if v:IsA("Texture") or v:IsA("Decal") then
            v.Transparency = 1
        elseif v:IsA("Part") then
            v.Material = Enum.Material.Plastic
            v.Reflectance = 0
        elseif v:IsA("MeshPart") then
            v.Material = Enum.Material.Plastic
            v.Reflectance = 0
        end
    end
end)

-- Função FPS Boost: remove skins e melhora FPS
btn2.MouseButton1Click:Connect(function()
    settings().Rendering.QualityLevel = Enum.QualityLevel.Level01
    for _, v in pairs(Workspace:GetDescendants()) do
        if v:IsA("ParticleEmitter") or v:IsA("Trail") or v:IsA("Beam") then
            v.Enabled = false
        end
    end
    -- Remover skins dos jogadores (cores simples)
    for _, p in pairs(Players:GetPlayers()) do
        if p.Character then
            for _, part in pairs(p.Character:GetDescendants()) do
                if part:IsA("MeshPart") or part:IsA("Part") then
                    part.Material = Enum.Material.Plastic
                    part.Color = Color3.fromRGB(255,255,255)
                    part.Reflectance = 0
                    part.Transparency = 0
                end
            end
        end
    end
end)

btn3.MouseButton1Click:Connect(function()
    Workspace.CurrentCamera.FieldOfView = 120
end)

-- Função FPS (mostra FPS em tela)
local fpsFrame
local fpsLabel
local fpsEnabled = false

btn4.MouseButton1Click:Connect(function()
    fpsEnabled = not fpsEnabled

    if fpsEnabled and not fpsFrame then
        fpsFrame = Instance.new("Frame")
        fpsFrame.Size = UDim2.new(0,100,0,40)
        fpsFrame.Position = UDim2.new(0, 10, 0, 10)
        fpsFrame.BackgroundColor3 = Color3.fromRGB(0,0,0)
        fpsFrame.BorderSizePixel = 1
        fpsFrame.BorderColor3 = Color3.fromRGB(255,255,255)
        fpsFrame.Parent = screenGui

        local corner = Instance.new("UICorner")
        corner.CornerRadius = UDim.new(0,10)
        corner.Parent = fpsFrame

        fpsLabel = Instance.new("TextLabel")
        fpsLabel.Size = UDim2.new(1,0,1,0)
        fpsLabel.BackgroundTransparency = 1
        fpsLabel.TextColor3 = Color3.fromRGB(0,255,0)
        fpsLabel.Font = Enum.Font.GothamBold
        fpsLabel.TextScaled = true
        fpsLabel.Text = "FPS: 0"
        fpsLabel.Parent = fpsFrame
    elseif not fpsEnabled and fpsFrame then
        fpsFrame:Destroy()
        fpsFrame = nil
        fpsLabel = nil
    end
end)

-- Atualizar FPS
local lastTime = tick()
local frameCount = 0
RunService.RenderStepped:Connect(function()
    frameCount = frameCount + 1
    local now = tick()
    if now - lastTime >= 1 then
        if fpsLabel then
            fpsLabel.Text = "FPS: "..frameCount
        end
        frameCount = 0
        lastTime = now
    end
end)

-- Arrastar ícone
local dragging
local dragInput
local dragStart
local startPos

local function update(input)
    local delta = input.Position - dragStart
    icon.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X,
                               startPos.Y.Scale, startPos.Y.Offset + delta.Y)
end

icon.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = icon.Position

        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

icon.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement then
        dragInput = input
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        update(input)
    end
end)
