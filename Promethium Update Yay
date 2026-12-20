--[[
	Promethium
	Informant-style GUI
	Credits: Yateo

	Silent Aim modes:
	1) Prison Life castRay hook (filtergc + hookfunction) — open-source method
	2) Mouse.Hit / Mouse.Target metamethod hook — toolbox / older guns
	Neither works on Arsenal-style camera-ray systems.
]]

local Players         = game:GetService("Players")
local RunService      = game:GetService("RunService")
local UIS             = game:GetService("UserInputService")
local Lighting        = game:GetService("Lighting")
local TeleportService = game:GetService("TeleportService")
local VirtualUser     = game:GetService("VirtualUser")
local HttpService     = game:GetService("HttpService")
local Debris          = game:GetService("Debris")

local LP     = Players.LocalPlayer
local Camera = workspace.CurrentCamera
local Mouse  = LP:GetMouse()

pcall(function()
	local old = LP.PlayerGui:FindFirstChild("Promethium")
	if old then old:Destroy() end
end)

----------------------------------------------------------------
-- Theme
----------------------------------------------------------------
local Theme = {
	Bg        = Color3.fromRGB(10, 10, 12),
	Panel     = Color3.fromRGB(14, 14, 16),
	Section   = Color3.fromRGB(18, 18, 20),
	Text      = Color3.fromRGB(220, 220, 220),
	Muted     = Color3.fromRGB(140, 140, 140),
	Accent    = Color3.fromRGB(148, 92, 255),
	ToggleOn  = Color3.fromRGB(148, 92, 255),
	ToggleOff = Color3.fromRGB(50, 50, 55),
	Border    = Color3.fromRGB(35, 35, 40),
}

local CFG = {
	Name = "Promethium",
	ToggleKey = Enum.KeyCode.RightShift,
	ConfigFile = "Promethium_Config.json",
}

local S = {
	ESP = false, ESPBox = true, ESPName = true, ESPHealth = true, ESPDistance = true,
	ESPSkeleton = false, ESPChams = false, ESPTracers = false, ESPRainbow = false,
	ESPTeamCheck = true, ESPMaxDist = 1500,

	Aimbot = false, SilentAim = false, StickyAim = false, ShowFOV = true,
	FOV = 140, Smooth = 35, Prediction = 0.12,
	AimTeamCheck = true, WallCheck = true, AimPart = "Head",

	Fly = false, FlySpeed = 70, Noclip = false, Speed = false, SpeedValue = 28,
	Jump = false, JumpPower = 80, InfJump = false, ClickTP = false, BunnyHop = false,

	Fling = false, Spinbot = false, SpinSpeed = 5,

	Fullbright = false, NoFog = false, NoShadows = false, CustomTime = false, Time = 12,
	CustomAmbient = false, AmbientR = 100, AmbientG = 100, AmbientB = 100,
	OutdoorAmbientR = 100, OutdoorAmbientG = 100, OutdoorAmbientB = 100,
	Brightness = 2, FOVChanger = false, CamFOV = 90,
	Freecam = false, FreecamSpeed = 60, LowGraphics = false,

	Crosshair = false, CrossSize = 8, CrossGap = 4, CrossThick = 1,
	CrossR = 148, CrossG = 92, CrossB = 255, CrossDot = true, HideCursor = true,
	UIScale = 100,
	AntiAFK = true, Watermark = true, ShowInfo = true, AutoRejoin = false,
	NotifyOn = true, StreamerMode = false, XRay = false, ThirdPerson = false,
	ThirdPersonDist = 12, VSyncUnlock = false,
}

local AimParts = {"Head", "Torso", "Closest"}
local aimIndex = 1
local Binds = {}
local bindUIs = {}
local listening = nil

----------------------------------------------------------------
-- Drawing
----------------------------------------------------------------
local DrawingLib, hasDrawing = nil, false
pcall(function()
	if Drawing then DrawingLib = Drawing hasDrawing = true end
end)
if not hasDrawing then
	pcall(function()
		if getgenv and getgenv().Drawing then DrawingLib = getgenv().Drawing hasDrawing = true end
	end)
end

----------------------------------------------------------------
-- Utils
----------------------------------------------------------------
local connections = {}
local function connect(sig, fn)
	local c = sig:Connect(fn)
	table.insert(connections, c)
	return c
end

local function create(class, props)
	local i = Instance.new(class)
	if props then
		for k, v in pairs(props) do
			i[k] = v
		end
	end
	return i
end

local function getChar(plr)
	local c = plr and plr.Character
	if not c then return end
	local h = c:FindFirstChildOfClass("Humanoid")
	local r = c:FindFirstChild("HumanoidRootPart")
	if h and r and h.Health > 0 then return c, h, r end
end

local function isTeam(plr)
	return plr.Team and plr.Team == LP.Team
end

local NotifHolder
local function notify(text)
	if not S.NotifyOn then return end
	print("[Promethium] " .. text)
	if not NotifHolder or not NotifHolder.Parent then return end
	local row = Instance.new("TextLabel")
	row.BackgroundColor3 = Theme.Panel
	row.BorderSizePixel = 0
	row.Size = UDim2.new(1, 0, 0, 22)
	row.Font = Enum.Font.Code
	row.TextSize = 12
	row.TextColor3 = Theme.Text
	row.TextXAlignment = Enum.TextXAlignment.Left
	row.Text = "  " .. text
	row.Parent = NotifHolder
	local stroke = Instance.new("UIStroke")
	stroke.Color = Theme.Accent
	stroke.Thickness = 1
	stroke.Parent = row
	task.delay(2.5, function()
		if row and row.Parent then row:Destroy() end
	end)
end

----------------------------------------------------------------
-- Screen
----------------------------------------------------------------
local Screen = create("ScreenGui", {
	Name = CFG.Name,
	ResetOnSpawn = false,
	IgnoreGuiInset = true,
	ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
	DisplayOrder = 250,
	Parent = LP:WaitForChild("PlayerGui"),
})

local UIScaleObj = create("UIScale", {Parent = Screen, Scale = S.UIScale / 100})

NotifHolder = create("Frame", {
	Parent = Screen,
	BackgroundTransparency = 1,
	Position = UDim2.fromOffset(8, 36),
	Size = UDim2.fromOffset(320, 200),
	ZIndex = 50,
})
create("UIListLayout", {
	Parent = NotifHolder,
	Padding = UDim.new(0, 4),
	SortOrder = Enum.SortOrder.LayoutOrder,
})

local Watermark = create("Frame", {
	Parent = Screen,
	BackgroundColor3 = Theme.Panel,
	Position = UDim2.fromOffset(8, 8),
	Size = UDim2.fromOffset(230, 22),
	BorderSizePixel = 0,
	Visible = S.Watermark,
})
create("UIStroke", {Parent = Watermark, Color = Theme.Accent, Thickness = 1})
local WatermarkText = create("TextLabel", {
	Parent = Watermark,
	BackgroundTransparency = 1,
	Size = UDim2.fromScale(1, 1),
	Font = Enum.Font.Code,
	Text = "Promethium | 0 FPS",
	TextSize = 12,
	TextColor3 = Theme.Text,
})

local FOVCircle = create("Frame", {
	Parent = Screen,
	AnchorPoint = Vector2.new(0.5, 0.5),
	BackgroundTransparency = 1,
	Size = UDim2.fromOffset(S.FOV * 2, S.FOV * 2),
	Visible = false,
})
create("UICorner", {Parent = FOVCircle, CornerRadius = UDim.new(1, 0)})
create("UIStroke", {Parent = FOVCircle, Color = Theme.Accent, Thickness = 1})

local Cross = {} -- 4 lines + optional center dot
if hasDrawing and DrawingLib then
	for i = 1, 4 do
		local l = DrawingLib.new("Line")
		l.Thickness = 1
		l.Color = Theme.Accent
		l.Visible = false
		Cross[i] = l
	end
	local dot = DrawingLib.new("Circle")
	dot.Filled = true
	dot.NumSides = 12
	dot.Radius = 1.5
	dot.Visible = false
	Cross.dot = dot
end

----------------------------------------------------------------
-- Window
----------------------------------------------------------------
local Window = create("Frame", {
	Parent = Screen,
	AnchorPoint = Vector2.new(0.5, 0.5),
	Position = UDim2.fromScale(0.5, 0.5),
	Size = UDim2.fromOffset(600, 460),
	BackgroundColor3 = Theme.Bg,
	BorderSizePixel = 0,
})
create("UIStroke", {Parent = Window, Color = Theme.Accent, Thickness = 1})

local InfoBar = create("Frame", {
	Parent = Window,
	Size = UDim2.new(1, 0, 0, 22),
	BackgroundColor3 = Theme.Panel,
	BorderSizePixel = 0,
	Visible = S.ShowInfo,
})
create("UIStroke", {Parent = InfoBar, Color = Theme.Accent, Thickness = 1})
create("TextLabel", {
	Parent = InfoBar,
	BackgroundTransparency = 1,
	Size = UDim2.fromScale(1, 1),
	Font = Enum.Font.Code,
	Text = "Promethium  |  RightShift",
	TextSize = 11,
	TextColor3 = Theme.Muted,
})

local TitleBar = create("Frame", {
	Parent = Window,
	Position = UDim2.fromOffset(0, 22),
	Size = UDim2.new(1, 0, 0, 28),
	BackgroundColor3 = Theme.Panel,
	BorderSizePixel = 0,
})
create("TextLabel", {
	Parent = TitleBar,
	BackgroundTransparency = 1,
	Position = UDim2.fromOffset(10, 0),
	Size = UDim2.new(1, -20, 1, 0),
	Font = Enum.Font.Code,
	Text = "Promethium",
	TextSize = 14,
	TextColor3 = Theme.Accent,
	TextXAlignment = Enum.TextXAlignment.Left,
})

