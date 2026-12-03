-- ============================================================================
-- ⚡ ZAYVENN PRO EDIT V1 — BUILD 4 ⚡
-- +20 functions: visual suite (sky/fog/bloom/cc) + keybinds + panic + defense
-- ============================================================================

if not game:IsLoaded() then game.Loaded:Wait() end
if getgenv and getgenv().ZayvennProUnload then pcall(getgenv().ZayvennProUnload) end

local Players         = game:GetService("Players")
local RunService      = game:GetService("RunService")
local UIS             = game:GetService("UserInputService")
local TS              = game:GetService("TweenService")
local WS              = game:GetService("Workspace")
local Lighting        = game:GetService("Lighting")
local HttpService     = game:GetService("HttpService")
local TeleportService = game:GetService("TeleportService")
local VirtualUser     = game:GetService("VirtualUser")
local Stats           = game:GetService("Stats")
local VIM             = game:GetService("VirtualInputManager")

local LP        = Players.LocalPlayer or Players.PlayerAdded:Wait()
local PlayerGui = LP:WaitForChild("PlayerGui")

local genv     = (getgenv and getgenv()) or _G
local writef   = writefile
local readf    = readfile
local isf      = isfile
local qot      = queue_on_teleport or (syn and syn.queue_on_teleport) or (fluxus and fluxus.queue_on_teleport)
local GuiParent = (gethui and gethui()) or PlayerGui
local isMobile  = UIS.TouchEnabled and not UIS.KeyboardEnabled

for _, parent in ipairs({GuiParent, PlayerGui}) do
    for _, n in ipairs({"ZayvennProV1"}) do
        local old = parent:FindFirstChild(n)
        if old then pcall(function() old:Destroy() end) end
    end
end

-- ============================================================================
-- CONFIG
-- ============================================================================
local CFG_FILE = "ZayvennProV1.json"
local Config = {
    -- AIM
    silentMagnet = true, silentFlick = false, aimbot = false,
    prediction = true, predVal = 0.135, fov = 140, smooth = 0.45,
    part = "Head", wallCheck = false, teamCheck = false,
    showFov = true, showTarget = false, showLockLine = true,
    targetPriority = "Crosshair",            -- Crosshair / Closest / LowHP / Threat
    fovColorR = 255, fovColorG = 45, fovColorB = 115,
    -- HITBOX
    hitbox = false, hitboxMode = "Both", hitboxSize = 15,
    -- ESP
    espBox = false, espName = true, espDist = true, espHealth = false,
    espTracer = false, espSkeleton = false, espChams = false,
    espMaxDist = 2000, espTeamCheck = false, offScreenInd = false,
    espColorR = 255, espColorG = 45, espColorB = 105,
    -- MOVE
    speed = false, speedVal = 30, speedMode = 1,
    jump = false, jumpVal = 90,
    fly = false, flySpeed = 45, flySmooth = true,
    noclip = false, infJump = false, antiVoid = false,
    antiFling = false, autoRespawn = false, antiAFK = true,
    godMode = false, invisible = false, zeroG = false,
    -- FOLLOW / TP
    following = false, tpDefense = true,
    -- VISUAL
    skyPreset = "Off",
    rainbowSky = false,
    fogDensity = 0,
    fogDist = 5000,
    brightness = 2,
    ambientR = 140, ambientG = 140, ambientB = 140,
    bloomIntensity = 1, bloomSize = 24,
    ccSat = 0, ccContrast = 0,
    shadows = true,
    -- FPS BOOST
    fpsBoost = false,
    fpsShadows = true,
    fpsMaterials = true,
    fpsParticles = true,
    fpsLighting = true,
    fpsQuality = true,
    -- SYSTEM
    showFps = true, showPing = true, autoSave = true,
    uiScale = isMobile and 0.72 or 1,
    ballX = 0.94, ballY = 0.42, menuOpen = true,
    autoRejoin = false,
}

local function save()
    if not Config.autoSave or not writef then return end
    local c = {}
    for k, v in pairs(Config) do
        if type(v) ~= "userdata" then c[k] = v end
    end
    pcall(function() writef(CFG_FILE, HttpService:JSONEncode(c)) end)
end
local function load()
    pcall(function()
        if isf and readf and isf(CFG_FILE) then
            local d = HttpService:JSONDecode(readf(CFG_FILE))
            if type(d) == "table" then
                for k, v in pairs(d) do
                    if Config[k] ~= nil and type(Config[k]) == type(v) then Config[k] = v end
                end
            end
        end
    end)
end
load()

-- ============================================================================
-- THEME
-- ============================================================================
local THEME = {
    bg       = Color3.fromRGB(6, 6, 12),
    panel    = Color3.fromRGB(13, 13, 22),
    panelHi  = Color3.fromRGB(22, 22, 36),
    card     = Color3.fromRGB(20, 20, 34),
    cardHi   = Color3.fromRGB(28, 28, 46),
    accent   = Color3.fromRGB(255, 45, 115),
    accent2  = Color3.fromRGB(160, 60, 255),
    cyan     = Color3.fromRGB(0, 220, 255),
    text     = Color3.fromRGB(250, 250, 255),
    sub      = Color3.fromRGB(150, 150, 180),
    dim      = Color3.fromRGB(90, 90, 110),
    outline  = Color3.fromRGB(45, 45, 65),
    ok       = Color3.fromRGB(45, 235, 125),
    warn     = Color3.fromRGB(255, 165, 45),
    danger   = Color3.fromRGB(255, 70, 95),
}

local function fovColor() return Color3.fromRGB(Config.fovColorR, Config.fovColorG, Config.fovColorB) end
local function espColor() return Color3.fromRGB(Config.espColorR, Config.espColorG, Config.espColorB) end
local function ambColor() return Color3.fromRGB(Config.ambientR, Config.ambientG, Config.ambientB) end

-- ============================================================================
-- SAVE ORIGINAL LIGHTING (para unload)
-- ============================================================================
local OrigLighting = {
    Brightness = Lighting.Brightness,
    ClockTime = Lighting.ClockTime,
    Ambient = Lighting.Ambient,
    OutdoorAmbient = Lighting.OutdoorAmbient,
    FogEnd = Lighting.FogEnd,
    FogStart = Lighting.FogStart,
    FogColor = Lighting.FogColor,
    GlobalShadows = Lighting.GlobalShadows,
    EnvironmentDiffuseScale = Lighting.EnvironmentDiffuseScale,
    EnvironmentSpecularScale = Lighting.EnvironmentSpecularScale,
    ExposureCompensation = Lighting.ExposureCompensation,
}
local OrigGravity = WS.Gravity
local OrigFallenHeight = WS.FallenPartsDestroyHeight

-- ============================================================================
-- FORWARD DECLARATIONS
-- ============================================================================
local Gui, scaleObj
local Main, Top, Side, Footer, Tabs, Pages
local FOVCircle, TargetBadge, LockLine, OffScreenArrow
local Watermark, wmTxt, Ball, NotifHolder
local ESPPool = {}
local HitboxOrig = {}
local flyBV, flyBG
local restoreHitboxes, stopFly, Unload, toggleMenu, notify
local playerListBox, followStatusLbl, refreshPlayerList
local getAtmo, getBloom, getCC
local applySky, applyFog, applyBrightness, applyFogDist, applyShadows
local doTPDefense, reapplyOnSpawn, panicShutdown
local magnetCooldown, firingNow = 0, false
local running = true
local conns = {}
local DefaultWalk, DefaultJump = 16, 50
local menuOpen = Config.menuOpen
local rainbowConn = nil

local function cam() return WS.CurrentCamera or WS:FindFirstChildOfClass("Camera") end

-- ============================================================================
-- UTILS
-- ============================================================================
local function conn(sig, fn)
    if not running then return nil end
    local c = sig:Connect(fn)
    table.insert(conns, c)
    return c
end
local function safe(fn, ...)
    local ok, err = pcall(fn, ...)
    if not ok then warn("[ZAYVENN] " .. tostring(err)) end
end
local function mk(cls, props)
    local o = Instance.new(cls)
    for k, v in pairs(props or {}) do pcall(function() o[k] = v end) end
    return o
end
local function corner(p, r)
    if not p then return end
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, r or 6)
    c.Parent = p
    return c
end
local function stroke(p, color, t)
    if not p then return end
    local s = Instance.new("UIStroke")
    s.Color = color or THEME.outline
    s.Thickness = t or 1
    s.Parent = p
    return s
end
local function gradStroke(parent, thickness)
    if not parent then return nil end
    local s = Instance.new("UIStroke")
    s.Thickness = thickness or 2
    s.Parent = parent
    local g = Instance.new("UIGradient")
    g.Rotation = 45
    g.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, THEME.accent),
        ColorSequenceKeypoint.new(0.5, THEME.accent2),
        ColorSequenceKeypoint.new(1, THEME.cyan),
    })
    g.Parent = s
    return s
end
local function gradFill(parent, rotation, c1, c2, c3)
    if not parent then return end
    local g = Instance.new("UIGradient")
    g.Rotation = rotation or 45
    g.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, c1 or THEME.accent),
        ColorSequenceKeypoint.new(0.5, c2 or THEME.accent2),
        ColorSequenceKeypoint.new(1, c3 or THEME.cyan),
    })
    g.Parent = parent
    return g
end
local function getHum(ch) return ch and ch:FindFirstChildOfClass("Humanoid") end
local function getRoot(ch)
    return ch and (ch:FindFirstChild("HumanoidRootPart") or ch.PrimaryPart or ch:FindFirstChildWhichIsA("BasePart"))
end
local function getAimPart(ch)
    if not ch then return nil end
    if Config.part == "Head" then return ch:FindFirstChild("Head") or getRoot(ch) end
    if Config.part == "Torso" then
        return ch:FindFirstChild("UpperTorso") or ch:FindFirstChild("Torso") or getRoot(ch)
    end
    return getRoot(ch)
end
local function hitboxPartsOf(ch)
    if not ch then return {} end
    local out = {}
    local function add(n)
        local p = ch:FindFirstChild(n)
        if p and p:IsA("BasePart") then table.insert(out, p) end
    end
    if Config.hitboxMode == "Head" or Config.hitboxMode == "Both" then add("Head") end
    if Config.hitboxMode == "Torso" or Config.hitboxMode == "Both" then
        add("UpperTorso"); add("Torso"); add("LowerTorso")
    end
    return out
end
local function isEnemy(plr)
    if plr == LP then return false end
    if Config.teamCheck and plr.Team and plr.Team == LP.Team then return false end
    return true
end
local function lookRayHit()
    local c = cam()
    if not c then return nil end
    local lpos = UIS:GetMouseLocation()
    local ray = c:ViewportPointToRay(lpos.X, lpos.Y)
    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = { LP.Character }
    local res = WS:Raycast(ray.Origin, ray.Direction * 2000, params)
    if res then return res.Position end
    return ray.Origin + ray.Direction * 100
end

-- ============================================================================
-- VISUAL SYSTEM — Atmosphere, Bloom, ColorCorrection
-- ============================================================================
getAtmo = function()
    local a = Lighting:FindFirstChild("ZayvennAtmo")
    if not a then
        a = Instance.new("Atmosphere", Lighting)
        a.Name = "ZayvennAtmo"
        a.Density = 0
        a.Offset = 0
        a.Haze = 0
        a.Glare = 0
        a.Color = Color3.fromRGB(199, 199, 199)
        a.Decay = Color3.fromRGB(106, 112, 125)
    end
    return a
end
getBloom = function()
    local b = Lighting:FindFirstChild("ZayvennBloom")
    if not b then
        b = Instance.new("BloomEffect", Lighting)
        b.Name = "ZayvennBloom"
        b.Enabled = false
        b.Intensity = 1
        b.Size = 24
        b.Threshold = 0.9
    end
    return b
end
getCC = function()
    local c = Lighting:FindFirstChild("ZayvennCC")
    if not c then
        c = Instance.new("ColorCorrectionEffect", Lighting)
        c.Name = "ZayvennCC"
        c.Enabled = false
        c.Saturation = 0
        c.Contrast = 0
        c.Brightness = 0
        c.TintColor = Color3.fromRGB(255, 255, 255)
    end
    return c
end

