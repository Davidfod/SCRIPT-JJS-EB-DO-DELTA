--[[
    CYBERNODRY HUB - JJS EB DO DELTA (SPEED CONTROL)
    - Barra de Velocidade (Slider)
    - Texto JJS EB DO DELTA Infinito
    - Botões: Minimizar (_) e Fechar (X)
    - Frame Arrastável
    - By: CyberNoDry
]]

local Player = game:GetService("Players").LocalPlayer
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local CoreGui = game:GetService("CoreGui")
local UserInputService = game:GetService("UserInputService")

local IsBotRunning = false
local TextFixed = true 
local FarmSpeed = 0.1 -- Velocidade inicial (padrão)

-- Referências
local Remote = ReplicatedStorage:WaitForChild("Remotes"):WaitForChild("Polichinelos")
local JumpAnim = Player.PlayerScripts:WaitForChild("Animations"):WaitForChild("Polichinelos")

local function Create(cls, props)
    local inst = Instance.new(cls)
    for i, v in pairs(props) do inst[i] = v end
    return inst
end

-- Interface
local ScreenGui = Create("ScreenGui", { Name = "CyberDelta_Speed", Parent = CoreGui })
local Main = Create("Frame", {
    Parent = ScreenGui,
    BackgroundColor3 = Color3.fromRGB(15, 15, 15),
    Position = UDim2.new(0.5, -100, 0.4, 0),
    Size = UDim2.new(0, 200, 0, 190), -- Aumentado para caber o slider
    Active = true,
    Draggable = true 
})
Create("UICorner", { Parent = Main })
Create("UIStroke", { Parent = Main, Thickness = 2, Color = Color3.fromRGB(255, 215, 0) })

-- Título e Botões de Controle (X / _)
local Title = Create("TextLabel", { Parent = Main, Text = "JJS EB DO DELTA", Size = UDim2.new(1, -60, 0, 30), Position = UDim2.new(0, 8, 0, 0), BackgroundTransparency = 1, TextColor3 = Color3.fromRGB(255, 215, 0), Font = Enum.Font.GothamBold, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Left })
local CloseBtn = Create("TextButton", { Parent = Main, Text = "X", Size = UDim2.new(0, 25, 0, 25), Position = UDim2.new(1, -28, 0, 2), BackgroundTransparency = 1, TextColor3 = Color3.fromRGB(255, 50, 50), Font = Enum.Font.GothamBold, TextSize = 16 })
local MinBtn = Create("TextButton", { Parent = Main, Text = "_", Size = UDim2.new(0, 25, 0, 25), Position = UDim2.new(1, -55, 0, 0), BackgroundTransparency = 1, TextColor3 = Color3.new(1, 1, 1), Font = Enum.Font.GothamBold, TextSize = 18 })

-- Botão de Farm
local Btn = Create("TextButton", {
    Parent = Main,
    Text = "LIGAR FARM",
    Position = UDim2.new(0.1, 0, 0.25, 0),
    Size = UDim2.new(0.8, 0, 0, 40),
    BackgroundColor3 = Color3.fromRGB(30, 30, 30),
    TextColor3 = Color3.new(1, 1, 1),
    Font = Enum.Font.GothamBold
})
Create("UICorner", { Parent = Btn })

-- ESTRUTURA DO SLIDER (BARRA DE VELOCIDADE)
local SliderLabel = Create("TextLabel", { Parent = Main, Text = "VELOCIDADE: 0.1s", Position = UDim2.new(0.1, 0, 0.55, 0), Size = UDim2.new(0.8, 0, 0, 20), BackgroundTransparency = 1, TextColor3 = Color3.new(1, 1, 1), Font = Enum.Font.Gotham, TextSize = 11 })
local SliderBack = Create("Frame", { Parent = Main, Name = "SliderBack", BackgroundColor3 = Color3.fromRGB(40, 40, 40), Position = UDim2.new(0.1, 0, 0.7, 0), Size = UDim2.new(0.8, 0, 0, 6) })
local SliderFill = Create("Frame", { Parent = SliderBack, Name = "SliderFill", BackgroundColor3 = Color3.fromRGB(255, 215, 0), Size = UDim2.new(0.5, 0, 1, 0), BorderSizePixel = 0 })
local SliderBtn = Create("TextButton", { Parent = SliderFill, Name = "SliderBtn", Text = "", BackgroundColor3 = Color3.fromRGB(255, 255, 255), Position = UDim2.new(1, -5, 0.5, -5), Size = UDim2.new(0, 10, 0, 10) })
Create("UICorner", { Parent = SliderBtn, CornerRadius = UDim.new(1, 0) })