do
	local dragging, startPos, startInput
	connect(TitleBar.InputBegan, function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then
			dragging = true
			startPos = Window.Position
			startInput = input.Position
		end
	end)
	connect(UIS.InputChanged, function(input)
		if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
			local delta = input.Position - startInput
			Window.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
		end
	end)
	connect(UIS.InputEnded, function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end
	end)
end

local TabBar = create("Frame", {
	Parent = Window,
	Position = UDim2.fromOffset(0, 50),
	Size = UDim2.new(1, 0, 0, 24),
	BackgroundColor3 = Theme.Panel,
	BorderSizePixel = 0,
})

local Content = create("Frame", {
	Parent = Window,
	Position = UDim2.fromOffset(0, 74),
	Size = UDim2.new(1, 0, 1, -74),
	BackgroundColor3 = Theme.Bg,
	BorderSizePixel = 0,
})

local tabs = {}
local currentTab

local function switchTab(name)
	if currentTab == name then return end
	for n, t in pairs(tabs) do
		t.page.Visible = (n == name)
		t.btn.TextColor3 = (n == name) and Theme.Accent or Theme.Muted
		t.btn.BackgroundColor3 = (n == name) and Theme.Section or Theme.Panel
	end
	currentTab = name
end

local function addTab(name)
	local btn = create("TextButton", {
		Parent = TabBar,
		Size = UDim2.new(0, 80, 1, 0),
		BackgroundColor3 = Theme.Panel,
		Font = Enum.Font.Code,
		Text = name,
		TextSize = 12,
		TextColor3 = Theme.Muted,
		AutoButtonColor = false,
		BorderSizePixel = 0,
	})
	local page = create("ScrollingFrame", {
		Parent = Content,
		Size = UDim2.fromScale(1, 1),
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		ScrollBarThickness = 2,
		ScrollBarImageColor3 = Theme.Accent,
		AutomaticCanvasSize = Enum.AutomaticSize.Y,
		CanvasSize = UDim2.new(),
		Visible = false,
	})
	create("UIListLayout", {Parent = page, Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder})
	create("UIPadding", {
		Parent = page,
		PaddingTop = UDim.new(0, 8),
		PaddingLeft = UDim.new(0, 10),
		PaddingRight = UDim.new(0, 10),
		PaddingBottom = UDim.new(0, 10),
	})
	tabs[name] = {btn = btn, page = page}
	btn.MouseButton1Click:Connect(function() switchTab(name) end)
	local i = 0
	for _ in pairs(tabs) do i += 1 end
	btn.Position = UDim2.fromOffset((i - 1) * 80, 0)
	return page
end

local function section(page, text)
	local f = create("Frame", {Parent = page, Size = UDim2.new(1, 0, 0, 18), BackgroundTransparency = 1})
	create("TextLabel", {
		Parent = f, BackgroundTransparency = 1, Size = UDim2.new(1, 0, 1, 0),
		Font = Enum.Font.Code, Text = text, TextSize = 12, TextColor3 = Theme.Accent,
		TextXAlignment = Enum.TextXAlignment.Left,
	})
	create("Frame", {
		Parent = f, Position = UDim2.new(0, 0, 1, -1), Size = UDim2.new(1, 0, 0, 1),
		BackgroundColor3 = Theme.Accent, BorderSizePixel = 0,
	})
end

local function setToggle(key, value)
	S[key] = value
	local ui = bindUIs[key]
	if ui then
		ui.box.BackgroundColor3 = value and Theme.ToggleOn or Theme.ToggleOff
		if ui.cb then ui.cb(value) end
	end
end

local function toggle(page, text, key, cb)
	local row = create("Frame", {
		Parent = page, Size = UDim2.new(1, 0, 0, 22), BackgroundTransparency = 1,
	})
	local box = create("Frame", {
		Parent = row, Size = UDim2.fromOffset(12, 12), Position = UDim2.fromOffset(2, 5),
		BackgroundColor3 = S[key] and Theme.ToggleOn or Theme.ToggleOff, BorderSizePixel = 0,
	})
	create("UIStroke", {Parent = box, Color = Theme.Border, Thickness = 1})
	local hit = create("TextButton", {
		Parent = row, BackgroundTransparency = 1, Size = UDim2.new(1, -54, 1, 0),
		Text = "", AutoButtonColor = false,
	})
	create("TextLabel", {
		Parent = row, BackgroundTransparency = 1, Position = UDim2.fromOffset(20, 0),
		Size = UDim2.new(1, -78, 1, 0), Font = Enum.Font.Code, Text = text, TextSize = 12,
		TextColor3 = Theme.Text, TextXAlignment = Enum.TextXAlignment.Left,
	})
	local bindBtn = create("TextButton", {
		Parent = row, AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, 0, 0.5, 0),
		Size = UDim2.fromOffset(48, 16), BackgroundColor3 = Theme.Section,
		Font = Enum.Font.Code, Text = Binds[key] or "...", TextSize = 11,
		TextColor3 = Theme.Accent, AutoButtonColor = false, BorderSizePixel = 0,
	})
	create("UIStroke", {Parent = bindBtn, Color = Theme.Border, Thickness = 1})
	bindUIs[key] = {box = box, btn = bindBtn, cb = cb}
	hit.MouseButton1Click:Connect(function()
		setToggle(key, not S[key])
	end)
	bindBtn.MouseButton1Click:Connect(function()
		listening = key
		bindBtn.Text = "..."
		notify("Press a key for " .. text .. "  (Backspace clears)")
	end)
end

local function slider(page, text, key, min, max, step)
	local row = create("Frame", {Parent = page, Size = UDim2.new(1, 0, 0, 36), BackgroundTransparency = 1})
	local label = create("TextLabel", {
		Parent = row, BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 16),
		Font = Enum.Font.Code, Text = text .. ": " .. tostring(S[key]), TextSize = 12,
		TextColor3 = Theme.Text, TextXAlignment = Enum.TextXAlignment.Left,
	})
	local barBG = create("Frame", {
		Parent = row, Position = UDim2.fromOffset(0, 20), Size = UDim2.new(1, 0, 0, 6),
		BackgroundColor3 = Theme.Section, BorderSizePixel = 0,
	})
	local fill = create("Frame", {
		Parent = barBG, Size = UDim2.new(0, 0, 1, 0), BackgroundColor3 = Theme.Accent, BorderSizePixel = 0,
	})
	local knob = create("Frame", {
		Parent = barBG, AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0, 0, 0.5, 0),
		Size = UDim2.fromOffset(10, 10), BackgroundColor3 = Color3.fromRGB(255, 255, 255), BorderSizePixel = 0,
	})
	local function render()
		local pct = (S[key] - min) / math.max(max - min, 0.001)
		fill.Size = UDim2.new(pct, 0, 1, 0)
		knob.Position = UDim2.new(pct, 0, 0.5, 0)
		local shown = S[key]
		if step < 1 then shown = string.format("%.2f", shown) end
		label.Text = text .. ": " .. tostring(shown)
	end
	render()
	local sliding = false
	local function update(x)
		local rel = math.clamp((x - barBG.AbsolutePosition.X) / math.max(barBG.AbsoluteSize.X, 1), 0, 1)
		local value = math.floor((min + (max - min) * rel) / step + 0.5) * step
		value = math.clamp(value, min, max)
		if math.abs(value - S[key]) > 1e-4 then
			S[key] = value
			render()
		end
	end
	barBG.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then
			sliding = true
			update(input.Position.X)
		end
	end)
	connect(UIS.InputChanged, function(input)
		if sliding and input.UserInputType == Enum.UserInputType.MouseMovement then
			update(input.Position.X)
		end
	end)
	connect(UIS.InputEnded, function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then sliding = false end
	end)
end

local function button(page, text, cb)
	local b = create("TextButton", {
		Parent = page, Size = UDim2.new(1, 0, 0, 22), BackgroundColor3 = Theme.Section,
		Font = Enum.Font.Code, Text = text, TextSize = 12, TextColor3 = Theme.Text,
		AutoButtonColor = false, BorderSizePixel = 0,
	})
	create("UIStroke", {Parent = b, Color = Theme.Border, Thickness = 1})
	b.MouseButton1Click:Connect(cb)
end

local function cycle(page, text, getLabel, onClick)
	local row = create("TextButton", {
		Parent = page, Size = UDim2.new(1, 0, 0, 22), BackgroundTransparency = 1, Text = "", AutoButtonColor = false,
	})
	local label = create("TextLabel", {
		Parent = row, BackgroundTransparency = 1, Size = UDim2.fromScale(1, 1),
		Font = Enum.Font.Code, Text = text .. ": " .. getLabel(), TextSize = 12,
		TextColor3 = Theme.Text, TextXAlignment = Enum.TextXAlignment.Left,
	})
	row.MouseButton1Click:Connect(function()
		onClick()
		label.Text = text .. ": " .. getLabel()
	end)
end