local SKY_PRESETS = {
    Day     = { clock = 14, bright = 3,    amb = Color3.fromRGB(140,140,140), outd = Color3.fromRGB(140,140,140), fog = Color3.fromRGB(192,192,192) },
    Night   = { clock = 0,  bright = 0.2,  amb = Color3.fromRGB(20,20,45),    outd = Color3.fromRGB(15,15,40),   fog = Color3.fromRGB(15,15,25)    },
    Sunset  = { clock = 18, bright = 2,    amb = Color3.fromRGB(255,180,130), outd = Color3.fromRGB(255,150,100),fog = Color3.fromRGB(255,165,120) },
    Galaxy  = { clock = 0,  bright = 0.6,  amb = Color3.fromRGB(120,80,200),  outd = Color3.fromRGB(80,50,160),  fog = Color3.fromRGB(40,20,80)    },
    Void    = { clock = 0,  bright = 0.1,  amb = Color3.fromRGB(0,0,0),       outd = Color3.fromRGB(0,0,0),      fog = Color3.fromRGB(0,0,0)       },
    Blood   = { clock = 2,  bright = 1,    amb = Color3.fromRGB(120,10,10),   outd = Color3.fromRGB(90,5,5),     fog = Color3.fromRGB(60,5,5)      },
    Ice     = { clock = 20, bright = 2,    amb = Color3.fromRGB(180,220,255), outd = Color3.fromRGB(150,200,255),fog = Color3.fromRGB(200,230,255) },
}

applySky = function(name)
    local p = SKY_PRESETS[name]
    if not p then return end
    pcall(function()
        Lighting.ClockTime = p.clock
        Lighting.Brightness = p.bright
        Lighting.Ambient = p.amb
        Lighting.OutdoorAmbient = p.outd
        Lighting.FogColor = p.fog
        Lighting.FogStart = 100
        Lighting.FogEnd = Config.fogDist
    end)
    Config.brightness = p.bright
    Config.ambientR = math.floor(p.amb.R * 255)
    Config.ambientG = math.floor(p.amb.G * 255)
    Config.ambientB = math.floor(p.amb.B * 255)
    save()
end

applyFog = function(density)
    local a = getAtmo()
    a.Density = density
    a.Haze = density
    a.Glare = density * 0.3
end

applyFogDist = function(dist)
    Lighting.FogEnd = dist
    Lighting.FogStart = math.max(100, dist * 0.05)
end

applyBrightness = function(v)
    Lighting.Brightness = v
    Lighting.EnvironmentDiffuseScale = v * 0.15
    Lighting.EnvironmentSpecularScale = v * 0.15
end

applyShadows = function(on)
    Lighting.GlobalShadows = on
    for _, obj in ipairs(WS:GetDescendants()) do
        if obj:IsA("BasePart") then obj.CastShadow = on end
    end
end

-- ============================================================================
-- GUI ROOT
-- ============================================================================
Gui = mk("ScreenGui", {
    Name = "ZayvennProV1", ResetOnSpawn = false, IgnoreGuiInset = true,
    DisplayOrder = 999, ZIndexBehavior = Enum.ZIndexBehavior.Sibling, Parent = GuiParent,
})
scaleObj = Instance.new("UIScale")
scaleObj.Scale = Config.uiScale
scaleObj.Parent = Gui

-- Notifications
NotifHolder = mk("Frame", {
    Size = UDim2.fromOffset(240, 300),
    Position = UDim2.new(1, -252, 0, 10),
    BackgroundTransparency = 1, Parent = Gui,
})
local NL = Instance.new("UIListLayout")
NL.Padding = UDim.new(0, 6)
NL.VerticalAlignment = Enum.VerticalAlignment.Top
NL.HorizontalAlignment = Enum.HorizontalAlignment.Right
NL.Parent = NotifHolder

notify = function(title, body, color)
    if not running or not Gui or not Gui.Parent then return end
    color = color or THEME.accent
    local card = mk("Frame", {
        Size = UDim2.fromOffset(0, 46),
        BackgroundColor3 = THEME.panelHi, BorderSizePixel = 0,
        ClipsDescendants = true, Parent = NotifHolder,
    })
    corner(card, 10)
    stroke(card, color, 1.2)
    local bar = mk("Frame", {
        Size = UDim2.fromOffset(3, 32), Position = UDim2.fromOffset(6, 7),
        BackgroundColor3 = color, BorderSizePixel = 0, Parent = card,
    })
    corner(bar, 2)
    mk("TextLabel", {
        Size = UDim2.new(1, -20, 0, 18), Position = UDim2.fromOffset(16, 4),
        BackgroundTransparency = 1, Text = title, TextColor3 = color,
        Font = Enum.Font.GothamBlack, TextSize = 10,
        TextXAlignment = Enum.TextXAlignment.Left, Parent = card,
    })
    mk("TextLabel", {
        Size = UDim2.new(1, -20, 0, 14), Position = UDim2.fromOffset(16, 22),
        BackgroundTransparency = 1, Text = body, TextColor3 = THEME.sub,
        Font = Enum.Font.Gotham, TextSize = 9,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextTruncate = Enum.TextTruncate.AtEnd, Parent = card,
    })
    TS:Create(card, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
        Size = UDim2.fromOffset(240, 46),
    }):Play()
    task.delay(2.6, function()
        if card and card.Parent then
            local t = TS:Create(card, TweenInfo.new(0.25), { Size = UDim2.fromOffset(0, 46) })
            t:Play()
            t.Completed:Wait()
            card:Destroy()
        end
    end)
end

-- ============================================================================
-- MAIN WINDOW (560×420)
-- ============================================================================
local W, H = 560, 420

Main = mk("Frame", {
    Name = "Main", Size = UDim2.fromOffset(W, H),
    Position = UDim2.new(0.5, -W/2, 0.5, -H/2),
    BackgroundColor3 = THEME.bg, BorderSizePixel = 0,
    ClipsDescendants = true, Active = true, Parent = Gui,
})
corner(Main, 16)
gradStroke(Main, 1.6)

local bgGrad = Instance.new("UIGradient")
bgGrad.Rotation = 135
bgGrad.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(14, 12, 22)),
    ColorSequenceKeypoint.new(0.5, Color3.fromRGB(8, 8, 14)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(12, 10, 18)),
})
bgGrad.Parent = Main

-- Topbar
Top = mk("Frame", {
    Size = UDim2.new(1, -12, 0, 44), Position = UDim2.fromOffset(6, 6),
    BackgroundColor3 = THEME.panel, BorderSizePixel = 0, Parent = Main,
})
corner(Top, 10)
stroke(Top, THEME.outline, 1)

local logoBox = mk("Frame", {
    Size = UDim2.fromOffset(34, 34), Position = UDim2.fromOffset(5, 5),
    BackgroundColor3 = THEME.accent, BorderSizePixel = 0, Parent = Top,
})
corner(logoBox, 10)
gradFill(logoBox)
mk("TextLabel", {
    Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1,
    Text = "⚡", TextColor3 = Color3.fromRGB(255, 255, 255),
    Font = Enum.Font.GothamBlack, TextSize = 18, Parent = logoBox,
})

mk("TextLabel", {
    Size = UDim2.fromOffset(260, 20), Position = UDim2.fromOffset(44, 3),
    BackgroundTransparency = 1, Text = "ZAYVENN PRO EDIT V1",
    TextColor3 = THEME.text, Font = Enum.Font.GothamBlack, TextSize = 14,
    TextXAlignment = Enum.TextXAlignment.Left, Parent = Top,
})
mk("TextLabel", {
    Size = UDim2.fromOffset(260, 14), Position = UDim2.fromOffset(44, 24),
    BackgroundTransparency = 1, Text = "BUILD 4 · VISUAL · KEYBINDS",
    TextColor3 = THEME.accent, Font = Enum.Font.GothamBold, TextSize = 8,
    TextXAlignment = Enum.TextXAlignment.Left, Parent = Top,
})

local fpsBadge = mk("TextLabel", {
    Size = UDim2.fromOffset(66, 26), Position = UDim2.new(1, -148, 0.5, -13),
    BackgroundColor3 = THEME.card, Text = "60 FPS",
    TextColor3 = THEME.ok, Font = Enum.Font.GothamBold, TextSize = 9,
    BorderSizePixel = 0, Parent = Top,
})
corner(fpsBadge, 6)
stroke(fpsBadge, Color3.fromRGB(50, 200, 120), 1)

local minBtn = mk("TextButton", {
    Size = UDim2.fromOffset(30, 26), Position = UDim2.new(1, -78, 0.5, -13),
    BackgroundColor3 = THEME.card, Text = "−", TextColor3 = THEME.warn,
    Font = Enum.Font.GothamBlack, TextSize = 15, BorderSizePixel = 0, Parent = Top,
})
corner(minBtn, 6)
local closeBtn = mk("TextButton", {
    Size = UDim2.fromOffset(30, 26), Position = UDim2.new(1, -44, 0.5, -13),
    BackgroundColor3 = THEME.card, Text = "✕", TextColor3 = THEME.danger,
    Font = Enum.Font.GothamBlack, TextSize = 13, BorderSizePixel = 0, Parent = Top,
})
corner(closeBtn, 6)

-- Sidebar
Side = mk("Frame", {
    Size = UDim2.new(0, 118, 1, -100), Position = UDim2.fromOffset(6, 56),
    BackgroundColor3 = THEME.panel, BorderSizePixel = 0, Parent = Main,
})
corner(Side, 10)
stroke(Side, THEME.outline, 1)
mk("UIListLayout", { Padding = UDim.new(0, 3), Parent = Side })
mk("UIPadding", { PaddingTop = UDim.new(0, 5), PaddingLeft = UDim.new(0, 4), PaddingRight = UDim.new(0, 4), Parent = Side })

-- Footer
Footer = mk("Frame", {
    Size = UDim2.new(1, -12, 0, 44), Position = UDim2.new(0, 6, 1, -50),
    BackgroundColor3 = THEME.panel, BorderSizePixel = 0, Parent = Main,
})
corner(Footer, 10)
stroke(Footer, THEME.accent, 1.2)

local avatarFrame = mk("Frame", {
    Size = UDim2.fromOffset(32, 32), Position = UDim2.fromOffset(6, 6),
    BackgroundColor3 = THEME.accent, Parent = Footer,
})
corner(avatarFrame, 8)
gradFill(avatarFrame)
mk("TextLabel", {
    Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1,
    Text = string.sub(LP.DisplayName or LP.Name, 1, 1):upper(),
    TextColor3 = Color3.fromRGB(255, 255, 255), Font = Enum.Font.GothamBlack,
    TextSize = 15, Parent = avatarFrame,
})
mk("TextLabel", {
    Size = UDim2.new(1, -56, 0, 16), Position = UDim2.fromOffset(44, 3),
    BackgroundTransparency = 1, Text = "👑 " .. (LP.DisplayName or LP.Name),
    TextColor3 = THEME.text, Font = Enum.Font.GothamBold, TextSize = 11,
    TextXAlignment = Enum.TextXAlignment.Left,
    TextTruncate = Enum.TextTruncate.AtEnd, Parent = Footer,
})
local timeLbl = mk("TextLabel", {
    Size = UDim2.new(1, -56, 0, 12), Position = UDim2.fromOffset(44, 22),
    BackgroundTransparency = 1, Text = "⏱ 00:00:00 · BUILD 4",
    TextColor3 = THEME.accent, Font = Enum.Font.Gotham, TextSize = 9,
    TextXAlignment = Enum.TextXAlignment.Left, Parent = Footer,
})

