--// 7HUB | UNIVERSAL 
--// Desenvolvido por: 7deus

local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "7hub | Universal",
   LoadingTitle = "Iniciando 7hub...",
   LoadingSubtitle = "by 7deus",
   ConfigurationSaving = { Enabled = true, FolderName = "7hub_Config" }
})

--// VARIÁVEIS DE CONTROLE
local Aimbot_Enabled = false
local FOVSize = 150
local AimPart = "Head"
local Smoothness = 0.15

local ESP_Enabled = false
local ESP_Box = false
local ESP_Tracer = false
local ESP_HealthBar = false

local ESP_CACHE = {}

--// REFERÊNCIAS
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera
local RunService = game:GetService("RunService")

--// DESENHO DO FOV
local FOVCircle = Drawing.new("Circle")
FOVCircle.Thickness = 1.5
FOVCircle.Color = Color3.fromRGB(255, 255, 255)
FOVCircle.Transparency = 0.8
FOVCircle.Filled = false
FOVCircle.Visible = false

--// ABA COMBAT
local CombatTab = Window:CreateTab("Combat") 

CombatTab:CreateToggle({
   Name = "Ativar Aimbot",
   CurrentValue = false,
   Callback = function(Value) 
      Aimbot_Enabled = Value 
      FOVCircle.Visible = Value
   end,
})

CombatTab:CreateSlider({
   Name = "Ajuste de FOV",
   Range = {30, 600},
   Increment = 5,
   CurrentValue = 150,
   Callback = function(Value) 
      FOVSize = Value 
      FOVCircle.Radius = Value
   end,
})

CombatTab:CreateSlider({
   Name = "Suavidade (Smoothness)",
   Range = {0.05, 1},
   Increment = 0.05,
   CurrentValue = 0.15,
   Callback = function(Value) 
      Smoothness = Value 
   end,
})

--// ABA VISUAL
local VisualTab = Window:CreateTab("Visual")

VisualTab:CreateToggle({Name = "Ativar Master ESP", CurrentValue = false, Callback = function(Value) ESP_Enabled = Value end})
VisualTab:CreateToggle({Name = "ESP Box (HP Apenas)", CurrentValue = false, Callback = function(Value) ESP_Box = Value end})
VisualTab:CreateToggle({Name = "ESP Linhas", CurrentValue = false, Callback = function(Value) ESP_Tracer = Value end})
VisualTab:CreateToggle({Name = "ESP Health (Barra Lateral)", CurrentValue = false, Callback = function(Value) ESP_HealthBar = Value end})

--// ABA CRÉDITOS
local CreditTab = Window:CreateTab("Créditos")
CreditTab:CreateSection("Desenvolvimento")
CreditTab:CreateLabel("Script criado por: 7deus")

--// FUNÇÃO WALL CHECK
local function IsVisible(Target)
    local Char = LocalPlayer.Character
    local TChar = Target.Character
    if not Char or not TChar or not TChar:FindFirstChild(AimPart) then return false end
    
    local Origin = Camera.CFrame.Position
    local TargetPos = TChar[AimPart].Position
    local Direction = TargetPos - Origin
    
    local RayParams = RaycastParams.new()
    RayParams.FilterDescendantsInstances = {Char}
    RayParams.FilterType = Enum.RaycastFilterType.Exclude
    
    local Result = workspace:Raycast(Origin, Direction, RayParams)
    
    if Result then
        return Result.Instance:IsDescendantOf(TChar)
    end
    return true
end

--// LÓGICA DO AIMBOT
local function GetClosestPlayer()
    local MaximumDistance = FOVSize
    local Target = nil
    local ScreenCenter = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)

    for _, v in pairs(Players:GetPlayers()) do
        if v ~= LocalPlayer and v.Character and v.Character:FindFirstChild(AimPart) and v.Character:FindFirstChild("Humanoid") and v.Character.Humanoid.Health > 0 then
            local ScreenPoint, OnScreen = Camera:WorldToScreenPoint(v.Character[AimPart].Position)
            local Distance = (Vector2.new(ScreenPoint.X, ScreenPoint.Y) - ScreenCenter).Magnitude
            
            if OnScreen and Distance < MaximumDistance then
                if IsVisible(v) then
                    Target = v
                    MaximumDistance = Distance
                end
            end
        end
    end
    return Target