local activePicker
local function openColorPicker(title, initialColor, onChange)
	if activePicker then activePicker:Destroy() activePicker = nil end
	local h, s, v = Color3.toHSV(initialColor)

	local modal = create("Frame", {
		Parent = Screen,
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0.5, 0.5),
		Size = UDim2.fromOffset(260, 280),
		BackgroundColor3 = Theme.Bg,
		BorderSizePixel = 0,
		ZIndex = 100,
	})
	create("UIStroke", {Parent = modal, Color = Theme.Accent, Thickness = 1})
	activePicker = modal

	create("TextLabel", {
		Parent = modal, BackgroundTransparency = 1,
		Size = UDim2.new(1, -30, 0, 24), Position = UDim2.fromOffset(8, 4),
		Font = Enum.Font.Code, TextSize = 13, TextColor3 = Theme.Accent,
		TextXAlignment = Enum.TextXAlignment.Left, Text = title or "Color Picker", ZIndex = 101,
	})
	local closeBtn = create("TextButton", {
		Parent = modal, AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -6, 0, 4),
		Size = UDim2.fromOffset(22, 22), BackgroundColor3 = Theme.Section, BorderSizePixel = 0,
		Font = Enum.Font.Code, Text = "X", TextSize = 12, TextColor3 = Theme.Text,
		AutoButtonColor = false, ZIndex = 101,
	})
	closeBtn.MouseButton1Click:Connect(function()
		modal:Destroy()
		activePicker = nil
	end)

	-- SV square
	local sv = create("Frame", {
		Parent = modal, Position = UDim2.fromOffset(12, 34),
		Size = UDim2.fromOffset(180, 160), BackgroundColor3 = Color3.fromHSV(h, 1, 1),
		BorderSizePixel = 0, ZIndex = 101,
	})
	create("UIStroke", {Parent = sv, Color = Theme.Border, Thickness = 1})
	local satGrad = create("Frame", {
		Parent = sv, Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(1, 1, 1),
		BorderSizePixel = 0, ZIndex = 102,
	})
	local g1 = Instance.new("UIGradient")
	g1.Transparency = NumberSequence.new({
		NumberSequenceKeypoint.new(0, 0),
		NumberSequenceKeypoint.new(1, 1),
	})
	g1.Parent = satGrad
	local valGrad = create("Frame", {
		Parent = sv, Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(0, 0, 0),
		BorderSizePixel = 0, ZIndex = 103,
	})
	local g2 = Instance.new("UIGradient")
	g2.Rotation = 90
	g2.Transparency = NumberSequence.new({
		NumberSequenceKeypoint.new(0, 1),
		NumberSequenceKeypoint.new(1, 0),
	})
	g2.Parent = valGrad

	local svKnob = create("Frame", {
		Parent = sv, AnchorPoint = Vector2.new(0.5, 0.5),
		Size = UDim2.fromOffset(10, 10), BackgroundColor3 = Color3.new(1, 1, 1),
		BorderSizePixel = 0, ZIndex = 104,
		Position = UDim2.fromScale(s, 1 - v),
	})
	create("UICorner", {Parent = svKnob, CornerRadius = UDim.new(1, 0)})
	create("UIStroke", {Parent = svKnob, Color = Color3.new(0, 0, 0), Thickness = 1})

	-- Hue bar
	local hueBar = create("Frame", {
		Parent = modal, Position = UDim2.fromOffset(202, 34),
		Size = UDim2.fromOffset(18, 160), BackgroundColor3 = Color3.new(1, 1, 1),
		BorderSizePixel = 0, ZIndex = 101,
	})
	create("UIStroke", {Parent = hueBar, Color = Theme.Border, Thickness = 1})
	local hg = Instance.new("UIGradient")
	hg.Rotation = 90
	hg.Color = ColorSequence.new({
		ColorSequenceKeypoint.new(0.00, Color3.fromHSV(0, 1, 1)),
		ColorSequenceKeypoint.new(0.16, Color3.fromHSV(0.16, 1, 1)),
		ColorSequenceKeypoint.new(0.33, Color3.fromHSV(0.33, 1, 1)),
		ColorSequenceKeypoint.new(0.50, Color3.fromHSV(0.50, 1, 1)),
		ColorSequenceKeypoint.new(0.66, Color3.fromHSV(0.66, 1, 1)),
		ColorSequenceKeypoint.new(0.83, Color3.fromHSV(0.83, 1, 1)),
		ColorSequenceKeypoint.new(1.00, Color3.fromHSV(1, 1, 1)),
	})
	hg.Parent = hueBar
	local hueKnob = create("Frame", {
		Parent = hueBar, AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0.5, h),
		Size = UDim2.new(1, 4, 0, 4), BackgroundColor3 = Color3.new(1, 1, 1),
		BorderSizePixel = 0, ZIndex = 102,
	})
	create("UIStroke", {Parent = hueKnob, Color = Color3.new(0, 0, 0), Thickness = 1})

	local preview = create("Frame", {
		Parent = modal, Position = UDim2.fromOffset(12, 204),
		Size = UDim2.fromOffset(48, 28), BackgroundColor3 = initialColor,
		BorderSizePixel = 0, ZIndex = 101,
	})
	create("UIStroke", {Parent = preview, Color = Theme.Border, Thickness = 1})
	local hexLabel = create("TextLabel", {
		Parent = modal, BackgroundTransparency = 1,
		Position = UDim2.fromOffset(68, 204), Size = UDim2.fromOffset(120, 28),
		Font = Enum.Font.Code, TextSize = 12, TextColor3 = Theme.Text,
		TextXAlignment = Enum.TextXAlignment.Left, ZIndex = 101,
	})
	local function updateHex(c)
		hexLabel.Text = string.format("#%02X%02X%02X",
			math.floor(c.R * 255 + 0.5),
			math.floor(c.G * 255 + 0.5),
			math.floor(c.B * 255 + 0.5))
	end
	updateHex(initialColor)

	local function emit()
		local c = Color3.fromHSV(h, s, v)
		sv.BackgroundColor3 = Color3.fromHSV(h, 1, 1)
		preview.BackgroundColor3 = c
		updateHex(c)
		if onChange then onChange(c) end
	end

	local dragSV, dragHue = false, false
	local function setSV(x, y)
		local relX = math.clamp((x - sv.AbsolutePosition.X) / math.max(sv.AbsoluteSize.X, 1), 0, 1)
		local relY = math.clamp((y - sv.AbsolutePosition.Y) / math.max(sv.AbsoluteSize.Y, 1), 0, 1)
		s = relX
		v = 1 - relY
		svKnob.Position = UDim2.fromScale(s, 1 - v)
		emit()
	end
	local function setHue(y)
		local relY = math.clamp((y - hueBar.AbsolutePosition.Y) / math.max(hueBar.AbsoluteSize.Y, 1), 0, 1)
		h = relY
		hueKnob.Position = UDim2.fromScale(0.5, h)
		emit()
	end

	sv.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then
			dragSV = true
			setSV(input.Position.X, input.Position.Y)
		end
	end)
	hueBar.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then
			dragHue = true
			setHue(input.Position.Y)
		end
	end)
	connect(UIS.InputChanged, function(input)
		if input.UserInputType ~= Enum.UserInputType.MouseMovement then return end
		if dragSV then setSV(input.Position.X, input.Position.Y) end
		if dragHue then setHue(input.Position.Y) end
	end)
	connect(UIS.InputEnded, function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then
			dragSV, dragHue = false, false
		end
	end)

	local apply = create("TextButton", {
		Parent = modal, Position = UDim2.fromOffset(12, 242),
		Size = UDim2.new(1, -24, 0, 24), BackgroundColor3 = Theme.Section,
		Font = Enum.Font.Code, Text = "Apply / Close", TextSize = 12,
		TextColor3 = Theme.Text, AutoButtonColor = false, BorderSizePixel = 0, ZIndex = 101,
	})
	create("UIStroke", {Parent = apply, Color = Theme.Border, Thickness = 1})
	apply.MouseButton1Click:Connect(function()
		emit()
		modal:Destroy()
		activePicker = nil
	end)
end

local function colorButton(page, text, getColor, setColor)
	local row = create("Frame", {
		Parent = page, Size = UDim2.new(1, 0, 0, 24), BackgroundTransparency = 1,
	})
	create("TextLabel", {
		Parent = row, BackgroundTransparency = 1, Size = UDim2.new(1, -40, 1, 0),
		Font = Enum.Font.Code, Text = text, TextSize = 12,
		TextColor3 = Theme.Text, TextXAlignment = Enum.TextXAlignment.Left,
	})
	local swatch = create("TextButton", {
		Parent = row, AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, 0, 0.5, 0),
		Size = UDim2.fromOffset(28, 16), BackgroundColor3 = getColor(),
		Text = "", AutoButtonColor = false, BorderSizePixel = 0,
	})
	create("UIStroke", {Parent = swatch, Color = Theme.Border, Thickness = 1})
	swatch.MouseButton1Click:Connect(function()
		openColorPicker(text, getColor(), function(c)
			setColor(c)
			swatch.BackgroundColor3 = c
		end)
	end)
	return swatch
end

----------------------------------------------------------------
-- Pages
----------------------------------------------------------------
local CombatPage   = addTab("Combat")
local VisualsPage  = addTab("Visuals")
local MovementPage = addTab("Move")
local WorldPage    = addTab("World")
local PlayersPage  = addTab("Players")
local MiscPage     = addTab("Misc")
local SettingsPage = addTab("Settings")

section(CombatPage, "Aimbot")
toggle(CombatPage, "Aimbot (Hold RMB)", "Aimbot")
toggle(CombatPage, "Silent Aim", "SilentAim", function(v)
	notify(v and "Silent Aim on (Prison Life castRay + mouse.Hit)" or "Silent Aim off")
end)
toggle(CombatPage, "Sticky Aim", "StickyAim")
toggle(CombatPage, "Show FOV", "ShowFOV", function(v) FOVCircle.Visible = v end)
slider(CombatPage, "FOV Size", "FOV", 40, 400, 5)
slider(CombatPage, "Smoothness", "Smooth", 1, 100, 1)
slider(CombatPage, "Prediction", "Prediction", 0, 0.30, 0.01)
cycle(CombatPage, "Aim Part", function() return S.AimPart end, function()
	aimIndex = aimIndex % #AimParts + 1
	S.AimPart = AimParts[aimIndex]
end)
section(CombatPage, "Checks")
toggle(CombatPage, "Team Check", "AimTeamCheck")
toggle(CombatPage, "Wall Check", "WallCheck")