local t0 = tick()
task.spawn(function()
    while running and Gui and Gui.Parent do
        task.wait(1)
        local e = math.floor(tick() - t0)
        if timeLbl then
            timeLbl.Text = string.format("⏱ %02d:%02d:%02d · BUILD 4",
                e // 3600, (e % 3600) // 60, e % 60)
        end
    end
end)

-- ============================================================================
-- TABS — 7 abas com scroll
-- ============================================================================
Tabs, Pages = {}, {}

local function newTab(id, icon, label, order)
    local btn = mk("TextButton", {
        Size = UDim2.new(1, 0, 0, 38), BackgroundColor3 = THEME.card,
        Text = icon .. "   " .. label, TextColor3 = THEME.sub,
        Font = Enum.Font.GothamBold, TextSize = 10, BorderSizePixel = 0,
        LayoutOrder = order, Parent = Side,
    })
    corner(btn, 8)

    local page = mk("ScrollingFrame", {
        Name = "Page_" .. id,
        Size = UDim2.new(1, -140, 1, -100), Position = UDim2.fromOffset(132, 56),
        BackgroundColor3 = THEME.panel, BorderSizePixel = 0,
        ScrollBarThickness = 3, ScrollBarImageColor3 = THEME.accent,
        ScrollingDirection = Enum.ScrollingDirection.Y,
        ScrollingEnabled = true, ElasticBehavior = Enum.ElasticBehavior.WhenScrollable,
        CanvasSize = UDim2.new(0, 0, 0, 600),
        AutomaticCanvasSize = Enum.AutomaticSize.Y,
        Visible = false, Parent = Main,
    })
    corner(page, 10)
    stroke(page, THEME.outline, 1)
    local layout = mk("UIListLayout", { Padding = UDim.new(0, 5), Parent = page })
    mk("UIPadding", { PaddingAll = UDim.new(0, 6), Parent = page })
    mk("Frame", { Size = UDim2.new(1, 0, 0, 40), BackgroundTransparency = 1, LayoutOrder = 9999, Parent = page })

    local function recalc()
        page.CanvasSize = UDim2.new(0, 0, 0, math.max(layout.AbsoluteContentSize.Y + 40, 600))
    end
    conn(layout:GetPropertyChangedSignal("AbsoluteContentSize"), recalc)
    conn(page.DescendantAdded, function() task.defer(recalc) end)
    task.spawn(function() task.wait(0.1); recalc() end)

    Tabs[id] = btn
    Pages[id] = page

    conn(btn.MouseButton1Click, function()
        for k, b in pairs(Tabs) do
            b.BackgroundColor3 = THEME.card
            b.TextColor3 = THEME.sub
        end
        for k, p in pairs(Pages) do p.Visible = false end
        btn.BackgroundColor3 = THEME.accent
        btn.TextColor3 = Color3.fromRGB(255, 255, 255)
        page.Visible = true
        page.CanvasPosition = Vector2.new(0, 0)
    end)

    return page
end

local AIM  = newTab("aim",  "🎯", "Aim",    1)
local ESP  = newTab("esp",  "👁", "ESP",    2)
local HBX  = newTab("hbx",  "💀", "Hitbox", 3)
local PLAY = newTab("ply",  "👤", "Player", 4)
local VIS  = newTab("vis",  "🌌", "Visual", 5)
local TEL  = newTab("tel",  "🌀", "TP",     6)
local CFG  = newTab("cfg",  "⚙", "Config", 7)

-- ============================================================================
-- WIDGETS
-- ============================================================================
local function section(parent, text)
    local f = mk("Frame", { Size = UDim2.new(1, 0, 0, 26), BackgroundTransparency = 1, Parent = parent })
    local bar = mk("Frame", {
        Size = UDim2.fromOffset(4, 16), Position = UDim2.fromOffset(2, 5),
        BackgroundColor3 = THEME.accent, BorderSizePixel = 0, Parent = f,
    })
    corner(bar, 2)
    gradFill(bar)
    mk("TextLabel", {
        Size = UDim2.new(1, -16, 1, 0), Position = UDim2.fromOffset(14, 0),
        BackgroundTransparency = 1, Text = text, TextColor3 = THEME.text,
        Font = Enum.Font.GothamBlack, TextSize = 11,
        TextXAlignment = Enum.TextXAlignment.Left, Parent = f,
    })
    mk("Frame", {
        Size = UDim2.new(1, -16, 0, 1), Position = UDim2.new(0, 14, 1, -1),
        BackgroundColor3 = THEME.outline, BackgroundTransparency = 0.5,
        BorderSizePixel = 0, Parent = f,
    })
end

local function toggle(parent, label, default, cb)
    local row = mk("Frame", { Size = UDim2.new(1, 0, 0, 38), BackgroundColor3 = THEME.card, Parent = parent })
    corner(row, 10)
    mk("TextLabel", {
        Size = UDim2.new(1, -84, 1, 0), Position = UDim2.fromOffset(14, 0),
        BackgroundTransparency = 1, Text = label, TextColor3 = THEME.text,
        Font = Enum.Font.GothamBold, TextSize = 10,
        TextXAlignment = Enum.TextXAlignment.Left, Parent = row,
    })
    local track = mk("Frame", {
        Size = UDim2.fromOffset(46, 24), Position = UDim2.new(1, -56, 0.5, -12),
        BackgroundColor3 = default and THEME.accent or THEME.outline, Parent = row,
    })
    corner(track, 12)
    local glow = stroke(track, default and THEME.accent or THEME.outline, default and 1.5 or 1)
    if default then glow.Transparency = 0.4 end
    local knob = mk("Frame", {
        Size = UDim2.fromOffset(20, 20),
        Position = default and UDim2.new(1, -22, 0.5, -10) or UDim2.fromOffset(2, 2),
        BackgroundColor3 = Color3.fromRGB(255, 255, 255), Parent = track,
    })
    corner(knob, 10)
    local on = default
    local btn = mk("TextButton", { Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1, Text = "", Parent = row })
    conn(btn.MouseButton1Click, function()
        on = not on
        TS:Create(track, TweenInfo.new(0.15), { BackgroundColor3 = on and THEME.accent or THEME.outline }):Play()
        TS:Create(glow, TweenInfo.new(0.15), {
            Color = on and THEME.accent or THEME.outline,
            Transparency = on and 0.4 or 0,
        }):Play()
        TS:Create(knob, TweenInfo.new(0.25, Enum.EasingStyle.Back), {
            Position = on and UDim2.new(1, -22, 0.5, -10) or UDim2.fromOffset(2, 2),
        }):Play()
        save()
        if cb then safe(cb, on) end
    end)
end

local function slider(parent, label, min, max, default, cb)
    local row = mk("Frame", { Size = UDim2.new(1, 0, 0, 52), BackgroundColor3 = THEME.card, Parent = parent })
    corner(row, 10)
    mk("TextLabel", {
        Size = UDim2.new(1, -80, 0, 20), Position = UDim2.fromOffset(14, 3),
        BackgroundTransparency = 1, Text = label, TextColor3 = THEME.text,
        Font = Enum.Font.GothamBold, TextSize = 10,
        TextXAlignment = Enum.TextXAlignment.Left, Parent = row,
    })
    local valLbl = mk("TextLabel", {
        Size = UDim2.fromOffset(70, 20), Position = UDim2.new(1, -84, 0, 3),
        BackgroundTransparency = 1, Text = tostring(default), TextColor3 = THEME.accent,
        Font = Enum.Font.GothamBlack, TextSize = 10,
        TextXAlignment = Enum.TextXAlignment.Right, Parent = row,
    })
    local bar = mk("Frame", {
        Size = UDim2.new(1, -28, 0, 8), Position = UDim2.new(0, 14, 0, 32),
        BackgroundColor3 = THEME.outline, BorderSizePixel = 0, Parent = row,
    })
    corner(bar, 4)
    local fill = mk("Frame", {
        Size = UDim2.new(math.clamp((default - min) / (max - min), 0, 1), 0, 1, 0),
        BackgroundColor3 = THEME.accent, BorderSizePixel = 0, Parent = bar,
    })
    corner(fill, 4)
    gradFill(fill)
    local drag = false
    local function apply(pos)
        local rel = (pos.X - bar.AbsolutePosition.X) / bar.AbsoluteSize.X
        local v = min + math.clamp(rel, 0, 1) * (max - min)
        if max - min <= 5 then v = math.floor(v * 100 + 0.5) / 100
        else v = math.floor(v + 0.5) end
        fill.Size = UDim2.new(math.clamp((v - min) / (max - min), 0, 1), 0, 1, 0)
        valLbl.Text = tostring(v)
        save()
        if cb then safe(cb, v) end
    end
    local hit = mk("TextButton", {
        Size = UDim2.new(1, 0, 3, 0), Position = UDim2.new(0, 0, -1, 0),
        BackgroundTransparency = 1, Text = "", Parent = bar,
    })
    conn(hit.InputBegan, function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
            drag = true; apply(i.Position)
        end
    end)
    conn(UIS.InputChanged, function(i)
        if drag and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
            apply(i.Position)
        end
    end)
    conn(UIS.InputEnded, function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
            drag = false
        end
    end)
end

local function button(parent, label, color, cb)
    local b = mk("TextButton", {
        Size = UDim2.new(1, 0, 0, 38), BackgroundColor3 = color or THEME.card,
        Text = label, TextColor3 = THEME.text,
        Font = Enum.Font.GothamBold, TextSize = 10, BorderSizePixel = 0, Parent = parent,
    })
    corner(b, 10)
    stroke(b, THEME.accent, 1)
    conn(b.MouseButton1Click, function() if cb then safe(cb) end end)
end

local function cycle(parent, label, options, default, cb)
    local row = mk("Frame", { Size = UDim2.new(1, 0, 0, 38), BackgroundColor3 = THEME.card, Parent = parent })
    corner(row, 10)
    mk("TextLabel", {
        Size = UDim2.new(1, -140, 1, 0), Position = UDim2.fromOffset(14, 0),
        BackgroundTransparency = 1, Text = label, TextColor3 = THEME.text,
        Font = Enum.Font.GothamBold, TextSize = 10,
        TextXAlignment = Enum.TextXAlignment.Left, Parent = row,
    })
    local idx = 1
    for i, v in ipairs(options) do if v == default then idx = i; break end end
    local btn = mk("TextButton", {
        Size = UDim2.fromOffset(130, 26), Position = UDim2.new(1, -136, 0.5, -13),
        BackgroundColor3 = THEME.bg, Text = options[idx], TextColor3 = THEME.accent,
        Font = Enum.Font.GothamBlack, TextSize = 10, BorderSizePixel = 0, Parent = row,
    })
    corner(btn, 6)
    stroke(btn, THEME.accent, 1)
    conn(btn.MouseButton1Click, function()
        idx = idx % #options + 1
        btn.Text = options[idx]
        save()
        if cb then safe(cb, options[idx]) end
    end)
end

local function colorRow(parent, label, initialIdx, cb)
    local row = mk("Frame", { Size = UDim2.new(1, 0, 0, 62), BackgroundColor3 = THEME.card, Parent = parent })
    corner(row, 10)
    mk("TextLabel", {
        Size = UDim2.new(1, -14, 0, 20), Position = UDim2.fromOffset(14, 3),
        BackgroundTransparency = 1, Text = label, TextColor3 = THEME.text,
        Font = Enum.Font.GothamBold, TextSize = 10,
        TextXAlignment = Enum.TextXAlignment.Left, Parent = row,
    })
    local colors = {
        Color3.fromRGB(255, 45, 115), Color3.fromRGB(165, 55, 255),
        Color3.fromRGB(0, 225, 255), Color3.fromRGB(40, 240, 110),
        Color3.fromRGB(255, 215, 0), Color3.fromRGB(255, 255, 255),
    }
    local swatches = {}
    for i, c in ipairs(colors) do
        local d = mk("TextButton", {
            Size = UDim2.fromOffset(42, 26), Position = UDim2.fromOffset(14 + (i-1)*48, 28),
            BackgroundColor3 = c, Text = "", BorderSizePixel = 0, Parent = row,
        })
        corner(d, 7)
        swatches[i] = d
        if initialIdx and i == initialIdx then stroke(d, Color3.fromRGB(255,255,255), 2.2) end
        conn(d.MouseButton1Click, function()
            for _, s in pairs(swatches) do
                for _, child in ipairs(s:GetChildren()) do
                    if child:IsA("UIStroke") then child:Destroy() end
                end
            end
            stroke(d, Color3.fromRGB(255,255,255), 2.2)
            save()
            if cb then safe(cb, c, i) end
        end)
    end
end

-- ============================================================================
-- TAB AIM
-- ============================================================================
section(AIM, "🎯 SILENT AIM")
toggle(AIM, "Silent Magnet", Config.silentMagnet, function(v) Config.silentMagnet = v end)
toggle(AIM, "Camera Flick", Config.silentFlick, function(v) Config.silentFlick = v end)
toggle(AIM, "Aimbot contínuo", Config.aimbot, function(v) Config.aimbot = v end)
toggle(AIM, "Predição de movimento", Config.prediction, function(v) Config.prediction = v end)
slider(AIM, "Força da predição", 0.05, 0.35, Config.predVal, function(v) Config.predVal = v end)
cycle(AIM, "Prioridade de alvo", { "Crosshair", "Closest", "LowHP", "Threat" }, Config.targetPriority,
    function(v) Config.targetPriority = v end)

section(AIM, "⭕ FOV SYSTEM")
slider(AIM, "Tamanho do FOV (px)", 40, 500, Config.fov, function(v)
    Config.fov = v
    if FOVCircle then FOVCircle.Size = UDim2.fromOffset(v*2, v*2) end
end)
slider(AIM, "Smooth", 0.05, 1, Config.smooth, function(v) Config.smooth = v end)
cycle(AIM, "Parte da mira", { "Head", "Torso", "Root" },
    Config.part == "HumanoidRootPart" and "Root" or Config.part,
    function(v) Config.part = v == "Root" and "HumanoidRootPart" or v end)
toggle(AIM, "Mostrar FOV circle", Config.showFov, function(v)
    Config.showFov = v
    if FOVCircle then FOVCircle.Visible = v end
end)
toggle(AIM, "Mostrar alvo marcado", Config.showTarget, function(v)
    Config.showTarget = v
    if TargetBadge then TargetBadge.Visible = v end
end)
toggle(AIM, "Linha de lock", Config.showLockLine, function(v)
    Config.showLockLine = v
    if LockLine and not v then LockLine.Visible = false end
end)
colorRow(AIM, "Cor do FOV + lock", 1, function(c)
    Config.fovColorR = math.floor(c.R * 255)
    Config.fovColorG = math.floor(c.G * 255)
    Config.fovColorB = math.floor(c.B * 255)
    if FOVCircle then
        for _, ch in ipairs(FOVCircle:GetChildren()) do
            if ch:IsA("UIStroke") then ch.Color = fovColor() end
        end
    end
end)

section(AIM, "🎯 FILTROS")
toggle(AIM, "Wall Check", Config.wallCheck, function(v) Config.wallCheck = v end)
toggle(AIM, "Team Check", Config.teamCheck, function(v)
    Config.teamCheck = v
    if restoreHitboxes then restoreHitboxes() end
end)

-- ============================================================================
-- TAB ESP
-- ============================================================================
section(ESP, "👁 VISÃO")
toggle(ESP, "ESP Box 2D", Config.espBox, function(v) Config.espBox = v end)
toggle(ESP, "Nome", Config.espName, function(v) Config.espName = v end)
toggle(ESP, "Distância", Config.espDist, function(v) Config.espDist = v end)
toggle(ESP, "Health", Config.espHealth, function(v) Config.espHealth = v end)
toggle(ESP, "Tracer", Config.espTracer, function(v) Config.espTracer = v end)
toggle(ESP, "Skeleton", Config.espSkeleton, function(v) Config.espSkeleton = v end)
toggle(ESP, "Chams", Config.espChams, function(v) Config.espChams = v end)
toggle(ESP, "Setas fora da tela", Config.offScreenInd, function(v) Config.offScreenInd = v end)

section(ESP, "⚙ AJUSTES")
slider(ESP, "Distância máxima", 100, 5000, Config.espMaxDist, function(v) Config.espMaxDist = v end)
toggle(ESP, "Ignorar time", Config.espTeamCheck, function(v) Config.espTeamCheck = v end)
colorRow(ESP, "Cor da ESP", 1, function(c)
    Config.espColorR = math.floor(c.R * 255)
    Config.espColorG = math.floor(c.G * 255)
    Config.espColorB = math.floor(c.B * 255)
end)

-- ============================================================================
-- TAB HITBOX
-- ============================================================================
section(HBX, "💀 HITBOX EXPANDER")
toggle(HBX, "Hitbox expandida", Config.hitbox, function(v)
    Config.hitbox = v
    if not v and restoreHitboxes then restoreHitboxes() end
end)
cycle(HBX, "Modo", { "Head", "Torso", "Both" }, Config.hitboxMode,
    function(v)
        Config.hitboxMode = v
        if restoreHitboxes then restoreHitboxes() end
    end)
slider(HBX, "Tamanho", 2, 30, Config.hitboxSize, function(v) Config.hitboxSize = v end)

-- ============================================================================
-- TAB PLAYER
-- ============================================================================
section(PLAY, "👥 JOGADORES")
playerListBox = mk("ScrollingFrame", {
    Size = UDim2.new(1, 0, 0, 150), BackgroundColor3 = THEME.card,
    BorderSizePixel = 0, ScrollBarThickness = 2,
    ScrollBarImageColor3 = THEME.accent, CanvasSize = UDim2.new(0, 0, 0, 500),
    AutomaticCanvasSize = Enum.AutomaticSize.Y,
    ScrollingDirection = Enum.ScrollingDirection.Y, ScrollingEnabled = true, Parent = PLAY,
})
corner(playerListBox, 10)
local plLayout = mk("UIListLayout", { Padding = UDim.new(0, 3), Parent = playerListBox })
mk("UIPadding", { PaddingAll = UDim.new(0, 5), Parent = playerListBox })

followStatusLbl = mk("TextLabel", {
    Size = UDim2.new(1, 0, 0, 28), BackgroundColor3 = THEME.bg,
    Text = "🎯 Alvo: —", TextColor3 = THEME.accent,
    Font = Enum.Font.GothamBold, TextSize = 10, BorderSizePixel = 0, Parent = PLAY,
})
corner(followStatusLbl, 7)
stroke(followStatusLbl, THEME.accent, 1)

refreshPlayerList = function()
    if not playerListBox then return end
    for _, c in ipairs(playerListBox:GetChildren()) do
        if c:IsA("Frame") then c:Destroy() end
    end
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LP then
            local row = mk("Frame", {
                Size = UDim2.new(1, -8, 0, 30), BackgroundColor3 = THEME.bg, Parent = playerListBox,
            })
            corner(row, 7)
            mk("TextLabel", {
                Size = UDim2.new(1, -14, 1, 0), Position = UDim2.fromOffset(12, 0),
                BackgroundTransparency = 1, Text = "👤 " .. p.Name,
                TextColor3 = THEME.text, Font = Enum.Font.GothamBold, TextSize = 10,
                TextXAlignment = Enum.TextXAlignment.Left,
                TextTruncate = Enum.TextTruncate.AtEnd, Parent = row,
            })
            local hit = mk("TextButton", {
                Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1, Text = "", Parent = row,
            })
            conn(hit.MouseButton1Click, function()
                Config.followTarget = p
                Config.following = false
                followStatusLbl.Text = "🎯 Alvo: " .. p.Name
                for _, c in ipairs(playerListBox:GetChildren()) do
                    if c:IsA("Frame") then c.BackgroundColor3 = THEME.bg end
                end
                row.BackgroundColor3 = THEME.accent
                save()
            end)
        end
    end
end
task.spawn(function() task.wait(0.4); safe(refreshPlayerList) end)
conn(Players.PlayerAdded, function() task.wait(0.4); safe(refreshPlayerList) end)
conn(Players.PlayerRemoving, function(p)
    if Config.followTarget == p then
        Config.followTarget = nil
        Config.following = false
        if followStatusLbl then followStatusLbl.Text = "🎯 Alvo: —" end
    end
    if ESPPool[p] then
        local o = ESPPool[p]
        for _, v in pairs(o) do
            if typeof(v) == "Instance" then pcall(function() v:Destroy() end) end
        end
        if o.skel then
            for i = 1, 6 do if o.skel[i] then pcall(function() o.skel[i]:Destroy() end) end end
        end
        ESPPool[p] = nil
    end
    task.wait(0.1); safe(refreshPlayerList)
end)

section(PLAY, "🎯 AÇÕES NO ALVO")
toggle(PLAY, "Seguir jogador (loop TP)", Config.following, function(v)
    if not Config.followTarget then
        if followStatusLbl then followStatusLbl.Text = "🎯 Alvo: selecione na lista" end
        Config.following = false
        return
    end
    Config.following = v
end)
button(PLAY, "📍 TP para alvo (1 vez)", Color3.fromRGB(45, 95, 220), function()
    if not Config.followTarget then return end
    local r = getRoot(LP.Character)
    local tr = Config.followTarget.Character and getRoot(Config.followTarget.Character)
    if r and tr then
        local target = tr.CFrame * CFrame.new(0, 0, 3)
        r.CFrame = target
        if Config.tpDefense and doTPDefense then doTPDefense(target) end
    end
end)
button(PLAY, "🧲 Trazer para mim", Color3.fromRGB(160, 60, 255), function()
    if not Config.followTarget then return end
    local r = getRoot(LP.Character)
    local tr = Config.followTarget.Character and getRoot(Config.followTarget.Character)
    if r and tr then tr.CFrame = r.CFrame * CFrame.new(0, 0, 3) end
end)
button(PLAY, "👁 Espectar", Color3.fromRGB(0, 165, 220), function()
    if not Config.followTarget then return end
    local h = Config.followTarget.Character and getHum(Config.followTarget.Character)
    local c = cam()
    if h and c then c.CameraSubject = h end
end)
button(PLAY, "🛑 Parar de seguir", Color3.fromRGB(200, 35, 65), function()
    Config.following = false
end)

section(PLAY, "🏃 MOVIMENTO")
toggle(PLAY, "Speed", Config.speed, function(v) Config.speed = v end)
slider(PLAY, "Velocidade", 16, 300, Config.speedVal, function(v) Config.speedVal = v end)
cycle(PLAY, "Modo speed", { "Normal", "CFrame" }, Config.speedMode == 2 and "CFrame" or "Normal",
    function(v) Config.speedMode = v == "Normal" and 1 or 2 end)
toggle(PLAY, "Jump Boost", Config.jump, function(v) Config.jump = v end)
slider(PLAY, "Força do pulo", 50, 400, Config.jumpVal, function(v) Config.jumpVal = v end)
toggle(PLAY, "Infinite Jump", Config.infJump, function(v) Config.infJump = v end)
toggle(PLAY, "Fly", Config.fly, function(v) Config.fly = v end)
slider(PLAY, "Fly Speed", 10, 250, Config.flySpeed, function(v) Config.flySpeed = v end)
toggle(PLAY, "Fly Smoothing", Config.flySmooth, function(v) Config.flySmooth = v end)
toggle(PLAY, "Noclip", Config.noclip, function(v) Config.noclip = v end)
toggle(PLAY, "Anti-Void", Config.antiVoid, function(v) Config.antiVoid = v end)
toggle(PLAY, "Anti-Fling", Config.antiFling, function(v) Config.antiFling = v end)
toggle(PLAY, "Zero-G (gravidade 0)", Config.zeroG, function(v)
    Config.zeroG = v
    WS.Gravity = v and 0 or OrigGravity
end)
toggle(PLAY, "God Mode (local)", Config.godMode, function(v) Config.godMode = v end)
toggle(PLAY, "Invisível (local)", Config.invisible, function(v) Config.invisible = v end)

section(PLAY, "🛡 EXTRAS")
toggle(PLAY, "Anti-AFK", Config.antiAFK, function(v) Config.antiAFK = v end)
toggle(PLAY, "Auto-Respawn", Config.autoRespawn, function(v) Config.autoRespawn = v end)
toggle(PLAY, "TP Defense (anti-rubberband)", Config.tpDefense, function(v) Config.tpDefense = v end)
toggle(PLAY, "Auto-Rejoin (se kickar)", Config.autoRejoin, function(v) Config.autoRejoin = v end)
slider(PLAY, "Camera FOV", 30, 120, 70, function(v)
    local c = cam(); if c then c.FieldOfView = v end
end)

-- ============================================================================
-- TAB VISUAL (10 funções)
-- ============================================================================
section(VIS, "🌌 CÉU & AMBIENTE")
cycle(VIS, "Preset de céu", { "Off", "Day", "Night", "Sunset", "Galaxy", "Void", "Blood", "Ice" },
    Config.skyPreset, function(v)
        Config.skyPreset = v
        if v ~= "Off" then applySky(v) end
    end)
toggle(VIS, "Rainbow sky (animado)", Config.rainbowSky, function(v)
    Config.rainbowSky = v
    if v and not rainbowConn then
        rainbowConn = RunService.Heartbeat:Connect(function()
            pcall(function()
                Lighting.ClockTime = (tick() * 0.5) % 24
                getCC().TintColor = Color3.fromHSV((tick() * 0.1) % 1, 0.5, 1)
                getCC().Enabled = true
            end)
        end)
    elseif not v and rainbowConn then
        rainbowConn:Disconnect()
        rainbowConn = nil
        getCC().TintColor = Color3.fromRGB(255, 255, 255)
    end
end)

section(VIS, "🌫 FOG & BRILHO")
slider(VIS, "Fog density", 0, 100, Config.fogDensity, function(v)
    Config.fogDensity = v
    applyFog(v / 100)
end)
slider(VIS, "Fog distância", 500, 20000, Config.fogDist, function(v)
    Config.fogDist = v
    applyFogDist(v)
end)
slider(VIS, "Ambient brightness", 0, 10, Config.brightness, function(v)
    Config.brightness = v
    applyBrightness(v)
end)
colorRow(VIS, "Cor do ambiente", 1, function(c)
    Config.ambientR = math.floor(c.R * 255)
    Config.ambientG = math.floor(c.G * 255)
    Config.ambientB = math.floor(c.B * 255)
    Lighting.Ambient = ambColor()
    Lighting.OutdoorAmbient = ambColor()
end)

section(VIS, "✨ BLOOM & COR")
slider(VIS, "Bloom intensidade", 0, 5, Config.bloomIntensity, function(v)
    Config.bloomIntensity = v
    local b = getBloom()
    b.Intensity = v
    b.Enabled = v > 0
end)
slider(VIS, "Bloom tamanho", 0, 60, Config.bloomSize, function(v)
    Config.bloomSize = v
    local b = getBloom()
    b.Size = v
end)
slider(VIS, "Saturação (CC)", -1, 1, Config.ccSat, function(v)
    Config.ccSat = v
    local cc = getCC()
    cc.Saturation = v
    cc.Enabled = true
end)
slider(VIS, "Contraste (CC)", -1, 1, Config.ccContrast, function(v)
    Config.ccContrast = v
    local cc = getCC()
    cc.Contrast = v
    cc.Enabled = true
end)

section(VIS, "⚙ SOMBRAS & RESET")
toggle(VIS, "Sombras do mundo", Config.shadows, function(v)
    Config.shadows = v
    applyShadows(v)
end)
button(VIS, "🔄 Resetar tudo visual", Color3.fromRGB(200, 35, 65), function()
    Config.skyPreset = "Off"; Config.rainbowSky = false
    Config.fogDensity = 0; Config.fogDist = 5000; Config.brightness = 2
    Config.bloomIntensity = 1; Config.bloomSize = 24
    Config.ccSat = 0; Config.ccContrast = 0
    Config.shadows = true
    if rainbowConn then rainbowConn:Disconnect(); rainbowConn = nil end
    pcall(function()
        Lighting.Brightness = OrigLighting.Brightness
        Lighting.ClockTime = OrigLighting.ClockTime
        Lighting.Ambient = OrigLighting.Ambient
        Lighting.OutdoorAmbient = OrigLighting.OutdoorAmbient
        Lighting.FogEnd = OrigLighting.FogEnd
        Lighting.FogStart = OrigLighting.FogStart
        Lighting.FogColor = OrigLighting.FogColor
        Lighting.GlobalShadows = OrigLighting.GlobalShadows
        local a = Lighting:FindFirstChild("ZayvennAtmo")
        if a then a.Density = 0; a.Haze = 0 end
        local b = Lighting:FindFirstChild("ZayvennBloom")
        if b then b.Enabled = false end
        local cc = Lighting:FindFirstChild("ZayvennCC")
        if cc then cc.Enabled = false; cc.Saturation = 0; cc.Contrast = 0; cc.TintColor = Color3.fromRGB(255,255,255) end
    end)
    notify("Visual", "Tudo resetado", THEME.ok)
end)

-- ============================================================================
-- TAB TP
-- ============================================================================
section(TEL, "🌀 TELEPORTE")
button(TEL, "📍 TP para cursor", Color3.fromRGB(45, 95, 220), function()
    local r = getRoot(LP.Character)
    local pos = lookRayHit()
    if r and pos then
        local target = CFrame.new(pos + Vector3.new(0, 3, 0))
        r.CFrame = target
        if Config.tpDefense and doTPDefense then doTPDefense(target) end
    end
end)
button(TEL, "🌌 TP para céu (500y)", Color3.fromRGB(80, 40, 200), function()
    local r = getRoot(LP.Character)
    if r then
        local target = CFrame.new(0, 500, 0)
        r.CFrame = target
        if Config.tpDefense and doTPDefense then doTPDefense(target) end
    end
end)
button(TEL, "🪐 TP para chão (5y)", Color3.fromRGB(80, 40, 200), function()
    local r = getRoot(LP.Character)
    if r then
        local target = CFrame.new(0, 5, 0)
        r.CFrame = target
        if Config.tpDefense and doTPDefense then doTPDefense(target) end
    end
end)

section(TEL, "💾 POSIÇÕES")
button(TEL, "Salvar P1", Color3.fromRGB(0, 165, 110), function()
    local r = getRoot(LP.Character); if r then genv.ZP1 = r.CFrame end
end)
button(TEL, "Carregar P1", Color3.fromRGB(0, 130, 90), function()
    local r = getRoot(LP.Character)
    if r and genv.ZP1 then
        r.CFrame = genv.ZP1
        if Config.tpDefense and doTPDefense then doTPDefense(genv.ZP1) end
    end
end)
button(TEL, "Salvar P2", Color3.fromRGB(0, 165, 110), function()
    local r = getRoot(LP.Character); if r then genv.ZP2 = r.CFrame end
end)
button(TEL, "Carregar P2", Color3.fromRGB(0, 130, 90), function()
    local r = getRoot(LP.Character)
    if r and genv.ZP2 then
        r.CFrame = genv.ZP2
        if Config.tpDefense and doTPDefense then doTPDefense(genv.ZP2) end
    end
end)

section(TEL, "🛠 SERVIDOR")
button(TEL, "⚡ Dar Click-TP Tool", Color3.fromRGB(0, 165, 220), function()
    local tool = Instance.new("Tool")
    tool.RequiresHandle = false
    tool.Name = "⚡ Click-TP"
    tool.Activated:Connect(function()
        local r = getRoot(LP.Character)
        local pos = lookRayHit()
        if r and pos then
            local target = CFrame.new(pos + Vector3.new(0, 3, 0))
            r.CFrame = target
            if Config.tpDefense and doTPDefense then doTPDefense(target) end
        end
    end)
    tool.Parent = LP:WaitForChild("Backpack")
end)
button(TEL, "🔄 Rejoin", Color3.fromRGB(115, 55, 220), function()
    save()
    if qot and genv.ZayvennScriptSource then pcall(function() qot(genv.ZayvennScriptSource) end) end
    TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, LP)
end)
button(TEL, "🌐 Server Hop", Color3.fromRGB(55, 115, 220), function()
    pcall(function()
        local url = "https://games.roblox.com/v1/games/" .. game.PlaceId .. "/servers/Public?sortOrder=Asc&limit=100"
        local d = HttpService:JSONDecode(game:HttpGet(url))
        for _, s in ipairs(d.data or {}) do
            if s.playing < s.maxPlayers and s.id ~= game.JobId then
                TeleportService:TeleportToPlaceInstance(game.PlaceId, s.id, LP)
                return
            end
        end
    end)
end)
button(TEL, "☠ Resetar personagem", Color3.fromRGB(200, 35, 65), function()
    local h = getHum(LP.Character); if h then h.Health = 0 end
end)

