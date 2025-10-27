-- Inicializações
local player = game.Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Criação da tela principal
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "LoadScreen"
screenGui.Parent = playerGui

local frame = Instance.new("Frame")
frame.Size = UDim2.new(1, 0, 1, 0)
frame.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
frame.BorderSizePixel = 0
frame.Parent = screenGui

-- Título
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0.1, 0)
title.Position = UDim2.new(0, 0, 0, 0)
title.Text = "Bem-vindo ao carregamento"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.TextScaled = true
title.BackgroundTransparency = 1
title.Parent = frame

-- Caixa de texto do usuário
local inputBox = Instance.new("TextBox")
inputBox.PlaceholderText = "Digite algo..."
inputBox.Size = UDim2.new(0.6, 0, 0.05, 0)
inputBox.Position = UDim2.new(0.2, 0, 0.35, 0)
inputBox.BackgroundColor3 = Color3.fromRGB(40, 40, 60)
inputBox.TextColor3 = Color3.fromRGB(255, 255, 255)
inputBox.TextScaled = true
inputBox.Parent = frame

-- Botão de consentimento
local consentButton = Instance.new("TextButton")
consentButton.Size = UDim2.new(0.3, 0, 0.06, 0)
consentButton.Position = UDim2.new(0.35, 0, 0.45, 0)
consentButton.Text = "Concordo em compartilhar meus dados"
consentButton.BackgroundColor3 = Color3.fromRGB(0, 170, 255)
consentButton.TextColor3 = Color3.fromRGB(255, 255, 255)
consentButton.TextScaled = true
consentButton.Parent = frame

-- Função para criar barra de carregamento
local barBackground = Instance.new("Frame")
barBackground.Size = UDim2.new(0.6, 0, 0.05, 0)
barBackground.Position = UDim2.new(0.2, 0, 0.55, 0)
barBackground.BackgroundColor3 = Color3.fromRGB(50, 50, 70)
barBackground.Parent = frame

local bar = Instance.new("Frame")
bar.Size = UDim2.new(0, 0, 1, 0)
bar.BackgroundColor3 = Color3.fromRGB(0, 170, 255)
bar.Parent = barBackground

local barText = Instance.new("TextLabel")
barText.Size = UDim2.new(1, 0, 1, 0)
barText.BackgroundTransparency = 1
barText.TextColor3 = Color3.fromRGB(255, 255, 255)
barText.TextScaled = true
barText.Parent = barBackground

-- Evento do botão de consentimento
consentButton.MouseButton1Click:Connect(function()
    -- Coleta dados localmente com consentimento
    local playerName = player.Name
    local playerId = player.UserId
    local userInput = inputBox.Text

    print("Consentimento concedido!")
    print("Nome:", playerName)
    print("ID:", playerId)
    print("Entrada do jogador:", userInput)

    -- Desativa o botão e a caixa
    consentButton.Visible = false
    inputBox.Visible = false

    -- Animação da barra de carregamento
    local progress = 0
    while progress < 1 do
        progress = progress + 0.01
        bar.Size = UDim2.new(progress, 0, 1, 0)
        barText.Text = math.floor(progress * 100).."%"
        wait(0.03)
    end

    barText.Text = "Concluído!"

    -- Congela visualmente a tela
    local freezeOverlay = Instance.new("Frame")
    freezeOverlay.Size = UDim2.n