section(VisualsPage, "ESP")
toggle(VisualsPage, "Master ESP", "ESP")
toggle(VisualsPage, "Box", "ESPBox")
toggle(VisualsPage, "Name", "ESPName")
toggle(VisualsPage, "Health Bar", "ESPHealth")
toggle(VisualsPage, "Distance", "ESPDistance")
toggle(VisualsPage, "Skeleton", "ESPSkeleton")
toggle(VisualsPage, "Chams", "ESPChams")
toggle(VisualsPage, "Tracers", "ESPTracers")
toggle(VisualsPage, "Rainbow", "ESPRainbow")
section(VisualsPage, "Filters")
toggle(VisualsPage, "Team Check", "ESPTeamCheck")
slider(VisualsPage, "Max Distance", "ESPMaxDist", 100, 3000, 50)
section(VisualsPage, "Crosshair")
toggle(VisualsPage, "Custom Crosshair", "Crosshair")
toggle(VisualsPage, "Hide Roblox Cursor", "HideCursor")
toggle(VisualsPage, "Center Dot", "CrossDot")
slider(VisualsPage, "Cross Size", "CrossSize", 2, 30, 1)
slider(VisualsPage, "Cross Gap", "CrossGap", 0, 20, 1)
slider(VisualsPage, "Cross Thickness", "CrossThick", 1, 5, 1)
colorButton(VisualsPage, "Crosshair Color", function()
	return Color3.fromRGB(S.CrossR, S.CrossG, S.CrossB)
end, function(c)
	S.CrossR = math.floor(c.R * 255 + 0.5)
	S.CrossG = math.floor(c.G * 255 + 0.5)
	S.CrossB = math.floor(c.B * 255 + 0.5)
end)

section(MovementPage, "Flight")
toggle(MovementPage, "Fly", "Fly")
slider(MovementPage, "Fly Speed", "FlySpeed", 20, 250, 5)
section(MovementPage, "Fling & Spin")
toggle(MovementPage, "Fling", "Fling")
toggle(MovementPage, "Spinbot", "Spinbot")
slider(MovementPage, "Spin Speed", "SpinSpeed", 1, 10, 1)
section(MovementPage, "Character")
toggle(MovementPage, "SpeedHack", "Speed")
slider(MovementPage, "Speed Value", "SpeedValue", 16, 150, 1)
toggle(MovementPage, "JumpPower", "Jump")
slider(MovementPage, "Jump Power", "JumpPower", 50, 250, 5)
toggle(MovementPage, "Infinite Jump", "InfJump")
toggle(MovementPage, "Bunny Hop", "BunnyHop")
toggle(MovementPage, "Noclip", "Noclip")
toggle(MovementPage, "Click TP (Ctrl+Click)", "ClickTP")

section(WorldPage, "Lighting")
toggle(WorldPage, "Fullbright", "Fullbright")
toggle(WorldPage, "No Fog", "NoFog")
toggle(WorldPage, "No Shadows", "NoShadows")
toggle(WorldPage, "Custom Time", "CustomTime")
slider(WorldPage, "Time of Day", "Time", 0, 24, 0.5)
section(WorldPage, "Ambient")
toggle(WorldPage, "Custom Ambient", "CustomAmbient")
slider(WorldPage, "Ambient R", "AmbientR", 0, 255, 5)
slider(WorldPage, "Ambient G", "AmbientG", 0, 255, 5)
slider(WorldPage, "Ambient B", "AmbientB", 0, 255, 5)
slider(WorldPage, "Outdoor R", "OutdoorAmbientR", 0, 255, 5)
slider(WorldPage, "Outdoor G", "OutdoorAmbientG", 0, 255, 5)
slider(WorldPage, "Outdoor B", "OutdoorAmbientB", 0, 255, 5)
slider(WorldPage, "Brightness", "Brightness", 0, 10, 0.1)
section(WorldPage, "Camera")
toggle(WorldPage, "FOV Changer", "FOVChanger")
slider(WorldPage, "Camera FOV", "CamFOV", 50, 120, 1)
toggle(WorldPage, "Freecam", "Freecam")
slider(WorldPage, "Freecam Speed", "FreecamSpeed", 10, 200, 5)
toggle(WorldPage, "Low Graphics", "LowGraphics", function(on)
	if on then
		pcall(function()
			settings().Rendering.QualityLevel = Enum.QualityLevel.Level01
			Lighting.GlobalShadows = false
			for _, v in ipairs(workspace:GetDescendants()) do
				if v:IsA("BasePart") then
					v.Material = Enum.Material.Plastic
					v.Reflectance = 0
				elseif v:IsA("Decal") or v:IsA("Texture") then
					v.Transparency = 1
				elseif v:IsA("ParticleEmitter") or v:IsA("Trail") or v:IsA("Beam") then
					v.Enabled = false
				end
			end
		end)
		notify("Low graphics applied (visual only)")
	end
end)
toggle(WorldPage, "XRay (world transparent)", "XRay")
toggle(WorldPage, "Third Person", "ThirdPerson")
slider(WorldPage, "Third Person Dist", "ThirdPersonDist", 6, 30, 1)

----------------------------------------------------------------
-- Players tab
----------------------------------------------------------------
local selectedPlayer = nil
local playerListFrame

section(PlayersPage, "Player list")
create("TextLabel", {
	Parent = PlayersPage, BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 16),
	Font = Enum.Font.Code, TextSize = 11, TextColor3 = Theme.Muted,
	Text = "Click a name, then Spectate / TP / Copy",
	TextXAlignment = Enum.TextXAlignment.Left,
})
playerListFrame = create("Frame", {
	Parent = PlayersPage,
	Size = UDim2.new(1, 0, 0, 180),
	BackgroundColor3 = Theme.Section,
	BorderSizePixel = 0,
})
create("UIStroke", {Parent = playerListFrame, Color = Theme.Border, Thickness = 1})
local playerScroll = create("ScrollingFrame", {
	Parent = playerListFrame,
	Size = UDim2.fromScale(1, 1),
	BackgroundTransparency = 1,
	BorderSizePixel = 0,
	ScrollBarThickness = 2,
	ScrollBarImageColor3 = Theme.Accent,
	AutomaticCanvasSize = Enum.AutomaticSize.Y,
	CanvasSize = UDim2.new(),
})
create("UIListLayout", {Parent = playerScroll, Padding = UDim.new(0, 2), SortOrder = Enum.SortOrder.Name})

local function playerLabel(plr, index)
	if S.StreamerMode then
		return "  Player" .. tostring(index or 1)
	end
	return "  " .. plr.DisplayName .. " (@" .. plr.Name .. ")"
end

local function safeName(plr)
	if S.StreamerMode then return "Player" end
	return plr and plr.DisplayName or "Player"
end

local function refreshPlayerList()
	for _, child in ipairs(playerScroll:GetChildren()) do
		if child:IsA("TextButton") then child:Destroy() end
	end
	local idx = 0
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr == LP then continue end
		idx += 1
		local thisIndex = idx
		local btn = create("TextButton", {
			Parent = playerScroll,
			Size = UDim2.new(1, -6, 0, 20),
			BackgroundColor3 = (selectedPlayer == plr) and Theme.Accent or Theme.Panel,
			BorderSizePixel = 0,
			Font = Enum.Font.Code,
			TextSize = 12,
			TextColor3 = Theme.Text,
			TextXAlignment = Enum.TextXAlignment.Left,
			Text = playerLabel(plr, thisIndex),
			AutoButtonColor = false,
		})
		btn.MouseButton1Click:Connect(function()
			selectedPlayer = plr
			refreshPlayerList()
			notify("Selected " .. safeName(plr))
		end)
	end
end

button(PlayersPage, "Refresh list", refreshPlayerList)
button(PlayersPage, "Spectate selected", function()
	if not selectedPlayer or not selectedPlayer.Parent then
		notify("No player selected")
		return
	end
	local _, hum = getChar(selectedPlayer)
	if hum then
		Camera.CameraSubject = hum
		notify("Spectating " .. safeName(selectedPlayer))
	else
		notify("Player has no character")
	end
end)
button(PlayersPage, "Unspectate (self)", function()
	local _, hum = getChar(LP)
	if hum then Camera.CameraSubject = hum end
	notify("Camera back to self")
end)
button(PlayersPage, "TP to selected", function()
	if not selectedPlayer then notify("No player selected") return end
	local _, _, myRoot = getChar(LP)
	local _, _, theirRoot = getChar(selectedPlayer)
	if myRoot and theirRoot then
		myRoot.CFrame = theirRoot.CFrame + Vector3.new(0, 3, 0)
		notify("TPed to " .. safeName(selectedPlayer))
	else
		notify("Missing character")
	end
end)
button(PlayersPage, "Copy username", function()
	if not selectedPlayer then notify("No player selected") return end
	if S.StreamerMode then
		notify("Blocked in streamer mode")
		return
	end
	if setclipboard then
		setclipboard(selectedPlayer.Name)
		notify("Copied @" .. selectedPlayer.Name)
	end
end)
button(PlayersPage, "Copy UserId", function()
	if not selectedPlayer then notify("No player selected") return end
	if S.StreamerMode then
		notify("Blocked in streamer mode")
		return
	end
	if setclipboard then
		setclipboard(tostring(selectedPlayer.UserId))
		notify("Copied UserId")
	end
end)
refreshPlayerList()
Players.PlayerAdded:Connect(function() task.defer(refreshPlayerList) end)
Players.PlayerRemoving:Connect(function(plr)
	if selectedPlayer == plr then selectedPlayer = nil end
	task.defer(refreshPlayerList)
end)