-- ============================================================================
-- TAB CONFIG (com FPS Boost expandido)
-- ============================================================================
section(CFG, "🚀 FPS BOOST (cinco chaves)")
toggle(CFG, "Ativar FPS Boost", Config.fpsBoost, function(v)
    Config.fpsBoost = v
    if v then
        notify("FPS Boost", "Ligado", THEME.ok)
    end
end)
toggle(CFG, "↳ Desligar sombras", Config.fpsShadows, function(v) Config.fpsShadows = v; if Config.fpsBoost then applyShadows(not v) end end)
toggle(CFG, "↳ Remover materiais", Config.fpsMaterials, function(v)
    Config.fpsMaterials = v
    if Config.fpsBoost and v then
        for _, obj in ipairs(WS:GetDescendants()) do
            if obj:IsA("BasePart") then pcall(function() obj.Material = Enum.Material.SmoothPlastic end) end
        end
    end
end)
toggle(CFG, "↳ Desligar partículas", Config.fpsParticles, function(v)
    Config.fpsParticles = v
    if Config.fpsBoost and v then
        for _, obj in ipairs(WS:GetDescendants()) do
            if obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Smoke") or obj:IsA("Fire")
               or obj:IsA("Sparkles") or obj:IsA("Beam") then
                pcall(function() obj.Enabled = false end)
            end
        end
    end
end)
toggle(CFG, "↳ Desligar pós-efeitos", Config.fpsLighting, function(v)
    Config.fpsLighting = v
    if Config.fpsBoost and v then
        for _, obj in ipairs(Lighting:GetChildren()) do
            if obj:IsA("PostEffect") and not obj.Name:find("Zayvenn") then
                pcall(function() obj.Enabled = false end)
            end
        end
    end
end)
toggle(CFG, "↳ Qualidade mínima", Config.fpsQuality, function(v)
    Config.fpsQuality = v
    if Config.fpsBoost and v then
        pcall(function() settings().Rendering.QualityLevel = Enum.QualityLevel.Level01 end)
        pcall(function() settings().Rendering.MeshPartDetailLevel = Enum.MeshPartDetailLevel.Level01 end)
    end
end)