end

--// SISTEMA DE ESP (CACHE)
local function CreateESP(plr)
    if plr == LocalPlayer then return end
    local box = Drawing.new("Square"); box.Color = Color3.fromRGB(255, 0, 0); box.Thickness = 1.5; box.Filled = false; box.Visible = false
    local name = Drawing.new("Text"); name.Color = Color3.fromRGB(255, 255, 255); name.Size = 16; name.Center = true; name.Outline = true; name.Visible = false
    local hpText = Drawing.new("Text"); hpText.Color = Color3.fromRGB(0, 255, 0); hpText.Size = 14; hpText.Center = true; hpText.Outline = true; hpText.Visible = false
    local tracer = Drawing.new("Line"); tracer.Color = Color3.fromRGB(255, 255, 255); tracer.Visible = false
    local hBarBack = Drawing.new("Square"); hBarBack.Color = Color3.fromRGB(0, 0, 0); hBarBack.Filled = true; hBarBack.Visible = false
    local hBar = Drawing.new("Square"); hBar.Color = Color3.fromRGB(0, 255, 0); hBar.Filled = true; hBar.Visible = false
    ESP_CACHE[plr] = {box, name, hpText, tracer, hBar, hBarBack}
end

--// LOOP PRINCIPAL
RunService.RenderStepped:Connect(function()
    local ScreenCenter = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    FOVCircle.Position = ScreenCenter
    
    if Aimbot_Enabled then
        local Target = GetClosestPlayer()
        if Target and Target.Character and Target.Character:FindFirstChild(AimPart) then
            Camera.CFrame = Camera.CFrame:Lerp(CFrame.new(Camera.CFrame.Position, Target.Character[AimPart].Position), Smoothness)
        end
    end

    for plr, drawings in pairs(ESP_CACHE) do
        local box, name, hpText, tracer, hBar, hBarBack = unpack(drawings)
        local char = plr.Character
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        local hum = char and char:FindFirstChild("Humanoid")

        if hrp and hum and hum.Health > 0 and ESP_Enabled then
            local pos, onScreen = Camera:WorldToViewportPoint(hrp.Position)
            if onScreen then
                -- DIMENSÕES AJUSTADAS PARA CORPO R15/R6
                local height = math.clamp(2350 / pos.Z, 10, 280) 
                local width = height / 1.8
                local bPos = Vector2.new(pos.X - width/2, pos.Y - height/2)

                box.Visible = ESP_Box; box.Size = Vector2.new(width, height); box.Position = bPos
                
                -- NOME OCULTO CONFORME SOLICITADO
                name.Visible = false 
                
                hpText.Visible = ESP_Box; hpText.Text = "HP: " .. math.floor(hum.Health); hpText.Position = Vector2.new(pos.X, bPos.Y + height + 2)
                tracer.Visible = ESP_Tracer; tracer.From = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y); tracer.To = Vector2.new(pos.X, pos.Y)
                hBarBack.Visible = ESP_HealthBar; hBarBack.Size = Vector2.new(3, height); hBarBack.Position = Vector2.new(bPos.X - 6, bPos.Y)
                hBar.Visible = ESP_HealthBar; hBar.Size = Vector2.new(3, (hum.Health / hum.MaxHealth) * height); hBar.Position = Vector2.new(bPos.X - 6, bPos.Y + (height - hBar.Size.Y))
            else
                box.Visible = false; name.Visible = false; hpText.Visible = false; tracer.Visible = false; hBar.Visible = false; hBarBack.Visible = false
            end
        else
            box.Visible = false; name.Visible = false; hpText.Visible = false; tracer.Visible = false; hBar.Visible = false; hBarBack.Visible = false
        end
    end
end)

for _, p in ipairs(Players:GetPlayers()) do CreateESP(p) end
Players.PlayerAdded:Connect(CreateESP)
Players.PlayerRemoving:Connect(function(plr)
    if ESP_CACHE[plr] then
        for _, d in pairs(ESP_CACHE[plr]) do d:Remove() end
        ESP_CACHE[plr] = nil
    end
end)

Rayfield:Notify({
   Title = "7hub Atualizado!",
   Content = "ESP ajustado para R15/R6 e sem nomes.",
   Duration = 5,
})