section(MiscPage, "Server")
button(MiscPage, "Rejoin", function()
	pcall(function() TeleportService:Teleport(game.PlaceId, LP) end)
end)
button(MiscPage, "Server Hop", function()
	pcall(function()
		local url = "https://games.roblox.com/v1/games/" .. game.PlaceId .. "/servers/Public?sortOrder=Asc&limit=100"
		local body = game:HttpGet(url)
		local data = HttpService:JSONDecode(body)
		for _, srv in ipairs(data.data or {}) do
			if srv.id ~= game.JobId and srv.playing < srv.maxPlayers then
				TeleportService:TeleportToPlaceInstance(game.PlaceId, srv.id, LP)
				return
			end
		end
		notify("No open server found")
	end)
end)
toggle(MiscPage, "Auto Rejoin on Kick", "AutoRejoin")
button(MiscPage, "Reset Character", function()
	local _, h = getChar(LP)
	if h then h.Health = 0 end
end)
button(MiscPage, "Copy PlaceId", function()
	if setclipboard then setclipboard(tostring(game.PlaceId)) notify("PlaceId copied") end
end)
button(MiscPage, "Copy JobId", function()
	if setclipboard then setclipboard(tostring(game.JobId)) notify("JobId copied") end
end)
section(MiscPage, "Loaders")
button(MiscPage, "Load Infinite Yield", function()
	pcall(function()
		loadstring(game:HttpGet("https://raw.githubusercontent.com/EdgeIY/infiniteyield/master/source"))()
	end)
end)
button(MiscPage, "Load Dex", function()
	pcall(function()
		loadstring(game:HttpGet("https://raw.githubusercontent.com/infyiff/backup/main/dex.lua"))()
	end)
end)
section(MiscPage, "Silent Aim notes")
create("TextLabel", {
	Parent = MiscPage, BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 56),
	Font = Enum.Font.Code, TextSize = 11, TextColor3 = Theme.Muted,
	TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top,
	TextWrapped = true,
	Text = "Prison Life: hooks castRay via filtergc/hookfunction. Also hooks Mouse.Hit. Needs an executor with filtergc + hookfunction. Fails on Arsenal.",
})

section(SettingsPage, "Main")
local menuKeyLabel = create("TextLabel", {
	Parent = SettingsPage, BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 18),
	Font = Enum.Font.Code, Text = "Menu key: " .. CFG.ToggleKey.Name, TextSize = 12,
	TextColor3 = Theme.Text, TextXAlignment = Enum.TextXAlignment.Left,
})
local listeningMenu = false
button(SettingsPage, "Rebind menu key", function()
	listeningMenu = true
	menuKeyLabel.Text = "Menu key: press any key..."
	notify("Press a key to rebind menu")
end)
button(SettingsPage, "Panic (hide UI + visuals)", function()
	Window.Visible = false
	S.ESP = false
	S.ShowFOV = false
	S.Crosshair = false
	S.Watermark = false
	Watermark.Visible = false
	FOVCircle.Visible = false
	for k, ui in pairs(bindUIs) do
		if k == "ESP" or k == "ShowFOV" or k == "Crosshair" or k == "Watermark" then
			ui.box.BackgroundColor3 = Theme.ToggleOff
		end
	end
	notify("Panic mode")
end)
toggle(SettingsPage, "Show Info Bar", "ShowInfo", function(v) InfoBar.Visible = v end)
toggle(SettingsPage, "Watermark", "Watermark", function(v) Watermark.Visible = v end)
toggle(SettingsPage, "Anti-AFK", "AntiAFK")
toggle(SettingsPage, "On-screen notifications", "NotifyOn")
toggle(SettingsPage, "Streamer mode (hide all names)", "StreamerMode", function(v)
	refreshPlayerList()
	pcall(function()
		local StarterGui = game:GetService("StarterGui")
		StarterGui:SetCoreGuiEnabled(Enum.CoreGuiType.PlayerList, not v)
	end)
	notify(v and "Streamer mode on — names hidden" or "Streamer mode off")
end)
slider(SettingsPage, "UI Scale", "UIScale", 70, 130, 5)
section(SettingsPage, "Config")
button(SettingsPage, "Save Config", function()
	if writefile then
		writefile(CFG.ConfigFile, HttpService:JSONEncode({Settings = S, Binds = Binds}))
		notify("Config saved")
	end
end)
button(SettingsPage, "Load Config", function()
	if isfile and isfile(CFG.ConfigFile) then
		local ok, data = pcall(function() return HttpService:JSONDecode(readfile(CFG.ConfigFile)) end)
		if ok and type(data) == "table" then
			local settings = data.Settings or data
			for k, v in pairs(settings) do
				if S[k] ~= nil and type(v) == type(S[k]) then S[k] = v end
			end
			if type(data.Binds) == "table" then
				for k, v in pairs(data.Binds) do
					if bindUIs[k] and type(v) == "string" then
						Binds[k] = v
						bindUIs[k].btn.Text = v
					end
				end
			end
			for k, ui in pairs(bindUIs) do
				ui.box.BackgroundColor3 = S[k] and Theme.ToggleOn or Theme.ToggleOff
			end
			notify("Config loaded")
		end
	end
end)
section(SettingsPage, "Credits")
create("TextLabel", {
	Parent = SettingsPage, BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 18),
	Font = Enum.Font.Code, Text = "Made by Yateo", TextSize = 12,
	TextColor3 = Theme.Accent, TextXAlignment = Enum.TextXAlignment.Left,
})
create("TextLabel", {
	Parent = SettingsPage, BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 18),
	Font = Enum.Font.Code, Text = "Promethium", TextSize = 12,
	TextColor3 = Theme.Accent, TextXAlignment = Enum.TextXAlignment.Left,
})

----------------------------------------------------------------
-- World
----------------------------------------------------------------
local orig = {
	Brightness = Lighting.Brightness,
	ClockTime = Lighting.ClockTime,
	FogEnd = Lighting.FogEnd,
	GlobalShadows = Lighting.GlobalShadows,
	Ambient = Lighting.Ambient,
	OutdoorAmbient = Lighting.OutdoorAmbient,
	FOV = Camera.FieldOfView,
}

local function applyWorld()
	Lighting.Brightness = orig.Brightness
	Lighting.ClockTime = orig.ClockTime
	Lighting.FogEnd = orig.FogEnd
	Lighting.GlobalShadows = orig.GlobalShadows
	Lighting.Ambient = orig.Ambient
	Lighting.OutdoorAmbient = orig.OutdoorAmbient

	if S.Fullbright then
		Lighting.Brightness = 2
		Lighting.GlobalShadows = false
		Lighting.Ambient = Color3.fromRGB(180, 180, 180)
		Lighting.OutdoorAmbient = Color3.fromRGB(180, 180, 180)
		Lighting.ClockTime = 14
	end
	if S.NoFog then Lighting.FogEnd = 1e6 end
	if S.NoShadows then Lighting.GlobalShadows = false end
	if S.CustomTime then Lighting.ClockTime = S.Time end
	if S.CustomAmbient then
		Lighting.Ambient = Color3.fromRGB(S.AmbientR, S.AmbientG, S.AmbientB)
		Lighting.OutdoorAmbient = Color3.fromRGB(S.OutdoorAmbientR, S.OutdoorAmbientG, S.OutdoorAmbientB)
		Lighting.Brightness = S.Brightness
	end
end

----------------------------------------------------------------
-- Movement
----------------------------------------------------------------
local flyBV, flyBG
local function stopFly()
	if flyBV then flyBV:Destroy() flyBV = nil end
	if flyBG then flyBG:Destroy() flyBG = nil end
	local _, h = getChar(LP)
	if h then h.PlatformStand = false end
end
local function startFly()
	local _, h, r = getChar(LP)
	if not r then return end
	stopFly()
	flyBV = Instance.new("BodyVelocity")
	flyBV.MaxForce = Vector3.one * 9e9
	flyBV.Parent = r
	flyBG = Instance.new("BodyGyro")
	flyBG.MaxTorque = Vector3.one * 9e9
	flyBG.P = 3e4
	flyBG.Parent = r
	h.PlatformStand = true
end

local spinConnection
local function stopSpin()
	if spinConnection then spinConnection:Disconnect() spinConnection = nil end
	local _, hum = getChar(LP)
	if hum then hum.AutoRotate = true end
end
local function startSpin()
	stopSpin()
	local _, hum, root = getChar(LP)
	if not root or not hum then return end
	hum.AutoRotate = false
	spinConnection = RunService.Heartbeat:Connect(function(dt)
		if not S.Spinbot then return end
		local _, _, r = getChar(LP)
		if r then
			r.CFrame = r.CFrame * CFrame.Angles(0, math.rad(S.SpinSpeed * 12) * dt * 60, 0)
		end
	end)
end

local flingConns = {}
local function stopFling()
	for _, c in pairs(flingConns) do c:Disconnect() end
	table.clear(flingConns)
end
local function startFling()
	stopFling()
	local char = LP.Character
	if not char then return end
	local root = char:FindFirstChild("HumanoidRootPart")
	if not root then return end
	local function onTouched(hit)
		if not S.Fling then return end
		local targetChar = hit:FindFirstAncestorOfClass("Model")
		if not targetChar or targetChar == char then return end
		if not Players:GetPlayerFromCharacter(targetChar) then return end
		local targetRoot = targetChar:FindFirstChild("HumanoidRootPart")
		local targetHum = targetChar:FindFirstChildOfClass("Humanoid")
		if not targetRoot or not targetHum or targetHum.Health <= 0 then return end
		local dir = (targetRoot.Position - root.Position)
		if dir.Magnitude < 0.1 then return end
		dir = dir.Unit
		local bv = Instance.new("BodyVelocity")
		bv.MaxForce = Vector3.one * math.huge
		bv.Velocity = dir * 220 + Vector3.new(0, 120, 0)
		bv.Parent = targetRoot
		Debris:AddItem(bv, 0.3)
		local bav = Instance.new("BodyAngularVelocity")
		bav.MaxTorque = Vector3.one * math.huge
		bav.AngularVelocity = Vector3.new(math.random(-40, 40), math.random(-40, 40), math.random(-40, 40)) * 30
		bav.Parent = targetRoot
		Debris:AddItem(bav, 0.3)
	end
	for _, part in ipairs(char:GetDescendants()) do
		if part:IsA("BasePart") then
			table.insert(flingConns, part.Touched:Connect(onTouched))
		end
	end