section(CFG, "🎨 PERSONALIZAÇÃO DA UI")
slider(CFG, "Escala do menu", 0.5, 1.5, Config.uiScale, function(v)
    Config.uiScale = v
    if scaleObj then scaleObj.Scale = v end
end)
button(CFG, "🎯 Recentralizar", Color3.fromRGB(45, 95, 220), function()
    if Main then
        Main.Position = UDim2.new(0.5, -W/2, 0.5, -H/2)
        Main.Size = UDim2.fromOffset(W, H)
    end
end)
toggle(CFG, "Mostrar FPS", Config.showFps, function(v)
    Config.showFps = v
    if Watermark then Watermark.Visible = Config.showFps or Config.showPing end
end)
toggle(CFG, "Mostrar Ping", Config.showPing, function(v)
    Config.showPing = v
    if Watermark then Watermark.Visible = Config.showFps or Config.showPing end
end)

section(CFG, "⌨ KEYBINDS + PANIC")
mk("TextLabel", {
    Size = UDim2.new(1, 0, 0, 100), BackgroundColor3 = THEME.card,
    Text = "  F1 · Aimbot\n  F2 · Silent Magnet\n  F3 · ESP Box\n  F4 · Hitbox\n  F5 · Fly\n  F6 · Speed\n  F7 · Noclip\n  F8 · Follow target\n\n  Right Shift · PANIC (desliga tudo)",
    TextColor3 = THEME.sub, Font = Enum.Font.Gotham, TextSize = 10,
    TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top,
    BorderSizePixel = 0, Parent = CFG,
})
task.spawn(function()
    local last = CFG:GetChildren()[#CFG:GetChildren()]
    task.wait(0.15)
    if last and last.Parent then
        corner(last, 10)
        local pad = Instance.new("UIPadding", last)
        pad.PaddingTop = UDim.new(0, 8); pad.PaddingLeft = UDim.new(0, 12)
    end
end)

section(CFG, "💾 SISTEMA")
toggle(CFG, "Auto-Save config", Config.autoSave, function(v)
    Config.autoSave = v
    if v then save() end
end)
button(CFG, "💾 Salvar agora", Color3.fromRGB(0, 145, 90), function()
    save()
    notify("Salvo", "Config gravada", THEME.ok)
end)
button(CFG, "❌ Fechar Hub", Color3.fromRGB(200, 35, 65), function()
    if Unload then Unload() end
end)

-- ============================================================================
-- OVERLAYS DO JOGO
-- ============================================================================
FOVCircle = mk("Frame", {
    Name = "FOVC", AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.new(0.5, 0, 0.5, 0),
    Size = UDim2.fromOffset(Config.fov * 2, Config.fov * 2),
    BackgroundTransparency = 1, Visible = Config.showFov,
    ZIndex = 3, Parent = Gui,
})
corner(FOVCircle, 999)
stroke(FOVCircle, fovColor(), 2)

TargetBadge = mk("TextLabel", {
    Name = "TargetBadge", AnchorPoint = Vector2.new(0.5, 0.5),
    Size = UDim2.fromOffset(22, 22), BackgroundTransparency = 1,
    Text = "🎯", TextSize = 16, Visible = Config.showTarget,
    ZIndex = 10, Parent = Gui,
})

LockLine = mk("Frame", {
    Name = "LockLine", AnchorPoint = Vector2.new(0.5, 0.5),
    BorderSizePixel = 0, BackgroundColor3 = fovColor(),
    Visible = false, ZIndex = 2, Parent = Gui,
})

OffScreenArrow = mk("TextLabel", {
    Name = "OffScreenArrow", AnchorPoint = Vector2.new(0.5, 0.5),
    Size = UDim2.fromOffset(28, 28), BackgroundTransparency = 1,
    Text = "▶", TextSize = 22, TextColor3 = espColor(),
    Visible = false, ZIndex = 8, Parent = Gui,
})

Watermark = mk("Frame", {
    Name = "Watermark", Size = UDim2.fromOffset(280, 28),
    Position = UDim2.new(1, -292, 0, 10),
    BackgroundColor3 = THEME.bg, BackgroundTransparency = 0.12,
    BorderSizePixel = 0, Visible = Config.showFps or Config.showPing, Parent = Gui,
})
corner(Watermark, 8)
gradStroke(Watermark, 1.5)

wmTxt = mk("TextLabel", {
    Size = UDim2.new(1, -14, 1, 0), Position = UDim2.fromOffset(7, 0),
    BackgroundTransparency = 1, Text = "⚡ ZAYVENN PRO V1",
    TextColor3 = THEME.text, Font = Enum.Font.GothamBlack, TextSize = 10,
    TextXAlignment = Enum.TextXAlignment.Center, Parent = Watermark,
})

-- ============================================================================
-- BOLA FLUTUANTE
-- ============================================================================
Ball = mk("TextButton", {
    Name = "Ball", Size = UDim2.fromOffset(56, 56),
    Position = UDim2.new(Config.ballX, -28, Config.ballY, -28),
    BackgroundColor3 = THEME.bg, Text = "⚡Z", TextSize = 18,
    TextColor3 = Color3.fromRGB(255, 255, 255), Font = Enum.Font.GothamBlack,
    BorderSizePixel = 0, ZIndex = 100, Parent = Gui, AutoButtonColor = false,
})
corner(Ball, 28)
gradStroke(Ball, 2.5)

local ballInner = mk("Frame", {
    Size = UDim2.fromOffset(44, 44), Position = UDim2.fromOffset(6, 6),
    BackgroundColor3 = THEME.accent, BackgroundTransparency = 0.7,
    BorderSizePixel = 0, ZIndex = 99, Parent = Ball,
})
corner(ballInner, 22)
gradFill(ballInner)

task.spawn(function()
    while running and Ball and Ball.Parent do
        TS:Create(Ball, TweenInfo.new(1.2, Enum.EasingStyle.Sine), {
            Size = UDim2.fromOffset(58, 58),
            Position = UDim2.new(Config.ballX, -29, Config.ballY, -29),
        }):Play()
        task.wait(1.2)
        if not running then break end
        TS:Create(Ball, TweenInfo.new(1.2, Enum.EasingStyle.Sine), {
            Size = UDim2.fromOffset(54, 54),
            Position = UDim2.new(Config.ballX, -27, Config.ballY, -27),
        }):Play()
        task.wait(1.2)
    end
end)

-- ============================================================================
-- TOGGLE MENU
-- ============================================================================
toggleMenu = function(forceOpen)
    local shouldOpen = forceOpen
    if shouldOpen == nil then shouldOpen = not menuOpen end
    menuOpen = shouldOpen
    Config.menuOpen = shouldOpen
    if shouldOpen then
        Main.Visible = true
        Main.Size = UDim2.fromOffset(0, 0)
        Main.Position = UDim2.new(0.5, 0, 0.5, 0)
        TS:Create(Main, TweenInfo.new(0.35, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
            Size = UDim2.fromOffset(W, H),
            Position = UDim2.new(0.5, -W/2, 0.5, -H/2),
        }):Play()
    else
        TS:Create(Main, TweenInfo.new(0.25, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
            Size = UDim2.fromOffset(0, 0),
            Position = UDim2.new(0.5, 0, 0.5, 0),
        }):Play()
        task.delay(0.28, function() Main.Visible = false end)
    end
    save()
end

local ballDrag, ballStart, ballStartMouse, ballMoved
conn(Ball.InputBegan, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        ballDrag = true; ballMoved = false
        ballStart = Ball.Position; ballStartMouse = i.Position
    end
end)
conn(UIS.InputChanged, function(i)
    if not ballDrag then return end
    if i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch then
        local d = i.Position - ballStartMouse
        if d.Magnitude > 6 then ballMoved = true end
        if ballMoved and Gui.AbsoluteSize.X > 0 then
            Config.ballX = math.clamp(ballStart.X.Scale + d.X / Gui.AbsoluteSize.X, 0.03, 0.97)
            Config.ballY = math.clamp(ballStart.Y.Scale + d.Y / Gui.AbsoluteSize.Y, 0.03, 0.97)
            Ball.Position = UDim2.new(Config.ballX, -28, Config.ballY, -28)
        end
    end
end)
conn(UIS.InputEnded, function(i)
    if i.UserInputType ~= Enum.UserInputType.MouseButton1 and i.UserInputType ~= Enum.UserInputType.Touch then return end
    if not ballDrag then return end
    if not ballMoved then safe(toggleMenu) end
    ballDrag = false; save()
end)

conn(closeBtn.MouseButton1Click, function()
    if menuOpen then safe(toggleMenu, false) end
end)
conn(minBtn.MouseButton1Click, function()
    if Main.Size.Y.Offset == H then
        Main.Size = UDim2.fromOffset(W, 44)
        minBtn.Text = "+"
    else
        Main.Size = UDim2.fromOffset(W, H)
        minBtn.Text = "−"
    end
end)

-- Drag topbar
local dragTop, topStart, topStartMouse
conn(Top.InputBegan, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        dragTop = true; topStart = Main.Position; topStartMouse = i.Position
    end
end)
conn(UIS.InputChanged, function(i)
    if not dragTop then return end
    if i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch then
        local d = i.Position - topStartMouse
        Main.Position = UDim2.new(topStart.X.Scale, topStart.X.Offset + d.X, topStart.Y.Scale, topStart.Y.Offset + d.Y)
    end
end)
conn(UIS.InputEnded, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        dragTop = false
    end
end)

-- Drag watermark
local dragW, wStart, wStartMouse
conn(Watermark.InputBegan, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        dragW = true; wStart = Watermark.Position; wStartMouse = i.Position
    end
end)
conn(UIS.InputChanged, function(i)
    if not dragW then return end
    if i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch then
        local d = i.Position - wStartMouse
        Watermark.Position = UDim2.new(wStart.X.Scale, wStart.X.Offset + d.X, wStart.Y.Scale, wStart.Y.Offset + d.Y)
    end
end)
conn(UIS.InputEnded, function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        dragW = false
    end
end)

-- ============================================================================
-- DEFAULTS & CHARACTER HOOKS
-- ============================================================================
do
    local h = getHum(LP.Character)
    if h then DefaultWalk, DefaultJump = h.WalkSpeed, h.JumpPower end
end

reapplyOnSpawn = function(ch)
    task.wait(0.3)
    local h = getHum(ch)
    if not h then return end
    DefaultWalk, DefaultJump = h.WalkSpeed, h.JumpPower
    if Config.speed then h.WalkSpeed = Config.speedVal end
    if Config.jump then h.UseJumpPower = true; h.JumpPower = Config.jumpVal end
    local root = getRoot(ch)
    if Config.zeroG then WS.Gravity = 0 end
    if Config.godMode then h.Health = h.MaxHealth end
end
conn(LP.CharacterAdded, reapplyOnSpawn)

-- ============================================================================
-- KEYBINDS + PANIC
-- ============================================================================
panicShutdown = function()
    Config.aimbot = false
    Config.silentMagnet = false
    Config.silentFlick = false
    Config.espBox = false
    Config.espTracer = false
    Config.espChams = false
    Config.hitbox = false
    Config.fly = false
    Config.speed = false
    Config.noclip = false
    Config.following = false
    if restoreHitboxes then restoreHitboxes() end
    if stopFly then stopFly() end
    notify("🚨 PANIC", "Tudo desligado", THEME.danger)
end

conn(UIS.InputBegan, function(input, gp)
    if gp then return end
    if input.KeyCode == Enum.KeyCode.RightShift then
        panicShutdown()
        return
    end
    if not UIS.KeyboardEnabled then return end
    local kc = input.KeyCode
    if kc == Enum.KeyCode.F1 then
        Config.aimbot = not Config.aimbot
        notify("Aimbot", Config.aimbot and "ON" or "OFF", Config.aimbot and THEME.ok or THEME.sub)
    elseif kc == Enum.KeyCode.F2 then
        Config.silentMagnet = not Config.silentMagnet
        notify("Silent Magnet", Config.silentMagnet and "ON" or "OFF", Config.silentMagnet and THEME.ok or THEME.sub)
    elseif kc == Enum.KeyCode.F3 then
        Config.espBox = not Config.espBox
        notify("ESP Box", Config.espBox and "ON" or "OFF", Config.espBox and THEME.ok or THEME.sub)
    elseif kc == Enum.KeyCode.F4 then
        Config.hitbox = not Config.hitbox
        if not Config.hitbox and restoreHitboxes then restoreHitboxes() end
        notify("Hitbox", Config.hitbox and "ON" or "OFF", Config.hitbox and THEME.ok or THEME.sub)
    elseif kc == Enum.KeyCode.F5 then
        Config.fly = not Config.fly
        notify("Fly", Config.fly and "ON" or "OFF", Config.fly and THEME.ok or THEME.sub)
    elseif kc == Enum.KeyCode.F6 then
        Config.speed = not Config.speed
        notify("Speed", Config.speed and "ON" or "OFF", Config.speed and THEME.ok or THEME.sub)
    elseif kc == Enum.KeyCode.F7 then
        Config.noclip = not Config.noclip
        notify("Noclip", Config.noclip and "ON" or "OFF", Config.noclip and THEME.ok or THEME.sub)
    elseif kc == Enum.KeyCode.F8 then
        Config.following = not Config.following
        notify("Follow", Config.following and "ON" or "OFF", Config.following and THEME.ok or THEME.sub)
    end
    save()
end)

-- ============================================================================
-- TP DEFENSE
-- ============================================================================
doTPDefense = function(targetCF)
    if not Config.tpDefense then return end
    task.spawn(function()
        local endT = tick() + 0.4
        while tick() < endT and running do
            local root = getRoot(LP.Character)
            if root then pcall(function() root.CFrame = targetCF end) end
            RunService.Heartbeat:Wait()
        end
    end)
end

-- ============================================================================
-- FOV TARGET com prioridade
-- ============================================================================
local function isVisibleFromCam(part, char)
    local c = cam()
    if not c then return false end
    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = { LP.Character }
    local res = WS:Raycast(c.CFrame.Position, part.Position - c.CFrame.Position, params)
    return (not res) or res.Instance:IsDescendantOf(char)
end

local function computeFovTarget()
    local c = cam()
    if not c then return nil, math.huge, nil end
    local center = Vector2.new(c.ViewportSize.X / 2, c.ViewportSize.Y / 2)
    local myRoot = getRoot(LP.Character)
    local scoreFn
    if Config.targetPriority == "Closest" and myRoot then
        scoreFn = function(plr, part, dist2D)
            local r = getRoot(plr.Character)
            return r and (r.Position - myRoot.Position).Magnitude or 9999
        end
    elseif Config.targetPriority == "LowHP" then
        scoreFn = function(plr, part, dist2D)
            local hum = getHum(plr.Character)
            return hum and hum.Health or 9999
        end
    elseif Config.targetPriority == "Threat" and myRoot then
        scoreFn = function(plr, part, dist2D)
            local r = getRoot(plr.Character)
            if not r then return 9999 end
            local sh = (r.Position - myRoot.Position)
            local dist = sh.Magnitude
            if dist > 60 then return 9999 end
            local look = r.CFrame.LookVector
            local toMe = -sh.Unit
            local dot = look:Dot(toMe)
            return dist - dot * 40
        end
    else
        scoreFn = function(plr, part, dist2D) return dist2D end
    end

    local best, bestScore, bestP = nil, math.huge, nil
    for _, plr in ipairs(Players:GetPlayers()) do
        if isEnemy(plr) and plr.Character then
            local hum = getHum(plr.Character)
            if hum and hum.Health > 0 then
                local part = getAimPart(plr.Character)
                if part then
                    local sp, on = c:WorldToViewportPoint(part.Position)
                    if on then
                        local d = (Vector2.new(sp.X, sp.Y) - center).Magnitude
                        if d <= Config.fov then
                            if Config.wallCheck and not isVisibleFromCam(part, plr.Character) then
                                -- skip
                            else
                                local score = scoreFn(plr, part, d)
                                if score < bestScore then
                                    best, bestScore, bestP = plr, score, part
                                end
                            end
                        end
                    end
                end
            end
        end
    end
    return best, bestScore, bestP
end

local function predictedPos(part)
    if Config.prediction and part:IsA("BasePart") then
        return part.Position + part.AssemblyLinearVelocity * Config.predVal
    end
    return part.Position
end

-- ============================================================================
-- SILENT AIM TRIGGER
-- ============================================================================
local function triggerShoot()
    if not (Config.silentMagnet or Config.silentFlick) then return end
    local target, _, part = computeFovTarget()
    if not target or not target.Character then return end
    if not part then part = getAimPart(target.Character) end
    local c = cam()
    if not part or not c then return end

    local aimPos = predictedPos(part)

    if Config.silentFlick then
        c.CFrame = CFrame.new(c.CFrame.Position, aimPos)
    end

    if Config.silentMagnet and tick() >= magnetCooldown and not firingNow then
        magnetCooldown = tick() + 0.06 + math.random() * 0.03
        firingNow = true
        local origCF = part.CFrame
        local origSize = part.Size
        local origCollide = part.CanCollide
        local origMass = part.Massless
        local origTrans = part.Transparency
        local jitterSize = Config.hitboxSize * (0.9 + math.random() * 0.2)
        pcall(function()
            local dist = (part.Position - c.CFrame.Position).Magnitude
            local rayPoint = c.CFrame.Position + c.CFrame.LookVector * math.clamp(dist, 4, 500)
            part.CanCollide = false
            part.Massless = true
            part.Transparency = 1
            part.Size = Vector3.new(jitterSize, jitterSize, jitterSize)
            part.CFrame = CFrame.new(rayPoint)
        end)
        task.delay(0.06, function()
            pcall(function()
                if part and part.Parent then
                    part.CFrame = origCF
                    if not Config.hitbox then
                        part.Size = origSize
                        part.CanCollide = origCollide
                        part.Massless = origMass
                        part.Transparency = origTrans
                    end
                end
            end)
            firingNow = false
        end)
    end
end

local hookedTools = {}
local function hookChar(ch)
    if not ch then return end
    for _, c in ipairs(ch:GetChildren()) do
        if c:IsA("Tool") and not hookedTools[c] then
            hookedTools[c] = true
            conn(c.Activated, function() safe(triggerShoot) end)
        end
    end
    conn(ch.ChildAdded, function(c)
        if c:IsA("Tool") and not hookedTools[c] then
            hookedTools[c] = true
            conn(c.Activated, function() safe(triggerShoot) end)
        end
    end)
end
if LP.Character then hookChar(LP.Character) end
conn(LP.CharacterAdded, hookChar)

conn(UIS.InputBegan, function(i, gp)
    if gp then return end
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        safe(triggerShoot)
    end
end)

-- ============================================================================
-- HITBOX EXPANDER
-- ============================================================================
restoreHitboxes = function()
    for part, d in pairs(HitboxOrig) do
        if part and part.Parent then
            pcall(function()
                part.Size = d.Size
                part.Transparency = d.Transparency
                part.Color = d.Color
                part.Material = d.Material
                part.CanCollide = d.CanCollide
                part.Massless = d.Massless
            end)
        end
    end
    table.clear(HitboxOrig)
end

local lastHitbox = 0
local function updateHitbox()
    if tick() - lastHitbox < 0.1 then return end
    lastHitbox = tick()
    if not Config.hitbox then
        if next(HitboxOrig) then restoreHitboxes() end
        return
    end
    local col = espColor()
    for _, plr in ipairs(Players:GetPlayers()) do
        if isEnemy(plr) and plr.Character then
            local hum = getHum(plr.Character)
            if not hum or hum.Health > 0 then
                for _, part in ipairs(hitboxPartsOf(plr.Character)) do
                    if not HitboxOrig[part] then
                        HitboxOrig[part] = {
                            Size = part.Size, Transparency = part.Transparency,
                            Color = part.Color, Material = part.Material,
                            CanCollide = part.CanCollide, Massless = part.Massless,
                        }
                    end
                    local jitter = Config.hitboxSize * (0.92 + math.random() * 0.16)
                    part.Size = Vector3.new(jitter, jitter, jitter)
                    part.Transparency = 0.6
                    part.Color = col
                    part.Material = Enum.Material.Neon
                    part.CanCollide = false
                    part.Massless = true
                end
            end
        end
    end
end

-- ============================================================================
-- ESP
-- ============================================================================
local function createESP(plr)
    local o = {}
    o.box = mk("Frame", { BackgroundTransparency = 1, BorderSizePixel = 0, Visible = false, Parent = Gui })
    o.boxStroke = stroke(o.box, espColor(), 1.6)
    o.hpBg = mk("Frame", { BackgroundColor3 = Color3.fromRGB(15,15,15), BorderSizePixel = 0, Visible = false, Parent = Gui })
    o.hpFill = mk("Frame", { BorderSizePixel = 0, Parent = o.hpBg })
    o.nameLbl = mk("TextLabel", {
        AnchorPoint = Vector2.new(0.5, 1), Size = UDim2.fromOffset(180, 14),
        BackgroundTransparency = 1, TextStrokeTransparency = 0,
        Font = Enum.Font.GothamBlack, TextSize = 10, Visible = false, Parent = Gui,
    })
    o.distLbl = mk("TextLabel", {
        AnchorPoint = Vector2.new(0.5, 0), Size = UDim2.fromOffset(180, 14),
        BackgroundTransparency = 1, TextStrokeTransparency = 0,
        Font = Enum.Font.GothamBold, TextSize = 9, Visible = false, Parent = Gui,
    })
    o.tracer = mk("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), BorderSizePixel = 0, Visible = false, Parent = Gui })
    o.skel = {}
    for i = 1, 6 do
        o.skel[i] = mk("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), BorderSizePixel = 0, Visible = false, Parent = Gui })
    end
    ESPPool[plr] = o
    return o
end

local function hideESP(o)
    o.box.Visible = false; o.hpBg.Visible = false
    o.nameLbl.Visible = false; o.distLbl.Visible = false; o.tracer.Visible = false
    for i = 1, 6 do if o.skel[i] then o.skel[i].Visible = false end end
end

local function bonePos(ch, names)
    for _, n in ipairs(names) do
        local p = ch:FindFirstChild(n)
        if p and p:IsA("BasePart") then return p.Position end
    end
    return nil
end

local lastESP = 0
local function updateESP()
    if tick() - lastESP < 0.033 then return end
    lastESP = tick()
    local c = cam()
    if not c then return end
    local vp = c.ViewportSize
    local bottom = Vector2.new(vp.X / 2, vp.Y)
    local myRoot = getRoot(LP.Character)
    local anyOn = Config.espBox or Config.espTracer or Config.espHealth
        or Config.espDist or Config.espName or Config.espSkeleton
    local col = espColor()

    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LP then
            local o = ESPPool[plr] or createESP(plr)
            local drawn = false
            if anyOn then
                local ch = plr.Character
                local root = getRoot(ch)
                local hum = getHum(ch)
                local okTeam = not (Config.espTeamCheck and plr.Team and plr.Team == LP.Team)
                if root and okTeam and (not hum or hum.Health > 0) then
                    local dist = myRoot and (myRoot.Position - root.Position).Magnitude or 0
                    if dist <= Config.espMaxDist then
                        local rp = c:WorldToViewportPoint(root.Position)
                        if rp.Z > 0 then
                            local top = c:WorldToViewportPoint(root.Position + Vector3.new(0, 2.9, 0))
                            local bot = c:WorldToViewportPoint(root.Position - Vector3.new(0, 3.1, 0))
                            local h = math.max(math.abs(bot.Y - top.Y), 8)
                            local w = h * 0.55
                            local x = rp.X - w / 2
                            local y = top.Y
                            drawn = true

                            if Config.espBox then
                                o.box.Visible = true
                                o.box.Position = UDim2.fromOffset(x, y)
                                o.box.Size = UDim2.fromOffset(w, h)
                                o.boxStroke.Color = col
                            else o.box.Visible = false end

                            if Config.espName then
                                o.nameLbl.Visible = true
                                o.nameLbl.Text = "⚡ " .. plr.DisplayName
                                o.nameLbl.TextColor3 = col
                                o.nameLbl.Position = UDim2.fromOffset(rp.X, y)
                            else o.nameLbl.Visible = false end

                            if Config.espDist then
                                o.distLbl.Visible = true
                                o.distLbl.Text = "[" .. math.floor(dist) .. "m]"
                                o.distLbl.TextColor3 = col
                                o.distLbl.Position = UDim2.fromOffset(rp.X, y + h + 2)
                            else o.distLbl.Visible = false end

                            if Config.espHealth and hum and hum.MaxHealth > 0 then
                                local pct = math.clamp(hum.Health / hum.MaxHealth, 0, 1)
                                o.hpBg.Visible = true
                                o.hpBg.Position = UDim2.fromOffset(x - 5, y)
                                o.hpBg.Size = UDim2.fromOffset(3, h)
                                o.hpFill.Size = UDim2.new(1, 0, pct, 0)
                                o.hpFill.Position = UDim2.new(0, 0, 1 - pct, 0)
                                o.hpFill.BackgroundColor3 = Color3.fromHSV(pct * 0.33, 1, 1)
                            else o.hpBg.Visible = false end

                            if Config.espTracer then
                                local e = Vector2.new(rp.X, bot.Y)
                                local d = bottom - e
                                o.tracer.Visible = true
                                o.tracer.Size = UDim2.fromOffset(d.Magnitude, 1.5)
                                o.tracer.Position = UDim2.fromOffset((bottom.X + e.X)/2, (bottom.Y + e.Y)/2)
                                o.tracer.Rotation = math.deg(math.atan2(-d.Y, -d.X))
                                o.tracer.BackgroundColor3 = col
                            else o.tracer.Visible = false end

                            if Config.espSkeleton and ch then
                                local bones = {
                                    { {"Head"}, {"Torso", "UpperTorso"} },
                                    { {"Torso", "UpperTorso"}, {"LowerTorso", "Torso"} },
                                    { {"Torso", "UpperTorso"}, {"Left Arm", "LeftUpperArm"} },
                                    { {"Torso", "UpperTorso"}, {"Right Arm", "RightUpperArm"} },
                                    { {"Torso", "LowerTorso"}, {"Left Leg", "LeftUpperLeg"} },
                                    { {"Torso", "LowerTorso"}, {"Right Leg", "RightUpperLeg"} },
                                }
                                for i, pair in ipairs(bones) do
                                    local p1 = bonePos(ch, pair[1])
                                    local p2 = bonePos(ch, pair[2])
                                    local line = o.skel[i]
                                    if p1 and p2 then
                                        local s1 = c:WorldToViewportPoint(p1)
                                        local s2 = c:WorldToViewportPoint(p2)
                                        if s1.Z > 0 and s2.Z > 0 then
                                            local dx, dy = s2.X - s1.X, s2.Y - s1.Y
                                            local len = math.sqrt(dx*dx + dy*dy)
                                            line.Visible = true
                                            line.Size = UDim2.fromOffset(len, 1.2)
                                            line.Position = UDim2.fromOffset((s1.X + s2.X)/2, (s1.Y + s2.Y)/2)
                                            line.Rotation = math.deg(math.atan2(dy, dx))
                                            line.BackgroundColor3 = col
                                        else line.Visible = false end
                                    else line.Visible = false end
                                end
                            else
                                for i = 1, 6 do if o.skel[i] then o.skel[i].Visible = false end end
                            end
                        end
                    end
                end
            end
            if not drawn then hideESP(o) end
        end
    end
end

local function updateChams()
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LP then
            local ch = plr.Character
            if Config.espChams and ch and isEnemy(plr) then
                local hl = ch:FindFirstChild("ZayvennCham")
                if not hl then
                    hl = Instance.new("Highlight")
                    hl.Name = "ZayvennCham"
                    hl.FillTransparency = 0.45
                    hl.OutlineTransparency = 0
                    hl.OutlineColor = Color3.fromRGB(255, 255, 255)
                    hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                    hl.Adornee = ch
                    hl.Parent = ch
                end
                hl.FillColor = espColor()
            else
                local hl = ch and ch:FindFirstChild("ZayvennCham")
                if hl then hl:Destroy() end
            end
        end
    end
end

-- ============================================================================
-- MOVEMENT
-- ============================================================================
stopFly = function()
    if flyBV then flyBV:Destroy(); flyBV = nil end
    if flyBG then flyBG:Destroy(); flyBG = nil end
    local h = getHum(LP.Character)
    if h then h.PlatformStand = false end
end

local function updateMovement(dt)
    local ch = LP.Character
    local hum = getHum(ch)
    local root = getRoot(ch)
    if not hum then return end

    if Config.speed then
        if Config.speedMode == 1 then hum.WalkSpeed = Config.speedVal
        elseif root and hum.MoveDirection.Magnitude > 0 then
            root.CFrame = root.CFrame + hum.MoveDirection * Config.speedVal * dt
        end
    else
        hum.WalkSpeed = DefaultWalk
    end

    if Config.jump then
        hum.UseJumpPower = true; hum.JumpPower = Config.jumpVal
    else hum.JumpPower = DefaultJump end

    if Config.antiVoid and root and root.Position.Y < WS.FallenPartsDestroyHeight + 25 then
        root.AssemblyLinearVelocity = Vector3.new(0, 115, 0)
    end
    if Config.antiFling and root then
        local v = root.AssemblyLinearVelocity
        if v.Magnitude > 1000 then root.AssemblyLinearVelocity = Vector3.zero end
    end
    if Config.godMode then hum.Health = hum.MaxHealth end
    if Config.invisible then
        for _, v in ipairs(ch:GetDescendants()) do
            if v:IsA("BasePart") and v.Name ~= "HumanoidRootPart" then
                v.LocalTransparencyModifier = 1
            end
        end
    end

    local c = cam()
    if Config.fly and root and c then
        if not flyBV or flyBV.Parent ~= root then
            stopFly()
            flyBV = Instance.new("BodyVelocity")
            flyBV.MaxForce = Vector3.new(9e9, 9e9, 9e9)
            flyBV.Velocity = Vector3.zero
            flyBV.Parent = root
            flyBG = Instance.new("BodyGyro")
            flyBG.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
            flyBG.P = 1000; flyBG.D = 50
            flyBG.CFrame = c.CFrame
            flyBG.Parent = root
            hum.PlatformStand = true
        end
        flyBG.CFrame = c.CFrame
        local mv = c.CFrame:VectorToObjectSpace(hum.MoveDirection)
        local dir = c.CFrame.LookVector * (-mv.Z) + c.CFrame.RightVector * mv.X
        local targetVel = (dir.Magnitude > 0.05) and dir.Unit * Config.flySpeed or Vector3.zero
        if Config.flySmooth then
            flyBV.Velocity = flyBV.Velocity:Lerp(targetVel, math.min(dt * 8, 1))
        else
            flyBV.Velocity = targetVel
        end
    elseif not Config.fly and flyBV then
        stopFly()
    end
end

conn(RunService.Stepped, function()
    if Config.noclip and LP.Character then
        for _, p in ipairs(LP.Character:GetDescendants()) do
            if p:IsA("BasePart") and p.CanCollide then p.CanCollide = false end
        end
    end
end)
conn(UIS.JumpRequest, function()
    if Config.infJump then
        local h = getHum(LP.Character)
        if h then h:ChangeState(Enum.HumanoidStateType.Jumping) end
    end
end)
conn(LP.Idled, function()
    if Config.antiAFK then
        pcall(function()
            VirtualUser:CaptureController()
            VirtualUser:ClickButton2(Vector2.new())
        end)
    end
end)

-- Follow loop
task.spawn(function()
    while running and Gui and Gui.Parent do
        task.wait(0.15)
        if Config.following and Config.followTarget and Config.followTarget.Parent then
            local t = Config.followTarget
            if t.Character then
                local tr = getRoot(t.Character)
                local mine = getRoot(LP.Character)
                if tr and mine then
                    pcall(function() mine.CFrame = tr.CFrame * CFrame.new(0, 0, 3) end)
                end
            end
        end
    end
end)

-- Auto-Respawn + Auto-Rejoin
task.spawn(function()
    while running and Gui and Gui.Parent do
        task.wait(0.5)
        if Config.autoRespawn then
            local hum = getHum(LP.Character)
            if hum and hum.Health <= 0 then
                pcall(function()
                    VIM:SendKeyEvent(true, Enum.KeyCode.Space, false, game)
                    task.wait(0.1)
                    VIM:SendKeyEvent(false, Enum.KeyCode.Space, false, game)
                end)
            end
        end
    end
end)

-- Kick detect → auto-rejoin
conn(LP.CharacterRemoving, function()
    if Config.autoRejoin then
        task.delay(5, function()
            if not LP.Character and LP.Parent then
                pcall(function()
                    save()
                    if qot and genv.ZayvennScriptSource then qot(genv.ZayvennScriptSource) end
                    TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, LP)
                end)
            end
        end)
    end
end)

-- ============================================================================
-- LOOP PRINCIPAL
-- ============================================================================
local frames, lastT = 0, tick()
conn(RunService.RenderStepped, function(dt)
    frames = frames + 1
    if tick() - lastT >= 0.5 then
        local fps = math.floor(frames / (tick() - lastT))
        if fpsBadge then fpsBadge.Text = fps .. " FPS" end
        if Watermark and wmTxt and (Config.showFps or Config.showPing) then
            Watermark.Visible = true
            local ping = 0
            pcall(function()
                ping = math.floor(Stats.Network.ServerStatsItem["Data Ping"]:GetValue())
            end)
            local parts = { "⚡ ZAYVENN PRO V1" }
            if Config.showFps then table.insert(parts, "🚀 " .. fps .. " FPS") end
            if Config.showPing then table.insert(parts, "📶 " .. ping .. "ms") end
            wmTxt.Text = table.concat(parts, "  •  ")
        elseif Watermark then
            Watermark.Visible = false
        end
        frames, lastT = 0, tick()
    end

    local needTarget = Config.showTarget or Config.showLockLine or Config.aimbot or Config.offScreenInd
    local frameTarget, _, frameTargetPart
    if needTarget then
        frameTarget, _, frameTargetPart = computeFovTarget()
    end
    local c = cam()

    if TargetBadge then
        if Config.showTarget and frameTarget and frameTarget.Character and c then
            local part = frameTargetPart or getAimPart(frameTarget.Character)
            if part then
                local sp, on = c:WorldToViewportPoint(part.Position)
                if on then
                    TargetBadge.Visible = true
                    TargetBadge.Position = UDim2.fromOffset(sp.X, sp.Y)
                else TargetBadge.Visible = false end
            end
        else TargetBadge.Visible = false end
    end

    if LockLine then
        if Config.showLockLine and frameTarget and frameTarget.Character and c then
            local part = frameTargetPart or getAimPart(frameTarget.Character)
            if part then
                local sp, on = c:WorldToViewportPoint(part.Position)
                if on then
                    local center = Vector2.new(c.ViewportSize.X/2, c.ViewportSize.Y/2)
                    local dx, dy = sp.X - center.X, sp.Y - center.Y
                    local len = math.sqrt(dx*dx + dy*dy)
                    LockLine.Visible = true
                    LockLine.Size = UDim2.fromOffset(len, 2)
                    LockLine.Position = UDim2.fromOffset(center.X + dx/2, center.Y + dy/2)
                    LockLine.Rotation = math.deg(math.atan2(dy, dx))
                    LockLine.BackgroundColor3 = fovColor()
                else LockLine.Visible = false end
            end
        else LockLine.Visible = false end
    end

    -- Off-screen arrow
    if OffScreenArrow then
        if Config.offScreenInd and frameTarget and frameTarget.Character and c and frameTargetPart then
            local sp, on = c:WorldToViewportPoint(frameTargetPart.Position)
            if not on then
                local vp = c.ViewportSize
                local center = Vector2.new(vp.X/2, vp.Y/2)
                local dir = Vector2.new(sp.X - center.X, sp.Y - center.Y)
                if dir.Magnitude > 1 then
                    dir = dir.Unit
                    local margin = 50
                    local sx = (center.X - margin) / math.max(math.abs(dir.X), 0.001)
                    local sy = (center.Y - margin) / math.max(math.abs(dir.Y), 0.001)
                    local scale = math.min(sx, sy)
                    local pos = center + dir * scale
                    OffScreenArrow.Visible = true
                    OffScreenArrow.Position = UDim2.fromOffset(pos.X, pos.Y)
                    OffScreenArrow.Rotation = math.deg(math.atan2(dir.Y, dir.X))
                    OffScreenArrow.TextColor3 = espColor()
                else OffScreenArrow.Visible = false end
            else OffScreenArrow.Visible = false end
        else OffScreenArrow.Visible = false end
    end

    if Config.aimbot and frameTarget and frameTarget.Character and c then
        local part = frameTargetPart or getAimPart(frameTarget.Character)
        if part then
            local aimPos = predictedPos(part)
            local goal = CFrame.new(c.CFrame.Position, aimPos)
            c.CFrame = c.CFrame:Lerp(goal, math.clamp(Config.smooth, 0.05, 1))
        end
    end

    safe(updateMovement, dt)
    safe(updateHitbox)
    safe(updateESP)
end)

task.spawn(function()
    while running and Gui and Gui.Parent do
        task.wait(0.4)
        safe(updateChams)
    end
end)

-- ============================================================================
-- UNLOAD
-- ============================================================================
Unload = function()
    running = false
    save()
    for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
    if rainbowConn then rainbowConn:Disconnect(); rainbowConn = nil end
    if restoreHitboxes then restoreHitboxes() end
    if stopFly then stopFly() end
    WS.Gravity = OrigGravity
    pcall(function()
        Lighting.Brightness = OrigLighting.Brightness
        Lighting.ClockTime = OrigLighting.ClockTime
        Lighting.Ambient = OrigLighting.Ambient
        Lighting.OutdoorAmbient = OrigLighting.OutdoorAmbient
        Lighting.FogEnd = OrigLighting.FogEnd
        Lighting.FogStart = OrigLighting.FogStart
        Lighting.FogColor = OrigLighting.FogColor
        Lighting.GlobalShadows = OrigLighting.GlobalShadows
        local b = Lighting:FindFirstChild("ZayvennBloom"); if b then b:Destroy() end
        local cc = Lighting:FindFirstChild("ZayvennCC"); if cc then cc:Destroy() end
        local a = Lighting:FindFirstChild("ZayvennAtmo"); if a then a:Destroy() end
    end)
    local h = getHum(LP.Character)
    local c = cam()
    if h then
        h.WalkSpeed = DefaultWalk
        h.JumpPower = DefaultJump
        if c then c.CameraSubject = h end
    end
    if Gui then Gui:Destroy() end
end
genv.ZayvennProUnload = Unload
pcall(function() genv.ZayvennScriptSource = tostring(debug.info(1, "s")) end)

if Tabs.aim then
    Tabs.aim.BackgroundColor3 = THEME.accent
    Tabs.aim.TextColor3 = Color3.fromRGB(255, 255, 255)
    if Pages.aim then Pages.aim.Visible = true end
end

if menuOpen then
    Main.Size = UDim2.fromOffset(W, H)
    Main.Position = UDim2.new(0.5, -W/2, 0.5, -H/2)
    Main.Visible = true
else
    Main.Visible = false
    Main.Size = UDim2.fromOffset(0, 0)
end

-- Aplica visual salvo
if Config.skyPreset ~= "Off" then pcall(function() applySky(Config.skyPreset) end) end
if Config.fogDensity > 0 then pcall(function() applyFog(Config.fogDensity / 100) end) end
if Config.shadows ~= OrigLighting.GlobalShadows then pcall(function() applyShadows(Config.shadows) end) end

print(("[ZAYVENN PRO V1 · BUILD 4] ok · mobile=%s · scale=%.2f · visual=%s")
    :format(tostring(isMobile), Config.uiScale, Config.skyPreset))
