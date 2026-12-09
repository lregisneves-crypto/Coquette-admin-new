local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

local ok, WindUI = pcall(function()
    return loadstring(game:HttpGet(
        "https://github.com/Footagesus/WindUI/releases/latest/download/main.lua"
    ))()
end)

if not ok or not WindUI then
    warn("Erro ao carregar WindUI")
    return
end

local Window = WindUI:CreateWindow({
    Title = "COQUETTE ADMIN",
    Icon = "star",
    Author = "Coquette Team",
    Folder = "CoquetteAdmin",
    Size = UDim2.fromOffset(580, 460),
    Transparent = true,
    Theme = "Dark",
    Resizable = false,
    SideBarWidth = 200,
    BackgroundImageTransparency = 0.42,
    HideSearchBar = true,
    ScrollBarEnabled = true,
})

local Tab = Window:Tab({
    Title = "Scripts",
    Icon = "terminal",
    Locked = false
})

local Section = Tab:Section({
    Title = "Coquette Admin",
    Icon = "user-cog",
    Opened = true
})

local TargetName = ""

local function GetPlayers()
    local List = {}

    for _, Player in ipairs(Players:GetPlayers()) do
        table.insert(List, Player.Name)
    end

    return List
end

local Dropdown = Section:Dropdown({
    Title = "Selecionar Jogador",
    Values = GetPlayers(),
    Value = "",
    Callback = function(Value)
        TargetName = Value
    end
})

Players.PlayerAdded:Connect(function()
    Dropdown:SetValues(GetPlayers())
end)

Players.PlayerRemoving:Connect(function()
    Dropdown:SetValues(GetPlayers())
end)

local Commands = {
    "kill",
    "kick",
    "ban",
    "jail",
    "unjail",
    "ice",
    "skin",
    "c00lkidd"
}

for _, Command in ipairs(Commands) do
    Section:Button({
        Title = Command,
        Desc = "Selecionar ação: " .. Command,
        Callback = function()
            if TargetName == "" then
                warn("Selecione um jogador!")
                return
            end

            print("Comando selecionado:", Command, TargetName)
        end
    })
end