end

local fcBV, fcBG, fcHum
local function stopFreecam()
	if fcBV then fcBV:Destroy() fcBV = nil end
	if fcBG then fcBG:Destroy() fcBG = nil end
	if fcHum then fcHum.PlatformStand = false fcHum = nil end
	Camera.CameraType = Enum.CameraType.Custom
	local _, h = getChar(LP)
	if h then Camera.CameraSubject = h end
end
local function startFreecam()
	local _, h, r = getChar(LP)
	if not r then return end
	stopFreecam()
	fcHum = h
	Camera.CameraType = Enum.CameraType.Scriptable
	fcBV = Instance.new("BodyVelocity")
	fcBV.MaxForce = Vector3.one * 9e9
	fcBV.Parent = r
	fcBG = Instance.new("BodyGyro")
	fcBG.MaxTorque = Vector3.one * 9e9
	fcBG.P = 9e4
	fcBG.Parent = r
	if h then h.PlatformStand = true end
end

----------------------------------------------------------------
-- ESP + targeting
----------------------------------------------------------------
local ESPFolder = create("Folder", {Name = "PromethiumESP", Parent = Camera})
local espData = {}
local stickyTarget

local R15 = {
	{"Head","UpperTorso"},{"UpperTorso","LowerTorso"},
	{"UpperTorso","LeftUpperArm"},{"LeftUpperArm","LeftLowerArm"},{"LeftLowerArm","LeftHand"},
	{"UpperTorso","RightUpperArm"},{"RightUpperArm","RightLowerArm"},{"RightLowerArm","RightHand"},
	{"LowerTorso","LeftUpperLeg"},{"LeftUpperLeg","LeftLowerLeg"},{"LeftLowerLeg","LeftFoot"},
	{"LowerTorso","RightUpperLeg"},{"RightUpperLeg","RightLowerLeg"},{"RightLowerLeg","RightFoot"},
}
local R6 = {
	{"Head","Torso"},{"Torso","Left Arm"},{"Torso","Right Arm"},{"Torso","Left Leg"},{"Torso","Right Leg"},
}

local function removeESP(plr)
	local data = espData[plr]
	if not data then return end
	if data.highlight then data.highlight:Destroy() end
	if data.billboard then data.billboard:Destroy() end
	if data.box then for _, v in pairs(data.box) do pcall(function() v:Remove() end) end end
	if data.tracer then pcall(function() data.tracer:Remove() end) end
	for _, line in ipairs(data.lines or {}) do
		pcall(function()
			if line.Remove then line:Remove() else line:Destroy() end
		end)
	end
	espData[plr] = nil
end

local function ensureESP(plr)
	if espData[plr] then return espData[plr] end
	local data = {
		highlight = create("Highlight", {
			Parent = ESPFolder,
			DepthMode = Enum.HighlightDepthMode.AlwaysOnTop,
			FillTransparency = 0.6,
			OutlineTransparency = 0,
			Enabled = false,
		}),
		billboard = create("BillboardGui", {
			Parent = ESPFolder,
			Size = UDim2.fromOffset(120, 40),
			AlwaysOnTop = true,
			StudsOffset = Vector3.new(0, 3.2, 0),
		}),
		box = {},
		lines = {},
	}
	data.nameLabel = create("TextLabel", {
		Parent = data.billboard, BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 16),
		Font = Enum.Font.GothamBold, TextSize = 13, TextColor3 = Theme.Text, TextStrokeTransparency = 0.5,
	})
	data.distLabel = create("TextLabel", {
		Parent = data.billboard, BackgroundTransparency = 1, Position = UDim2.fromOffset(0, 15),
		Size = UDim2.new(1, 0, 0, 14), Font = Enum.Font.Gotham, TextSize = 11,
		TextColor3 = Theme.Muted, TextStrokeTransparency = 0.5,
	})
	data.healthBarBG = create("Frame", {
		Parent = data.billboard, Position = UDim2.fromOffset(10, 32), Size = UDim2.new(1, -20, 0, 4),
		BackgroundColor3 = Color3.fromRGB(40, 40, 40), BorderSizePixel = 0,
	})
	data.healthBar = create("Frame", {
		Parent = data.healthBarBG, Size = UDim2.fromScale(1, 1),
		BackgroundColor3 = Theme.Accent, BorderSizePixel = 0,
	})
	if hasDrawing and DrawingLib then
		for _, name in ipairs({"tl", "tr", "bl", "br"}) do
			local line = DrawingLib.new("Line")
			line.Visible = false
			line.Color = Theme.Accent
			line.Thickness = 1.5
			data.box[name] = line
		end
		data.tracer = DrawingLib.new("Line")
		data.tracer.Thickness = 1
		data.tracer.Color = Theme.Accent
		data.tracer.Visible = false
	end
	espData[plr] = data
	return data
end

local rayParams = RaycastParams.new()
rayParams.FilterType = Enum.RaycastFilterType.Exclude

local function canSee(part, char)
	rayParams.FilterDescendantsInstances = {LP.Character, char}
	return workspace:Raycast(Camera.CFrame.Position, part.Position - Camera.CFrame.Position, rayParams) == nil
end

local function aimPartOf(char)
	if S.AimPart == "Torso" then
		return char:FindFirstChild("UpperTorso") or char:FindFirstChild("Torso") or char:FindFirstChild("HumanoidRootPart")
	elseif S.AimPart == "Closest" then
		local mousePos = UIS:GetMouseLocation()
		local best, bestD
		for _, name in ipairs({"Head", "UpperTorso", "Torso", "HumanoidRootPart"}) do
			local p = char:FindFirstChild(name)
			if p then
				local pos, on = Camera:WorldToViewportPoint(p.Position)
				if on then
					local d = (Vector2.new(pos.X, pos.Y) - mousePos).Magnitude
					if not bestD or d < bestD then best, bestD = p, d end
				end
			end
		end
		return best or char:FindFirstChild("Head")
	end
	return char:FindFirstChild("Head") or char:FindFirstChild("HumanoidRootPart")
end

local function getTarget()
	if S.StickyAim and stickyTarget and stickyTarget.Parent then
		local model = stickyTarget:FindFirstAncestorOfClass("Model")
		local plr = model and Players:GetPlayerFromCharacter(model)
		if plr and getChar(plr) then return stickyTarget end
		stickyTarget = nil
	end
	local mousePos = UIS:GetMouseLocation()
	local best, bestDist
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr == LP then continue end
		if S.AimTeamCheck and isTeam(plr) then continue end
		local char = getChar(plr)
		if not char then continue end
		local part = aimPartOf(char)
		if not part then continue end
		local pos, onScreen = Camera:WorldToViewportPoint(part.Position)
		if not onScreen then continue end
		local dist = (Vector2.new(pos.X, pos.Y) - mousePos).Magnitude
		if dist < S.FOV and (not bestDist or dist < bestDist) and (not S.WallCheck or canSee(part, char)) then
			best = part
			bestDist = dist
		end
	end
	if S.StickyAim then stickyTarget = best end
	return best
end

-- Silent Aim A: Mouse.Hit / Mouse.Target (toolbox / some older guns)
pcall(function()
	if not (getrawmetatable and setreadonly and newcclosure) then return end
	local mt = getrawmetatable(game)
	local oldIndex = mt.__index
	setreadonly(mt, false)
	mt.__index = newcclosure(function(self, key)
		if S.SilentAim and self == Mouse and (key == "Hit" or key == "Target") then
			local target = getTarget()
			if target then
				if key == "Target" then return target end
				if key == "Hit" then
					local pos = target.Position + (target.AssemblyLinearVelocity * S.Prediction)
					return CFrame.new(pos)
				end
			end
		end
		return oldIndex(self, key)
	end)
	setreadonly(mt, true)
end)

-- Silent Aim B: Prison Life castRay (open-source filtergc + hookfunction method)
pcall(function()
	if not (filtergc and hookfunction) then
		notify("filtergc/hookfunction missing — Prison Life castRay silent aim disabled")
		return
	end

	local function wrapNoUpvalues(fn)
		return function(...)
			return fn(...)
		end
	end
	if LPH_NO_UPVALUES then
		wrapNoUpvalues = LPH_NO_UPVALUES
	end

	local castRay = filtergc("function", {Name = "castRay"}, true)
	if type(castRay) ~= "function" then
		-- Some executors return a table of matches
		if type(castRay) == "table" then
			for _, v in pairs(castRay) do
				if type(v) == "function" then
					castRay = v
					break
				end
			end
		end
	end
	if type(castRay) ~= "function" then
		notify("castRay not found — rejoin Prison Life and try again")
		return
	end

	local oldCast
	oldCast = hookfunction(castRay, wrapNoUpvalues(function(...)
		if not S.SilentAim then
			return oldCast(...)
		end
		local partName = S.AimPart
		if partName == "Closest" then partName = "Head" end
		if partName == "Torso" then partName = "Torso" end

		local target = getTarget()
		if target and target.Parent then
			local hitPart = target
			if partName == "Head" and target.Parent:FindFirstChild("Head") then
				hitPart = target.Parent.Head
			elseif partName == "Torso" then
				hitPart = target.Parent:FindFirstChild("Torso")
					or target.Parent:FindFirstChild("UpperTorso")
					or target
			end
			local pos = hitPart.Position
			if S.Prediction > 0 and hitPart.AssemblyLinearVelocity then
				pos = pos + hitPart.AssemblyLinearVelocity * S.Prediction
			end
			return hitPart, pos
		end
		return oldCast(...)
	end))
	notify("Prison Life castRay silent aim hooked")
end)