-- Lógica do Slider
local dragging = false
SliderBtn.MouseButton1Down:Connect(function() dragging = true end)
UserInputService.InputEnded:Connect(function(input) if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local mousePos = UserInputService:GetMouseLocation().X
        local relativePos = mousePos - SliderBack.AbsolutePosition.X
        local percentage = math.clamp(relativePos / SliderBack.AbsoluteSize.X, 0, 1)
        
        SliderFill.Size = UDim2.new(percentage, 0, 1, 0)
        -- Converte porcentagem em delay (0.01s até 0.5s)
        -- Quanto mais para a direita (perto de 1), menor o delay (mais rápido)
        FarmSpeed = math.max(0.01, 0.5 - (percentage * 0.49))
        SliderLabel.Text = string.format("VELOCIDADE: %.2fs", FarmSpeed)
    end
end)

local ByLabel = Create("TextLabel", { Parent = Main, Text = "By: CyberNoDry", Size = UDim2.new(0, 80, 0, 20), Position = UDim2.new(1, -85, 1, -20), BackgroundTransparency = 1, TextColor3 = Color3.fromRGB(150, 150, 150), Font = Enum.Font.Code, TextSize = 10 })

-- [FIX] LOOP DE PERSISTÊNCIA VISUAL
task.spawn(function()
    while true do
        if TextFixed then
            Player:SetAttribute("Polichinelos", true)
            local G = Player.PlayerGui:FindFirstChild("Polichinelos")
            if G and G:FindFirstChild("Screen") then
                G.Enabled, G.Screen.Visible, G.Screen.GroupTransparency = true, true, 0
            end
        end
        task.wait(0.1)
    end
end)

-- Lógica de Farm com Velocidade Dinâmica
Btn.MouseButton1Click:Connect(function()
    IsBotRunning = not IsBotRunning
    Btn.Text = IsBotRunning and "JJS ATIVADO... ⚡" or "JJS DESATIVADO"
    Btn.BackgroundColor3 = IsBotRunning and Color3.fromRGB(0, 120, 0) or Color3.fromRGB(30, 30, 30)
    
    if IsBotRunning then
        task.spawn(function()
            local Ch = Player.Character or Player.CharacterAdded:Wait()
            local Tr = Ch:WaitForChild("Humanoid"):WaitForChild("Animator"):LoadAnimation(JumpAnim)
            Remote:FireServer("Prepare")
            Remote:FireServer("Start")
            while IsBotRunning do
                Tr:Play()
                task.wait(FarmSpeed / 2) -- Divide o tempo para a animação acompanhar
                Remote:FireServer("Add", 1)
                task.wait(FarmSpeed / 2)
            end
            Tr:Stop()
        end)
    end
end)

-- Fechar e Minimizar
CloseBtn.MouseButton1Click:Connect(function() IsBotRunning, TextFixed = false, false ScreenGui:Destroy() end)
local isMin = false
MinBtn.MouseButton1Click:Connect(function()
    isMin = not isMin
    Main:TweenSize(isMin and UDim2.new(0, 200, 0, 32) or UDim2.new(0, 200, 0, 190), "Out", "Quad", 0.3, true)
    Btn.Visible, SliderLabel.Visible, SliderBack.Visible, ByLabel.Visible = not isMin, not isMin, not isMin, not isMin
    MinBtn.Text = isMin and "+" or "_"
end)