local hue = 0
local function accentNow()
	if S.ESPRainbow then
		return Color3.fromHSV(hue % 1, 1, 1)
	end
	return Theme.Accent
end

----------------------------------------------------------------
-- Loops
----------------------------------------------------------------
local fps, frames, last = 0, 0, tick()

connect(RunService.RenderStepped, function(dt)
	frames += 1
	hue += dt * 0.25
	if tick() - last >= 1 then
		fps = frames
		frames = 0
		last = tick()
		WatermarkText.Text = string.format("Promethium | %d FPS", fps)
	end
	UIScaleObj.Scale = S.UIScale / 100

	if S.FOVChanger then Camera.FieldOfView = S.CamFOV else Camera.FieldOfView = orig.FOV end

	-- Custom crosshair + hide default cursor
	if S.Crosshair and S.HideCursor then
		UIS.MouseIconEnabled = false
	else
		UIS.MouseIconEnabled = true
	end
	if Cross[1] then
		local m = UIS:GetMouseLocation()
		local size = S.CrossSize
		local gap = S.CrossGap
		local thick = S.CrossThick
		local ccol = Color3.fromRGB(S.CrossR, S.CrossG, S.CrossB)
		-- left, right, up, down
		Cross[1].From = Vector2.new(m.X - gap - size, m.Y)
		Cross[1].To   = Vector2.new(m.X - gap, m.Y)
		Cross[2].From = Vector2.new(m.X + gap, m.Y)
		Cross[2].To   = Vector2.new(m.X + gap + size, m.Y)
		Cross[3].From = Vector2.new(m.X, m.Y - gap - size)
		Cross[3].To   = Vector2.new(m.X, m.Y - gap)
		Cross[4].From = Vector2.new(m.X, m.Y + gap)
		Cross[4].To   = Vector2.new(m.X, m.Y + gap + size)
		for i = 1, 4 do
			Cross[i].Color = ccol
			Cross[i].Thickness = thick
			Cross[i].Visible = S.Crosshair
		end
		if Cross.dot then
			Cross.dot.Position = Vector2.new(m.X, m.Y)
			Cross.dot.Color = ccol
			Cross.dot.Radius = math.max(thick, 1.5)
			Cross.dot.Visible = S.Crosshair and S.CrossDot
		end
	end

	local myRoot = select(3, getChar(LP))
	local col = accentNow()

	for _, plr in ipairs(Players:GetPlayers()) do
		if plr == LP then continue end
		local char, hum, root = getChar(plr)
		local data = espData[plr]
		local show = S.ESP and char ~= nil
		if show and S.ESPTeamCheck and isTeam(plr) then show = false end
		if show and myRoot and (root.Position - myRoot.Position).Magnitude > S.ESPMaxDist then show = false end

		if not show then
			if data then
				data.highlight.Enabled = false
				data.billboard.Enabled = false
				if data.box then for _, l in pairs(data.box) do pcall(function() l.Visible = false end) end end
				if data.tracer then data.tracer.Visible = false end
				for _, l in ipairs(data.lines or {}) do l.Visible = false end
			end
			continue
		end

		data = ensureESP(plr)
		data.highlight.Adornee = char
		data.highlight.Enabled = S.ESPChams
		data.highlight.FillColor = col
		data.highlight.OutlineColor = Color3.new(1, 1, 1)

		if S.ESPBox and data.box.tl then
			local cf = root.CFrame
			local size = char:GetExtentsSize() * 0.9
			local corners = {
				(cf * CFrame.new(-size.X/2,  size.Y/2, -size.Z/2)).Position,
				(cf * CFrame.new( size.X/2,  size.Y/2, -size.Z/2)).Position,
				(cf * CFrame.new(-size.X/2, -size.Y/2, -size.Z/2)).Position,
				(cf * CFrame.new( size.X/2, -size.Y/2, -size.Z/2)).Position,
				(cf * CFrame.new(-size.X/2,  size.Y/2,  size.Z/2)).Position,
				(cf * CFrame.new( size.X/2,  size.Y/2,  size.Z/2)).Position,
				(cf * CFrame.new(-size.X/2, -size.Y/2,  size.Z/2)).Position,
				(cf * CFrame.new( size.X/2, -size.Y/2,  size.Z/2)).Position,
			}
			local minX, minY, maxX, maxY = math.huge, math.huge, -math.huge, -math.huge
			local onScreen = false
			for _, cpos in ipairs(corners) do
				local pos, vis = Camera:WorldToViewportPoint(cpos)
				if vis and pos.Z > 0 then
					onScreen = true
					minX, minY = math.min(minX, pos.X), math.min(minY, pos.Y)
					maxX, maxY = math.max(maxX, pos.X), math.max(maxY, pos.Y)
				end
			end
			if onScreen then
				data.box.tl.From, data.box.tl.To = Vector2.new(minX, minY), Vector2.new(maxX, minY)
				data.box.tr.From, data.box.tr.To = Vector2.new(maxX, minY), Vector2.new(maxX, maxY)
				data.box.bl.From, data.box.bl.To = Vector2.new(minX, maxY), Vector2.new(maxX, maxY)
				data.box.br.From, data.box.br.To = Vector2.new(minX, minY), Vector2.new(minX, maxY)
				for _, l in pairs(data.box) do l.Visible = true l.Color = col end
			else
				for _, l in pairs(data.box) do l.Visible = false end
			end
		elseif data.box then
			for _, l in pairs(data.box) do pcall(function() l.Visible = false end) end
		end

		if data.tracer then
			if S.ESPTracers then
				local pos, vis = Camera:WorldToViewportPoint(root.Position)
				if vis then
					local vp = Camera.ViewportSize
					data.tracer.From = Vector2.new(vp.X / 2, vp.Y)
					data.tracer.To = Vector2.new(pos.X, pos.Y)
					data.tracer.Color = col
					data.tracer.Visible = true
				else
					data.tracer.Visible = false
				end
			else
				data.tracer.Visible = false
			end
		end

		data.billboard.Adornee = root
		data.billboard.Enabled = S.ESPName or S.ESPDistance or S.ESPHealth
		if S.StreamerMode then
			data.nameLabel.Text = "Player"
		else
			data.nameLabel.Text = plr.DisplayName
		end
		data.nameLabel.Visible = S.ESPName
		if S.ESPDistance and myRoot then
			data.distLabel.Text = math.floor((root.Position - myRoot.Position).Magnitude) .. "m"
			data.distLabel.Visible = true
		else
			data.distLabel.Visible = false
		end
		if S.ESPHealth then
			local pct = math.clamp(hum.Health / math.max(hum.MaxHealth, 1), 0, 1)
			data.healthBar.Size = UDim2.fromScale(pct, 1)
			data.healthBar.BackgroundColor3 = Color3.fromRGB(255 * (1 - pct), 255 * pct, 60)
			data.healthBarBG.Visible = true
		else
			data.healthBarBG.Visible = false
		end

		if S.ESPSkeleton then
			local bones = (hum.RigType == Enum.HumanoidRigType.R15) and R15 or R6
			if data.lastChar ~= char or #data.lines ~= #bones then
				for _, l in ipairs(data.lines) do
					pcall(function()
						if l.Remove then l:Remove() else l:Destroy() end
					end)
				end
				table.clear(data.lines)
				data.lastChar = char
				data.bonePairs = bones
				for _ = 1, #bones do
					if hasDrawing and DrawingLib then
						local line = DrawingLib.new("Line")
						line.Thickness = 1.5
						line.Color = col
						line.Visible = false
						table.insert(data.lines, line)
					else
						local line = create("LineHandleAdornment", {
							Parent = ESPFolder, AlwaysOnTop = true, Thickness = 2,
							Color3 = Color3.new(1, 1, 1), Visible = false, ZIndex = 10,
						})
						table.insert(data.lines, line)
					end
				end
			end
			for i, pair in ipairs(bones) do
				local line = data.lines[i]
				local a = char:FindFirstChild(pair[1])
				local b = char:FindFirstChild(pair[2])
				if line and a and b and a:IsA("BasePart") and b:IsA("BasePart") then
					if hasDrawing and DrawingLib and line.From ~= nil then
						local p1, v1 = Camera:WorldToViewportPoint(a.Position)
						local p2, v2 = Camera:WorldToViewportPoint(b.Position)
						if v1 and v2 and p1.Z > 0 and p2.Z > 0 then
							line.From = Vector2.new(p1.X, p1.Y)
							line.To = Vector2.new(p2.X, p2.Y)
							line.Color = col
							line.Thickness = 1.5
							line.Visible = true
						else
							line.Visible = false
						end
					else
						local mid = (a.Position + b.Position) * 0.5
						local dist = (b.Position - a.Position).Magnitude
						if dist > 0.05 then
							line.Adornee = a
							line.Length = dist
							line.CFrame = CFrame.lookAt(Vector3.zero, a.CFrame:PointToObjectSpace(b.Position))
							line.Color3 = col
							line.Visible = true
						else
							line.Visible = false
						end
					end
				elseif line then
					line.Visible = false
				end
			end
		else
			for _, l in ipairs(data.lines) do
				pcall(function() l.Visible = false end)
			end
		end
	end
end)

RunService:BindToRenderStep("PromethiumAim", Enum.RenderPriority.Camera.Value + 1, function(dt)
	if S.ShowFOV then
		local m = UIS:GetMouseLocation()
		FOVCircle.Position = UDim2.fromOffset(m.X, m.Y)
		FOVCircle.Size = UDim2.fromOffset(S.FOV * 2, S.FOV * 2)
		FOVCircle.Visible = true
	else
		FOVCircle.Visible = false
	end
	if S.Aimbot and UIS:IsMouseButtonPressed(Enum.UserInputType.MouseButton2) then
		local target = getTarget()
		if target then
			local pred = target.Position + (target.AssemblyLinearVelocity * S.Prediction)
			local base = math.clamp(1.05 - S.Smooth / 100, 0.04, 1)
			local alpha = 1 - (1 - base) ^ (dt * 60)
			Camera.CFrame = Camera.CFrame:Lerp(CFrame.lookAt(Camera.CFrame.Position, pred), alpha)
		end
	end
end)

connect(RunService.Heartbeat, function()
	local char, hum, root = getChar(LP)
	if hum then
		if S.Speed then hum.WalkSpeed = S.SpeedValue end
		if S.Jump then
			hum.UseJumpPower = true
			hum.JumpPower = S.JumpPower
		end
		if S.BunnyHop then
			local state = hum:GetState()
			if state == Enum.HumanoidStateType.Running
				or state == Enum.HumanoidStateType.Landed
				or state == Enum.HumanoidStateType.RunningNoPhysics
				or hum.FloorMaterial ~= Enum.Material.Air then
				hum.Jump = true
				pcall(function()
					hum:ChangeState(Enum.HumanoidStateType.Jumping)
				end)
			end
		end
	end

	-- Streamer mode: hide default Roblox name tags over heads
	if S.StreamerMode then
		for _, plr in ipairs(Players:GetPlayers()) do
			local c = plr.Character
			if c then
				local h = c:FindFirstChildOfClass("Humanoid")
				if h then
					h.DisplayDistanceType = Enum.HumanoidDisplayDistanceType.None
					h.NameDisplayDistance = 0
					h.HealthDisplayDistance = 0
				end
				-- Hide common custom nametag billboards
				for _, gui in ipairs(c:GetDescendants()) do
					if gui:IsA("BillboardGui") or gui:IsA("SurfaceGui") then
						local n = string.lower(gui.Name)
						if string.find(n, "name") or string.find(n, "tag") or string.find(n, "rank") or string.find(n, "overhead") then
							gui.Enabled = false
						end
					end
				end
			end
		end
	end

	applyWorld()

	if S.Freecam then
		if not fcBV then startFreecam() end
		if fcBV and fcBG and root and not UIS:GetFocusedTextBox() then
			local cf = Camera.CFrame
			local dir = Vector3.zero
			if UIS:IsKeyDown(Enum.KeyCode.W) then dir += cf.LookVector end
			if UIS:IsKeyDown(Enum.KeyCode.S) then dir -= cf.LookVector end
			if UIS:IsKeyDown(Enum.KeyCode.A) then dir -= cf.RightVector end
			if UIS:IsKeyDown(Enum.KeyCode.D) then dir += cf.RightVector end
			if UIS:IsKeyDown(Enum.KeyCode.Space) then dir += Vector3.yAxis end
			if UIS:IsKeyDown(Enum.KeyCode.LeftControl) then dir -= Vector3.yAxis end
			fcBV.Velocity = dir.Magnitude > 0.1 and dir.Unit * S.FreecamSpeed or Vector3.zero
			fcBG.CFrame = cf
			Camera.CFrame = root.CFrame
		end
	elseif fcBV then
		stopFreecam()
	end

	if S.Fly and not S.Freecam then
		if root and (not flyBV or flyBV.Parent ~= root) then startFly() end
		if flyBV and flyBG and not UIS:GetFocusedTextBox() then
			local cf = Camera.CFrame
			local dir = Vector3.zero
			if UIS:IsKeyDown(Enum.KeyCode.W) then dir += cf.LookVector end
			if UIS:IsKeyDown(Enum.KeyCode.S) then dir -= cf.LookVector end
			if UIS:IsKeyDown(Enum.KeyCode.A) then dir -= cf.RightVector end
			if UIS:IsKeyDown(Enum.KeyCode.D) then dir += cf.RightVector end
			if UIS:IsKeyDown(Enum.KeyCode.Space) then dir += Vector3.yAxis end
			if UIS:IsKeyDown(Enum.KeyCode.LeftControl) then dir -= Vector3.yAxis end
			flyBV.Velocity = dir.Magnitude > 0.1 and dir.Unit * S.FlySpeed or Vector3.zero
			flyBG.CFrame = cf
		end
	elseif flyBV then
		stopFly()
	end

	if S.Spinbot then
		if not spinConnection then startSpin() end
	else
		stopSpin()
	end

	if S.Fling then
		if #flingConns == 0 then startFling() end
	else
		stopFling()
	end
end)

local xrayApplied = {}
connect(RunService.Stepped, function()
	if S.Noclip then
		local c = LP.Character
		if c then
			for _, p in ipairs(c:GetDescendants()) do
				if p:IsA("BasePart") then p.CanCollide = false end
			end
		end
	end
	if S.XRay then
		for _, v in ipairs(workspace:GetDescendants()) do
			if v:IsA("BasePart") and not v:IsDescendantOf(LP.Character) then
				if xrayApplied[v] == nil then
					xrayApplied[v] = v.LocalTransparencyModifier
				end
				v.LocalTransparencyModifier = 0.7
			end
		end
	elseif next(xrayApplied) then
		for part, old in pairs(xrayApplied) do
			if part and part.Parent then
				part.LocalTransparencyModifier = old or 0
			end
			xrayApplied[part] = nil
		end
	end
end)

-- Third person
connect(RunService.RenderStepped, function()
	if S.ThirdPerson and not S.Freecam then
		pcall(function()
			LP.CameraMode = Enum.CameraMode.Classic
			LP.CameraMaxZoomDistance = math.max(S.ThirdPersonDist, 0.5)
			LP.CameraMinZoomDistance = math.max(S.ThirdPersonDist * 0.8, 0.5)
			if Camera.CameraType ~= Enum.CameraType.Custom then
				Camera.CameraType = Enum.CameraType.Custom
			end
		end)
	end
end)

connect(UIS.JumpRequest, function()
	local _, h = getChar(LP)
	if not h then return end
	if S.InfJump or S.BunnyHop then
		h:ChangeState(Enum.HumanoidStateType.Jumping)
	end
end)

connect(LP.Idled, function()
	if S.AntiAFK then
		VirtualUser:CaptureController()
		VirtualUser:ClickButton2(Vector2.new())
	end
end)

pcall(function()
	game:GetService("GuiService").ErrorMessageChanged:Connect(function()
		if S.AutoRejoin then
			task.delay(2, function()
				pcall(function() TeleportService:Teleport(game.PlaceId, LP) end)
			end)
		end
	end)
end)

connect(Players.PlayerRemoving, removeESP)

local function unload()
	pcall(function() RunService:UnbindFromRenderStep("PromethiumAim") end)
	for _, c in ipairs(connections) do pcall(function() c:Disconnect() end) end
	for plr in pairs(espData) do removeESP(plr) end
	stopFly()
	stopFling()
	stopSpin()
	stopFreecam()
	pcall(function() ESPFolder:Destroy() end)
	if Cross[1] then
		pcall(function()
			for i = 1, 4 do if Cross[i] then Cross[i]:Remove() end end
			if Cross.dot then Cross.dot:Remove() end
		end)
	end
	UIS.MouseIconEnabled = true
	pcall(function()
		game:GetService("StarterGui"):SetCoreGuiEnabled(Enum.CoreGuiType.PlayerList, true)
	end)
	Lighting.Brightness = orig.Brightness
	Lighting.ClockTime = orig.ClockTime
	Lighting.FogEnd = orig.FogEnd
	Lighting.GlobalShadows = orig.GlobalShadows
	Lighting.Ambient = orig.Ambient
	Lighting.OutdoorAmbient = orig.OutdoorAmbient
	Camera.FieldOfView = orig.FOV
	local _, hum = getChar(LP)
	if hum then
		hum.WalkSpeed = 16
		hum.UseJumpPower = true
		hum.JumpPower = 50
		hum.AutoRotate = true
	end
	Screen:Destroy()
end

button(SettingsPage, "Unload Promethium", unload)

connect(UIS.InputBegan, function(input, gpe)
	if listeningMenu and input.KeyCode ~= Enum.KeyCode.Unknown then
		CFG.ToggleKey = input.KeyCode
		menuKeyLabel.Text = "Menu key: " .. input.KeyCode.Name
		listeningMenu = false
		notify("Menu key = " .. input.KeyCode.Name)
		return
	end
	if listening and input.KeyCode ~= Enum.KeyCode.Unknown then
		local ui = bindUIs[listening]
		if input.KeyCode == Enum.KeyCode.Backspace or input.KeyCode == Enum.KeyCode.Escape then
			Binds[listening] = nil
			if ui then ui.btn.Text = "..." end
			notify("Keybind cleared")
		else
			Binds[listening] = input.KeyCode.Name
			if ui then ui.btn.Text = input.KeyCode.Name end
			notify("Bound to " .. input.KeyCode.Name)
		end
		listening = nil
		return
	end
	if gpe then return end
	if input.KeyCode == CFG.ToggleKey then
		Window.Visible = not Window.Visible
	end
	if input.KeyCode ~= Enum.KeyCode.Unknown then
		local name = input.KeyCode.Name
		for key, bind in pairs(Binds) do
			if bind == name then
				setToggle(key, not S[key])
			end
		end
	end
	if S.ClickTP and input.UserInputType == Enum.UserInputType.MouseButton1 and UIS:IsKeyDown(Enum.KeyCode.LeftControl) then
		local _, _, root = getChar(LP)
		if root then
			local pos = UIS:GetMouseLocation()
			local ray = Camera:ViewportPointToRay(pos.X, pos.Y)
			local hit = workspace:Raycast(ray.Origin, ray.Direction * 2000)
			if hit then root.CFrame = CFrame.new(hit.Position + Vector3.yAxis * 3) end
		end
	end
end)

switchTab("Combat")
FOVCircle.Visible = S.ShowFOV
print("[Promethium] loaded — by Yateo")
