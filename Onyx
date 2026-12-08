--[[
    ╔══════════════════════════════════════════════════════════════╗
    ║  DarkUI Library v1.0  —  Roblox Lua UI Library (Single File) ║
    ║  Window 586x339 | 30 Systems | 25 Effects | 25 Animations    ║
    ╚══════════════════════════════════════════════════════════════╝
]]

local Players          = game:GetService("Players")
local TweenService     = game:GetService("TweenService")
local UIS              = game:GetService("UserInputService")
local RunService       = game:GetService("RunService")
local HttpService      = game:GetService("HttpService")
local Stats            = game:GetService("Stats")
local Lighting         = game:GetService("Lighting")
local LocalPlayer      = Players.LocalPlayer

--// ICONS (Lucide via IconsV2) ------------------------------------------------
local IconsV2
do
    local ok = pcall(function()
        IconsV2 = loadstring(game:HttpGetAsync("https://raw.githubusercontent.com/Footagesus/Icons/main/Main-v2.lua"))()
        IconsV2.SetIconsType("lucide") -- يدعم lucide و craft و sfsymbols وغيرها
    end)
    if not ok then IconsV2 = nil end
end

--// THEME ----------------------------------------------------------------------
local Theme = {
    Background = Color3.fromHex("#0D0D0F"),
    Surface    = Color3.fromHex("#141417"),
    Surface2   = Color3.fromHex("#1B1B20"),
    Stroke     = Color3.fromHex("#242429"),
    Text       = Color3.fromRGB(235, 235, 240),
    SubText    = Color3.fromRGB(140, 140, 152),
    Accent     = Color3.fromRGB(124, 92, 255),
    Success    = Color3.fromRGB(80, 200, 120),
    Warn       = Color3.fromRGB(240, 170, 60),
    Danger     = Color3.fromRGB(235, 85, 85),
}
local Presets = {
    Violet = Color3.fromRGB(124, 92, 255), Blue = Color3.fromRGB(64, 140, 255),
    Cyan = Color3.fromRGB(40, 200, 220),   Green = Color3.fromRGB(70, 200, 120),
    Orange = Color3.fromRGB(255, 150, 60), Red = Color3.fromRGB(235, 85, 85),
    Pink = Color3.fromRGB(240, 100, 180),
}
local PresetOrder = { "Violet", "Blue", "Cyan", "Green", "Orange", "Red", "Pink" }

--// LIBRARY TABLE --------------------------------------------------------------
local FX, ANIM = {}, {}
local Library = {
    Flags = {}, Setters = {}, FX = FX, ANIM = ANIM, Themes = Presets,
    Version = "1.0.0", _alive = false, _consoles = {},
}

--// JANITOR (connections / tweens) --------------------------------------------
local Cons, Tweens, AccentHooks = {}, {}, {}
local DimFrame

local function Bind(sig, fn)
    local c = sig:Connect(fn)
    Cons[#Cons + 1] = c
    return c
end

local EQ, EQT, ED = Enum.EasingStyle.Quart, Enum.EasingStyle.Quint, Enum.EasingDirection

local function Tw(o, props, t, style, dir)
    local tw = TweenService:Create(o, TweenInfo.new(t or 0.25, style or EQT, dir or ED.Out), props)
    Tweens[tw] = true
    tw.Completed:Once(function() Tweens[tw] = nil end)
    tw:Play()
    return tw
end

local function Loop(fn) -- Heartbeat loop; fn(dt) returns true to stop
    local c
    c = RunService.Heartbeat:Connect(function(dt)
        if fn(dt) then c:Disconnect() end
    end)
    Cons[#Cons + 1] = c
    return c
end

--// INSTANCE HELPERS -------------------------------------------------------------
local function New(class, props, kids)
    local o = Instance.new(class)
    if o:IsA("GuiObject") then o.BorderSizePixel = 0 end
    if class == "Frame" then o.BackgroundColor3 = Theme.Surface end
    if class == "TextLabel" or class == "TextButton" or class == "TextBox" then
        o.Font = Enum.Font.GothamMedium
        o.TextSize = 12
        o.TextColor3 = Theme.Text
        o.BackgroundTransparency = 1
        if class == "TextLabel" then o.TextXAlignment = Enum.TextXAlignment.Left end
        if class == "TextButton" then o.AutoButtonColor = false o.Text = "" end
        if class == "TextBox" then o.ClearTextOnFocus = false end
    end
    if class == "ImageLabel" or class == "ImageButton" then o.BackgroundTransparency = 1 end
    if class == "ScrollingFrame" then o.BackgroundTransparency = 1 o.ScrollBarThickness = 3 end
    local parent
    for k, v in pairs(props or {}) do
        if k == "Parent" then parent = v else o[k] = v end
    end
    for _, c in ipairs(kids or {}) do c.Parent = o end
    o.Parent = parent
    return o
end

local function Corner(p, r) return New("UICorner", { CornerRadius = UDim.new(0, r or 8), Parent = p }) end
local function Stroke(p, col, th, tr)
    return New("UIStroke", { Color = col or Theme.Stroke, Thickness = th or 1, Transparency = tr or 0,
        ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Parent = p })
end
local function Pad(p, l, t, r, b)
    return New("UIPadding", { PaddingLeft = UDim.new(0, l or 0), PaddingTop = UDim.new(0, t or 0),
        PaddingRight = UDim.new(0, r or 0), PaddingBottom = UDim.new(0, b or 0), Parent = p })
end
local function List(p, pad, fd, va, ha)
    return New("UIListLayout", { Padding = UDim.new(0, pad or 0), SortOrder = Enum.SortOrder.LayoutOrder,
        FillDirection = fd or Enum.FillDirection.Vertical,
        VerticalAlignment = va or Enum.VerticalAlignment.Top,
        HorizontalAlignment = ha or Enum.HorizontalAlignment.Left, Parent = p })
end
local function GetStroke(o)
    local s = o:FindFirstChildOfClass("UIStroke")
    if not s then s = Stroke(o, Theme.Stroke, 1) end
    return s
end
local function GetScale(o)
    local s = o:FindFirstChildOfClass("UIScale")
    if not s then s = New("UIScale", { Parent = o }) end
    return s
end
local function Find(o, class)
    if o:IsA(class) then return o end
    return o:FindFirstChildWhichIsA(class, true)
end
local function SetT(o, v)
    if o:IsA("CanvasGroup") then o.GroupTransparency = v
    elseif o:IsA("ImageLabel") then o.ImageTransparency = v
    elseif o:IsA("TextLabel") or o:IsA("TextButton") then o.TextTransparency = v
    else o.BackgroundTransparency = v end
end
local function Fade(o, to, t, style, dir)
    local prop = "BackgroundTransparency"
    if o:IsA("CanvasGroup") then prop = "GroupTransparency"
    elseif o:IsA("ImageLabel") then prop = "ImageTransparency"
    elseif o:IsA("TextLabel") or o:IsA("TextButton") then prop = "TextTransparency" end
    return Tw(o, { [prop] = to }, t, style, dir)
end
local function safe(fn, ...)
    if type(fn) ~= "function" then return end
    local ok, err = pcall(fn, ...)
    if not ok then Library:Log("error", tostring(err)) end
end
-- accent registry: object property follows the accent colour
local function Acc(o, prop)
    o[prop] = Theme.Accent
    AccentHooks[#AccentHooks + 1] = function(col)
        if o.Parent then ANIM.AccentTransition(o, col, prop) end
    end
    return o
end
local function OnAccent(fn) AccentHooks[#AccentHooks + 1] = fn end

-- icons
local function SetIcon(img, name)
    if not IconsV2 or not name then return false end
    local ok, ic = pcall(function() return IconsV2.GetIcon(name) end)
    if not ok or not ic then return false end
    if type(ic) == "table" then
        img.Image = ic.Image or ic[1] or ""
        if ic.ImageRectSize then img.ImageRectSize = ic.ImageRectSize end
        local off = ic.ImageRectPosition or ic.ImageRectOffset
        if off then img.ImageRectOffset = off end
    else
        img.Image = tostring(ic)
    end
    return img.Image ~= ""
end
-- icon centered in parent, falls back to a text glyph if the icon is unavailable
local function MakeIcon(parent, name, size, col, fallback)
    local img = New("ImageLabel", { Parent = parent, Size = UDim2.fromOffset(size, size), ImageColor3 = col or Theme.Text,
        AnchorPoint = Vector2.new(.5, .5), Position = UDim2.fromScale(.5, .5) })
    if not SetIcon(img, name) and fallback then
        img.Visible = false
        New("TextLabel", { Parent = parent, Size = UDim2.fromScale(1, 1), Text = fallback, TextColor3 = col or Theme.Text,
            TextSize = size, Font = Enum.Font.GothamBold, TextXAlignment = Enum.TextXAlignment.Center })
    end
    return img
end

--// TOOLTIP CORE (system 18) --------------------------------------------------------
local Tip = { Token = 0 }
local function InitTip(gui)
    Tip.Frame = New("CanvasGroup", { Parent = gui, AutomaticSize = Enum.AutomaticSize.XY, Size = UDim2.fromOffset(0, 0),
        BackgroundColor3 = Theme.Surface2, GroupTransparency = 1, Visible = false, ZIndex = 300 })
    Corner(Tip.Frame, 6) Stroke(Tip.Frame, Theme.Stroke, 1) Pad(Tip.Frame, 8, 5, 8, 5)
    Tip.Label = New("TextLabel", { Parent = Tip.Frame, AutomaticSize = Enum.AutomaticSize.XY, Size = UDim2.fromOffset(0, 0),
        TextSize = 11, Text = "" })
    Bind(UIS.InputChanged, function(i)
        if Tip.On and i.UserInputType == Enum.UserInputType.MouseMovement then
            local m = UIS:GetMouseLocation()
            Tip.Frame.Position = UDim2.fromOffset(m.X + 14, m.Y + 14)
        end
    end)
end
local function ShowTip(text)
    if not Tip.Frame then return end
    Tip.Token = Tip.Token + 1
    Tip.On = true
    Tip.Label.Text = text
    local m = UIS:GetMouseLocation()
    Tip.Frame.Position = UDim2.fromOffset(m.X + 14, m.Y + 14)
    Tip.Frame.Visible = true
    ANIM.TooltipFade(Tip.Frame, true)
end
local function HideTip()
    if not Tip.Frame then return end
    Tip.Token = Tip.Token + 1
    local t = Tip.Token
    Tip.On = false
    ANIM.TooltipFade(Tip.Frame, false)
    task.delay(0.17, function()
        if Tip.Token == t and Tip.Frame then Tip.Frame.Visible = false end
    end)
end
local function AttachTip(obj, text)
    if not text or text == "" then return end
    Bind(obj.MouseEnter, function() ShowTip(text) end)
    Bind(obj.MouseLeave, HideTip)
end

--// DRAGGING -------------------------------------------------------------------------
local function Draggable(handle, target, onClick, onLift)
    local dragging, moved, start, orig = false, false, nil, nil
    local function isPress(i) return i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch end
    Bind(handle.InputBegan, function(i)
        if isPress(i) then
            dragging, moved, start, orig = true, false, i.Position, target.Position
            if onLift then onLift(true) end
        end
    end)
    Bind(UIS.InputChanged, function(i)
        if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
            local d = i.Position - start
            if d.Magnitude > 4 then moved = true end
            if moved then
                Tw(target, { Position = UDim2.new(orig.X.Scale, orig.X.Offset + d.X, orig.Y.Scale, orig.Y.Offset + d.Y) }, 0.09, EQ)
            end
        end
    end)
    Bind(UIS.InputEnded, function(i)
        if dragging and isPress(i) then
            dragging = false
            if onLift then onLift(false) end
            if not moved and onClick then onClick() end
        end
    end)
end

--// HEAVY SINGLE-FINGER DRAG (floating toggle buttons) -----------------------------------
-- Only the exact input (finger / mouse press) that started on the button can move it.
-- Other fingers, even 5 at once elsewhere, are ignored. Movement is eased so it feels "heavy".
local function HeavyDrag(btn, onClick, weight, onEnd)
    weight = weight or 7 -- lower = heavier
    local active, startIn, startPos, goal, moved
    local cur = Vector2.new(btn.Position.X.Offset, btn.Position.Y.Offset)
    local function isPress(i) return i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch end
    local function clamp(v)
        local cam = workspace.CurrentCamera
        local vp = cam and cam.ViewportSize or Vector2.new(800, 600)
        local h = btn.AbsoluteSize / 2
        return Vector2.new(math.clamp(v.X, h.X, vp.X - h.X), math.clamp(v.Y, h.Y, vp.Y - h.Y))
    end
    Bind(btn.InputBegan, function(i)
        if active or not isPress(i) then return end -- a finger already owns this button
        active, moved = i, false
        startIn = Vector2.new(i.Position.X, i.Position.Y)
        cur = Vector2.new(btn.Position.X.Offset, btn.Position.Y.Offset)
        startPos, goal = cur, cur
        Tw(GetScale(btn), { Scale = 1.07 }, 0.2, Enum.EasingStyle.Back)
    end)
    Bind(UIS.InputChanged, function(i)
        if not active then return end
        local mine = (i == active) or (active.UserInputType == Enum.UserInputType.MouseButton1 and i.UserInputType == Enum.UserInputType.MouseMovement)
        if not mine then return end
        local d = Vector2.new(i.Position.X, i.Position.Y) - startIn
        if d.Magnitude > 8 then moved = true end
        if moved then goal = clamp(startPos + d) end
    end)
    Bind(UIS.InputEnded, function(i)
        if i == active then
            active = nil
            Tw(GetScale(btn), { Scale = 1 }, 0.25, Enum.EasingStyle.Back)
            if not moved and onClick then onClick() end
            if moved and onEnd then onEnd(goal or cur) end
        end
    end)
    Loop(function(dt)
        if not btn.Parent then return true end
        if goal then
            cur = cur:Lerp(goal, math.min(1, dt * weight))
            btn.Position = UDim2.fromOffset(cur.X, cur.Y)
            if not active and (goal - cur).Magnitude < 0.5 then goal = nil end
        end
    end)
end

--[[ ════════════════════════════════════════════════════════════
     25 ANIMATIONS  (Library.ANIM)  — all TweenService based
   ════════════════════════════════════════════════════════════ ]]
ANIM.WindowOpen = function(o, f) -- 1
    f = f or o
    local s = GetScale(o) s.Scale = 0.86 SetT(f, 1)
    Tw(s, { Scale = 1 }, 0.45, EQT) Fade(f, 0, 0.35, EQT)
end
ANIM.WindowClose = function(o, f, cb) -- 2
    f = f or o
    Tw(GetScale(o), { Scale = 0.9 }, 0.3, EQ, ED.In)
    local t = Fade(f, 1, 0.28, EQ, ED.In)
    if cb then t.Completed:Once(cb) end
end
ANIM.TabSwitch = function(new, old) -- 3
    if old and old ~= new then
        Fade(old, 1, 0.18, EQ, ED.In)
        task.delay(0.18, function() if old:GetAttribute("Active") ~= true then old.Visible = false end end)
    end
    new.Visible = true SetT(new, 1)
    local p = new.Position
    new.Position = UDim2.new(p.X.Scale, p.X.Offset, p.Y.Scale, p.Y.Offset + 14)
    Tw(new, { Position = p }, 0.4, EQT) Fade(new, 0, 0.3, EQT)
end
ANIM.TabIndicator = function(ind, y) -- 4
    local p = ind.Position
    Tw(ind, { Position = UDim2.new(p.X.Scale, p.X.Offset, 0, y or (p.Y.Offset + 24)) }, 0.35, EQT)
end
ANIM.ToggleKnob = function(knob, on) -- 5
    if on == nil then on = true end
    Tw(knob, { Position = on and UDim2.new(1, -10, .5, 0) or UDim2.new(0, 10, .5, 0) }, 0.3, EQT)
end
ANIM.ToggleColor = function(track, on) -- 6
    if on == nil then on = true end
    Tw(track, { BackgroundColor3 = on and Theme.Accent or Color3.fromRGB(38, 38, 44) }, 0.3)
end
ANIM.SliderFill = function(fill, a, instant) -- 7
    Tw(fill, { Size = UDim2.new(a or 0.75, 0, fill.Size.Y.Scale, fill.Size.Y.Offset) }, instant and 0 or 0.15, Enum.EasingStyle.Quad)
end
ANIM.DropdownExpand = function(card, h) -- 8
    local s = card.Size
    Tw(card, { Size = UDim2.new(s.X.Scale, s.X.Offset, 0, h or (s.Y.Offset + 40)) }, 0.35, EQT)
end
ANIM.ArrowRotate = function(arrow, open) -- 9
    if open == nil then open = true end
    Tw(arrow, { Rotation = open and 180 or 0 }, 0.3, EQT)
end
ANIM.NotifyIn = function(card, dist) -- 10
    local p = card.Position
    card.Position = UDim2.new(p.X.Scale, p.X.Offset + (dist or 70), p.Y.Scale, p.Y.Offset)
    Tw(card, { Position = p }, 0.5, EQT)
end
ANIM.NotifyOut = function(card, cb, dist) -- 11
    local p = card.Position
    local t = Tw(card, { Position = UDim2.new(p.X.Scale, p.X.Offset + (dist or 70), p.Y.Scale, p.Y.Offset) }, 0.35, EQ, ED.In)
    if cb then t.Completed:Once(cb) end
end
ANIM.NotifyProgress = function(bar, dur) -- 12
    bar.Size = UDim2.new(1, 0, bar.Size.Y.Scale, bar.Size.Y.Offset)
    Tw(bar, { Size = UDim2.new(0, 0, bar.Size.Y.Scale, bar.Size.Y.Offset) }, dur or 1.5, Enum.EasingStyle.Linear)
end
ANIM.ModalPop = function(box) -- 13
    local s = GetScale(box) s.Scale = 0.85
    Tw(s, { Scale = 1 }, 0.4, Enum.EasingStyle.Back)
    if box:IsA("CanvasGroup") then box.GroupTransparency = 1 Fade(box, 0, 0.25) end
end
ANIM.FolderPanel = function(panel, open, base) -- 14
    if open == nil then open = true end
    base = base or panel.Position
    local up = UDim2.new(base.X.Scale, base.X.Offset, base.Y.Scale, base.Y.Offset - 10)
    if open then
        panel.Visible = true SetT(panel, 1) panel.Position = up
        Tw(panel, { Position = base }, 0.4, EQT) Fade(panel, 0, 0.3)
    else
        Tw(panel, { Position = up }, 0.25, EQ, ED.In)
        Fade(panel, 1, 0.22, EQ, ED.In).Completed:Once(function() panel.Visible = false end)
    end
end
ANIM.SectionCollapse = function(f, h) -- 15
    local s = f.Size
    Tw(f, { Size = UDim2.new(s.X.Scale, s.X.Offset, 0, h or (s.Y.Offset + 30)) }, 0.3, EQ, ED.InOut)
end
ANIM.AccordionExpand = function(f, h) -- 16
    local s = f.Size
    Tw(f, { Size = UDim2.new(s.X.Scale, s.X.Offset, 0, h or (s.Y.Offset + 50)) }, 0.4, EQT)
end
ANIM.ProgressFill = function(fill, a) -- 17
    Tw(fill, { Size = UDim2.new(a or 0.8, 0, fill.Size.Y.Scale, fill.Size.Y.Offset) }, 0.5, EQT)
end
ANIM.FloatPulse = function(o, dur) -- 18 (dur nil = demo 2.4s, 0 = infinite)
    if dur == nil then dur = 2.4 end
    local s = GetScale(o)
    local tw = TweenService:Create(s, TweenInfo.new(1.2, Enum.EasingStyle.Sine, ED.InOut, -1, true), { Scale = 1.07 })
    Tweens[tw] = true tw:Play()
    if dur > 0 then
        task.delay(dur, function() tw:Cancel() Tweens[tw] = nil Tw(s, { Scale = 1 }, 0.2) end)
    end
    return tw
end
ANIM.StepperBump = function(lbl) -- 19
    local s = GetScale(lbl) s.Scale = 1.3
    Tw(s, { Scale = 1 }, 0.35, Enum.EasingStyle.Back)
end
ANIM.RadioDot = function(dot, on) -- 20
    if on == nil then on = false end
    Tw(dot, { Size = on and UDim2.fromOffset(8, 8) or UDim2.fromOffset(0, 0) }, 0.25, Enum.EasingStyle.Back)
end
ANIM.TooltipFade = function(tip, on) -- 21
    if on == nil then on = true end
    Fade(tip, on and 0 or 1, 0.15)
end
ANIM.KeyScreenIn = function(box) -- 22
    local p = box.Position
    box.Position = UDim2.new(p.X.Scale, p.X.Offset, p.Y.Scale, p.Y.Offset + 30)
    local s = GetScale(box) s.Scale = 0.9
    Tw(box, { Position = p }, 0.55, Enum.EasingStyle.Back) Tw(s, { Scale = 1 }, 0.5, EQT)
    SetT(box, 1) Fade(box, 0, 0.4)
end
ANIM.ElementStagger = function(container) -- 23
    local n = 0
    for _, ch in ipairs(container:GetChildren()) do
        if ch:IsA("GuiObject") and ch.BackgroundTransparency < 0.99 then
            n = n + 1
            local st = ch:FindFirstChildOfClass("UIStroke")
            local i = math.min(n, 10)
            ch.BackgroundTransparency = 0.7
            if st then st.Transparency = 1 end
            task.delay((i - 1) * 0.035, function()
                if ch.Parent then
                    Tw(ch, { BackgroundTransparency = 0 }, 0.45)
                    if st then Tw(st, { Transparency = 0 }, 0.45) end
                end
            end)
        end
    end
end
ANIM.Shake = function(o) -- 24
    local p = o.Position
    for i, dx in ipairs({ 8, -8, 6, -6, 3, 0 }) do
        task.delay((i - 1) * 0.05, function()
            Tw(o, { Position = UDim2.new(p.X.Scale, p.X.Offset + dx, p.Y.Scale, p.Y.Offset) }, 0.05, Enum.EasingStyle.Sine)
        end)
    end
end
ANIM.AccentTransition = function(o, col, prop) -- 25
    col = col or Color3.fromHSV(math.random(), 0.6, 1)
    if not prop then
        if o:IsA("TextLabel") or o:IsA("TextButton") then prop = "TextColor3"
        elseif o:IsA("ImageLabel") then prop = "ImageColor3"
        elseif o:IsA("UIStroke") then prop = "Color"
        else prop = "BackgroundColor3" end
    end
    Tw(o, { [prop] = col }, 0.4)
end
Library.AnimationNames = { "WindowOpen", "WindowClose", "TabSwitch", "TabIndicator", "ToggleKnob", "ToggleColor", "SliderFill",
    "DropdownExpand", "ArrowRotate", "NotifyIn", "NotifyOut", "NotifyProgress", "ModalPop", "FolderPanel", "SectionCollapse",
    "AccordionExpand", "ProgressFill", "FloatPulse", "StepperBump", "RadioDot", "TooltipFade", "KeyScreenIn", "ElementStagger",
    "Shake", "AccentTransition" }

--[[ ════════════════════════════════════════════════════════════
     25 VISUAL EFFECTS  (Library.FX)
   ════════════════════════════════════════════════════════════ ]]
FX.Ripple = function(btn, x, y) -- 1
    local ap, sz = btn.AbsolutePosition, btn.AbsoluteSize
    local px = x and (x - ap.X) or sz.X / 2
    local py = y and (y - ap.Y) or sz.Y / 2
    local c = New("Frame", { Parent = btn, BackgroundColor3 = Color3.new(1, 1, 1), BackgroundTransparency = 0.78,
        Size = UDim2.fromOffset(0, 0), Position = UDim2.fromOffset(px, py), AnchorPoint = Vector2.new(.5, .5), ZIndex = 5 })
    Corner(c, 999)
    local d = math.max(sz.X, sz.Y) * 1.6
    Tw(c, { Size = UDim2.fromOffset(d, d), BackgroundTransparency = 1 }, 0.55)
    task.delay(0.6, function() c:Destroy() end)
end
FX.HoverGlow = function(o, on) -- 2
    local demo = type(on) ~= "boolean"
    if demo then on = true end
    Tw(GetStroke(o), { Color = on and Theme.Accent or Theme.Stroke, Thickness = on and 1.6 or 1 }, 0.2)
    if demo then task.delay(0.9, function() FX.HoverGlow(o, false) end) end
end
FX.AccentGlow = function(o, dur) -- 3
    dur = dur or 0.6
    local s = GetStroke(o)
    s.Color = Theme.Accent
    Tw(s, { Thickness = 3, Transparency = 0.35 }, dur / 2)
    task.delay(dur / 2, function() Tw(s, { Thickness = 1, Transparency = 0, Color = Theme.Stroke }, dur / 2) end)
end
FX.WindowGradient = function(o, persist) -- 4
    local old = o.BackgroundColor3
    local g = o:FindFirstChild("_Grad") or New("UIGradient", { Name = "_Grad", Parent = o })
    g.Color = ColorSequence.new(Color3.fromRGB(22, 22, 28), Color3.fromRGB(11, 11, 13))
    g.Rotation = 90
    o.BackgroundColor3 = Color3.new(1, 1, 1)
    if not persist then
        task.delay(1.4, function() if g.Parent then g:Destroy() o.BackgroundColor3 = old end end)
    end
end
FX.GradientSpin = function(o, dur) -- 5
    dur = dur or 2.5
    local created = false
    local g = o:FindFirstChildOfClass("UIGradient")
    if not g then g = New("UIGradient", { Parent = o }) created = true end
    g.Color = ColorSequence.new(Theme.Accent, Color3.fromRGB(30, 30, 36))
    local t = 0
    Loop(function(dt)
        t = t + dt
        g.Rotation = (t * 120) % 360
        if dur > 0 and t >= dur then
            if created then g:Destroy() end
            return true
        end
    end)
end
FX.DropShadow = function(p, persist) -- 6
    local s = New("ImageLabel", { Name = "_Shadow", Parent = p.Parent or p, Image = "rbxassetid://6014261993",
        ImageColor3 = Color3.new(0, 0, 0), ImageTransparency = 0.35, ScaleType = Enum.ScaleType.Slice,
        SliceCenter = Rect.new(49, 49, 450, 450), AnchorPoint = p.AnchorPoint,
        Size = UDim2.new(p.Size.X.Scale, p.Size.X.Offset + 40, p.Size.Y.Scale, p.Size.Y.Offset + 40),
        Position = UDim2.new(p.Position.X.Scale, p.Position.X.Offset - 20, p.Position.Y.Scale, p.Position.Y.Offset - 14),
        ZIndex = 0 })
    if not persist then
        task.delay(1.2, function() Tw(s, { ImageTransparency = 1 }, 0.4) task.delay(0.45, function() s:Destroy() end) end)
    end
    return s
end
FX.PressScale = function(o) -- 7
    local s = GetScale(o)
    Tw(s, { Scale = 0.96 }, 0.08)
    task.delay(0.08, function() Tw(s, { Scale = 1 }, 0.3, Enum.EasingStyle.Back) end)
end
FX.HoverBrighten = function(o, on) -- 8
    local demo = type(on) ~= "boolean"
    if demo then on = true end
    if not o:GetAttribute("_base") then o:SetAttribute("_base", o.BackgroundColor3) end
    local base = o:GetAttribute("_base")
    Tw(o, { BackgroundColor3 = on and base:Lerp(Color3.new(1, 1, 1), 0.1) or base }, 0.2)
    if demo then task.delay(0.9, function() FX.HoverBrighten(o, false) end) end
end
FX.ScreenDim = function(on) -- 9 (flat dim overlay — no blur, everything stays sharp)
    local demo = type(on) ~= "boolean"
    if demo then on = true end
    local win = Library.Current
    if not win or not win.Gui then return end
    if not DimFrame or not DimFrame.Parent then
        DimFrame = New("Frame", { Parent = win.Gui, Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(0, 0, 0), BackgroundTransparency = 1, ZIndex = 5 })
    end
    Tw(DimFrame, { BackgroundTransparency = on and 0.55 or 1 }, 0.35)
    if demo then task.delay(1.2, function() FX.ScreenDim(false) end) end
end
FX.RainbowText = function(o, dur) -- 10
    local l = Find(o, "TextLabel")
    if not l then return end
    dur = dur or 3
    local orig, t = l.TextColor3, 0
    Loop(function(dt)
        t = t + dt
        l.TextColor3 = Color3.fromHSV((t * 0.5) % 1, 0.65, 1)
        if dur > 0 and t >= dur then l.TextColor3 = orig return true end
    end)
end
FX.ToggleGlow = function(o, on) -- 11
    if type(on) ~= "boolean" then on = true end
    if on then FX.AccentGlow(o, 0.5) end
end
FX.KnobGrow = function(o, on) -- 12
    local demo = type(on) ~= "boolean"
    if demo then on = true end
    Tw(GetScale(o), { Scale = on and 1.2 or 1 }, 0.2, Enum.EasingStyle.Back)
    if demo then task.delay(0.6, function() FX.KnobGrow(o, false) end) end
end
FX.TextFade = function(o, col) -- 13
    local l = Find(o, "TextLabel") or Find(o, "TextButton") or Find(o, "TextBox")
    if not l then return end
    l.TextTransparency = 0.7
    Tw(l, { TextTransparency = 0 }, 0.35)
    if col then Tw(l, { TextColor3 = col }, 0.3) end
end
FX.IconTint = function(o, col) -- 14
    local img = Find(o, "ImageLabel")
    local demo = col == nil
    local target = img or o
    local prop = img and "ImageColor3" or "BackgroundColor3"
    local old = target[prop]
    Tw(target, { [prop] = col or Theme.Accent }, 0.25)
    if demo then task.delay(0.9, function() Tw(target, { [prop] = old }, 0.25) end) end
end
FX.FocusStroke = function(o, on) -- 15
    local demo = type(on) ~= "boolean"
    if demo then on = true end
    Tw(GetStroke(o), { Color = on and Theme.Accent or Theme.Stroke }, 0.2)
    if demo then task.delay(0.9, function() FX.FocusStroke(o, false) end) end
end
FX.AccentBar = function(o, persist) -- 16
    local b = New("Frame", { Name = "_AccBar", Parent = o, BackgroundColor3 = Theme.Accent, Size = UDim2.new(0, 0, 0, 2), ZIndex = 6 })
    Tw(b, { Size = UDim2.new(1, 0, 0, 2) }, 0.8, EQT)
    if persist then
        Acc(b, "BackgroundColor3")
        Tw(b, { BackgroundTransparency = 0.35 }, 0.8)
    else
        task.delay(0.9, function() Fade(b, 1, 0.3).Completed:Once(function() b:Destroy() end) end)
    end
    return b
end
FX.ShineSweep = function(o) -- 17
    local sh = New("Frame", { Parent = o, BackgroundColor3 = Color3.new(1, 1, 1), BackgroundTransparency = 0.88,
        Size = UDim2.new(0, 36, 1.8, 0), Position = UDim2.new(-0.3, 0, -0.4, 0), Rotation = 20, ZIndex = 4 })
    Tw(sh, { Position = UDim2.new(1.2, 0, -0.4, 0) }, 0.7, EQ)
    task.delay(0.75, function() sh:Destroy() end)
end
local function spawnParticle(p, persist)
    if not p.Parent then return end
    local sz = math.random(2, 4)
    local f = New("Frame", { Parent = p, BackgroundColor3 = Theme.Accent, BackgroundTransparency = 0.85,
        Size = UDim2.fromOffset(sz, sz), Position = UDim2.fromScale(math.random(), 1.02), ZIndex = 1 })
    Corner(f, 999)
    local tw = Tw(f, { Position = UDim2.fromScale(math.random(), -0.05), BackgroundTransparency = 1 }, math.random(50, 90) / 10, Enum.EasingStyle.Linear)
    tw.Completed:Once(function()
        f:Destroy()
        if persist and Library._alive then spawnParticle(p, persist) end
    end)
end
FX.Particles = function(o, n, dur, persist) -- 18
    n = n or 10
    for i = 1, n do
        task.delay(math.random() * (persist and 5 or 1), function()
            if Library._alive or not persist then spawnParticle(o, persist) end
        end)
    end
end
FX.StatusPulse = function(o, dur) -- 19
    if dur == nil then dur = 2.4 end
    local s = GetScale(o)
    local tw = TweenService:Create(s, TweenInfo.new(0.8, Enum.EasingStyle.Sine, ED.InOut, -1, true), { Scale = 1.5 })
    Tweens[tw] = true tw:Play()
    if dur > 0 then task.delay(dur, function() tw:Cancel() Tweens[tw] = nil Tw(s, { Scale = 1 }, 0.2) end) end
    return tw
end
FX.BadgeGlow = function(o) -- 20
    local s = GetStroke(o)
    s.Color = Theme.Accent
    Tw(s, { Transparency = 0.8 }, 0.4)
    task.delay(0.4, function() Tw(s, { Transparency = 0, Color = Theme.Stroke }, 0.5) end)
end
FX.StyledScrollbar = function(o) -- 21
    if o:IsA("ScrollingFrame") then
        o.ScrollBarThickness = 3
        o.ScrollBarImageTransparency = 0.3
        Acc(o, "ScrollBarImageColor3")
    else
        FX.HoverGlow(o)
    end
end
FX.DividerFade = function(o, persist) -- 22
    local g = o:FindFirstChild("_Fade") or New("UIGradient", { Name = "_Fade", Parent = o })
    g.Transparency = NumberSequence.new({ NumberSequenceKeypoint.new(0, 1), NumberSequenceKeypoint.new(0.5, 0), NumberSequenceKeypoint.new(1, 1) })
    if not persist then task.delay(1.4, function() if g.Parent then g:Destroy() end end) end
end
FX.RgbLine = function(o, dur) -- 23
    if dur == nil then dur = 2.5 end
    local line = New("Frame", { Name = "_Rgb", Parent = o, BackgroundColor3 = Color3.new(1, 1, 1), Size = UDim2.new(1, 0, 0, 2), ZIndex = 7 })
    local g = New("UIGradient", { Parent = line, Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 60, 60)), ColorSequenceKeypoint.new(0.2, Color3.fromRGB(255, 220, 60)),
        ColorSequenceKeypoint.new(0.4, Color3.fromRGB(60, 255, 120)), ColorSequenceKeypoint.new(0.6, Color3.fromRGB(60, 200, 255)),
        ColorSequenceKeypoint.new(0.8, Color3.fromRGB(180, 80, 255)), ColorSequenceKeypoint.new(1, Color3.fromRGB(255, 60, 60)) }) })
    local t = 0
    Loop(function(dt)
        t = t + dt
        g.Offset = Vector2.new(((t * 0.5) % 2) - 1, 0)
        if dur > 0 and t >= dur then line:Destroy() return true end
    end)
    return line
end
FX.CursorTooltip = function(o, text) -- 24
    ShowTip(type(text) == "string" and text or "Cursor tooltip")
    task.delay(1.4, HideTip)
end
FX.DragLift = function(o, on) -- 25
    local demo = type(on) ~= "boolean"
    if demo then on = true end
    Tw(GetScale(o), { Scale = on and 1.015 or 1 }, 0.25, EQT)
    if demo then task.delay(0.8, function() FX.DragLift(o, false) end) end
end
Library.EffectNames = { "Ripple", "HoverGlow", "AccentGlow", "WindowGradient", "GradientSpin", "DropShadow", "PressScale",
    "HoverBrighten", "ScreenDim", "RainbowText", "ToggleGlow", "KnobGrow", "TextFade", "IconTint", "FocusStroke",
    "AccentBar", "ShineSweep", "Particles", "StatusPulse", "BadgeGlow", "StyledScrollbar", "DividerFade", "RgbLine",
    "CursorTooltip", "DragLift" }

--[[ ════════════════════════════════════════════════════════════
     ELEMENT SYSTEMS (mixin used by Tab / Section / Accordion)
   ════════════════════════════════════════════════════════════ ]]
local Elements = {}
Elements.__index = Elements

local BadgeColors = {
    New = Color3.fromRGB(80, 200, 120), Beta = Color3.fromRGB(240, 170, 60), On = Color3.fromRGB(80, 200, 120),
    Off = Color3.fromRGB(235, 85, 85), Hot = Color3.fromRGB(240, 90, 90),
}
local function Badge(parent, text) -- system 19
    local c = BadgeColors[text] or Theme.Accent
    local b = New("TextLabel", { Parent = parent, Text = text, TextSize = 9, Font = Enum.Font.GothamBold, TextColor3 = c,
        BackgroundColor3 = c, BackgroundTransparency = 0.85, AutomaticSize = Enum.AutomaticSize.X, Size = UDim2.fromOffset(0, 16),
        TextXAlignment = Enum.TextXAlignment.Center })
    Corner(b, 5) Pad(b, 6, 0, 6, 0) Stroke(b, c, 1, 0.6)
    return b
end

local function Reg(tab, frame, name)
    tab.Items[#tab.Items + 1] = { frame, tostring(name or ""):lower() }
end

local function Card(self, h, name)
    local win = self.Window
    win._n = win._n + 1
    local card = New("Frame", { Parent = self.Container, BackgroundColor3 = Theme.Surface, Size = UDim2.new(1, 0, 0, h),
        ClipsDescendants = true, LayoutOrder = win._n })
    Corner(card, 8)
    local st = Stroke(card, Theme.Stroke, 1)
    Reg(self.Tab, card, name)
    Bind(card.MouseEnter, function() Tw(card, { BackgroundColor3 = Theme.Surface2 }, 0.2) end)
    Bind(card.MouseLeave, function() Tw(card, { BackgroundColor3 = Theme.Surface }, 0.2) end)
    return card, st
end

local function Header(card, name, badge, w, h)
    h = h or 34
    local holder = New("Frame", { Parent = card, BackgroundTransparency = 1, Size = UDim2.new(w or 0.6, 0, 0, h), Position = UDim2.fromOffset(12, 0) })
    List(holder, 6, Enum.FillDirection.Horizontal, Enum.VerticalAlignment.Center)
    local lbl = New("TextLabel", { Parent = holder, Text = name or "", AutomaticSize = Enum.AutomaticSize.X, Size = UDim2.fromOffset(0, h), LayoutOrder = 1 })
    if badge then Badge(holder, badge).LayoutOrder = 2 end
    return lbl, holder
end

--// 5. BUTTON ---------------------------------------------------------------------
function Elements:AddButton(c)
    c = c or {}
    local card, st = Card(self, 34, c.Name)
    local lbl = Header(card, c.Name or "Button", c.Badge, 0.8)
    local btn = New("TextButton", { Parent = card, Size = UDim2.fromScale(1, 1), ClipsDescendants = true, ZIndex = 2 })
    local arrow = New("Frame", { Parent = card, BackgroundTransparency = 1, AnchorPoint = Vector2.new(1, .5), Position = UDim2.new(1, -10, .5, 0), Size = UDim2.fromOffset(16, 16) })
    local ic = MakeIcon(arrow, c.Icon or "mouse-pointer-click", 14, Theme.SubText)
    AttachTip(btn, c.Tooltip)
    Bind(btn.MouseEnter, function() FX.HoverGlow(card, true) FX.ShineSweep(btn) Tw(ic, { ImageColor3 = Theme.Accent }, 0.2) end)
    Bind(btn.MouseLeave, function() FX.HoverGlow(card, false) Tw(ic, { ImageColor3 = Theme.SubText }, 0.2) end)
    Bind(btn.MouseButton1Click, function()
        local m = UIS:GetMouseLocation()
        FX.Ripple(btn, m.X, m.Y) FX.PressScale(card)
        safe(c.Callback)
    end)
    return { Frame = card, SetText = function(_, t) lbl.Text = t end, Fire = function() safe(c.Callback) end }
end

--// 6. TOGGLE  (normal toggle  +  Floating-Button toggle  +  optional Settings panel) -----------
-- Float    = { Width = 130, Height = 46, Color = Color3, Gradient = {Color3,...}, Speed = 90, Thickness = 2,
--              Text = "name", Position = Vector2.new(x, y), Callback = function() end }
--            toggle ON  -> a transparent floating BUTTON appears (border = your colour / gradient)
--            toggle OFF -> it disappears.  Pressing the floating button runs Float.Callback once per press.
--            Its position is saved in the config folders. Size can be a number (square) or Vector2.
-- Settings = true   -> a Lucide "settings" icon next to the toggle opens/closes a small panel,
--                      add buttons to it with  toggle:AddSettingsButton({ Name, Callback })
function Elements:AddToggle(c)
    c = c or {}
    local win = self.Window
    win._panels = win._panels or {}
    local card = Card(self, 34, c.Name)
    Header(card, c.Name or "Toggle", c.Badge, c.Settings and 0.55 or 0.7)
    local track = New("Frame", { Parent = card, AnchorPoint = Vector2.new(1, .5), Position = UDim2.new(1, -12, .5, 0),
        Size = UDim2.fromOffset(38, 20), BackgroundColor3 = Color3.fromRGB(38, 38, 44) })
    Corner(track, 10) Stroke(track, Theme.Stroke, 1)
    local knob = New("Frame", { Parent = track, AnchorPoint = Vector2.new(.5, .5), Position = UDim2.new(0, 10, .5, 0),
        Size = UDim2.fromOffset(14, 14), BackgroundColor3 = Color3.fromRGB(235, 235, 240) })
    Corner(knob, 999)
    local btn = New("TextButton", { Parent = card, Size = UDim2.fromScale(1, 1), ZIndex = 2 })
    AttachTip(btn, c.Tooltip)
    local state = false

    -- floating button style ------------------------------------------------------------------
    local fcfg = c.Float and (type(c.Float) == "table" and c.Float or {}) or nil
    local style = { Width = 120, Height = 44, Color = Theme.Accent, Gradient = nil, Speed = 90, Thickness = 2, Text = nil }
    local function applyStyle(t)
        for k, v in pairs(t or {}) do
            if k == "Size" then
                if typeof(v) == "Vector2" then style.Width, style.Height = v.X, v.Y else style.Width, style.Height = v, v end
            elseif k ~= "Callback" and k ~= "Position" then
                style[k] = v
            end
        end
    end
    applyStyle(fcfg)
    local posKey = (c.Flag or ("Toggle_" .. tostring(c.Name))) .. "_FloatPos"
    local savedPos = (fcfg and typeof(fcfg.Position) == "Vector2") and fcfg.Position or nil
    local floatBtn, fStroke, fGrad, fLbl, fCorner
    local openFloat, closeFloat, paintFloat

    local function set(v, silent)
        state = v and true or false
        ANIM.ToggleKnob(knob, state) ANIM.ToggleColor(track, state) FX.ToggleGlow(track, state)
        if c.Flag then Library.Flags[c.Flag] = state end
        if fcfg then if state then openFloat() else closeFloat() end end
        if not silent then safe(c.Callback, state) end
    end
    OnAccent(function(col) if state and track.Parent then Tw(track, { BackgroundColor3 = col }, 0.4) end end)
    Bind(btn.MouseButton1Click, function() set(not state) end)
    Bind(btn.MouseEnter, function() FX.KnobGrow(knob, true) end)
    Bind(btn.MouseLeave, function() FX.KnobGrow(knob, false) end)

    if fcfg then
        local function gradientSeq()
            local g = style.Gradient
            if not g then return nil end
            if typeof(g) == "ColorSequence" then return g end
            local cols = {}
            for _, col in ipairs(g) do cols[#cols + 1] = col end
            if #cols == 0 then return nil end
            if #cols == 1 then return ColorSequence.new(cols[1]) end
            cols[#cols + 1] = cols[1] -- seamless loop while rotating
            local kps = {}
            for i, col in ipairs(cols) do kps[i] = ColorSequenceKeypoint.new((i - 1) / (#cols - 1), col) end
            return ColorSequence.new(kps)
        end
        paintFloat = function()
            if not floatBtn then return end
            local W, H = style.Width, style.Height
            Tw(floatBtn, { Size = UDim2.fromOffset(W, H) }, 0.3, EQT)
            fCorner.CornerRadius = UDim.new(0, math.floor(math.min(W, H) * 0.22))
            fStroke.Thickness = style.Thickness
            fLbl.Text = tostring(style.Text or c.Name or "Button")
            fLbl.TextSize = math.clamp(math.floor(H * 0.32), 9, 18)
            local seq = gradientSeq()
            if seq then fGrad.Color = seq fGrad.Enabled = true fStroke.Color = Color3.new(1, 1, 1)
            else fGrad.Enabled = false Tw(fStroke, { Color = style.Color }, 0.25) end
        end
        closeFloat = function()
            if not floatBtn then return end
            local f = floatBtn
            floatBtn = nil
            Tw(GetScale(f), { Scale = 0 }, 0.25, EQ, ED.In).Completed:Once(function() f:Destroy() end)
        end
        openFloat = function()
            if floatBtn then return end
            win._floats = (win._floats or 0) + 1
            local n = win._floats
            local pos = savedPos or Vector2.new(90 + ((n - 1) % 4) * 16, 140 + ((n - 1) % 6) * 64)
            local f = New("TextButton", { Name = "Float_" .. tostring(c.Name), Parent = win.Gui, AnchorPoint = Vector2.new(.5, .5),
                Position = UDim2.fromOffset(pos.X, pos.Y), Size = UDim2.fromOffset(style.Width, style.Height), BackgroundTransparency = 1, ZIndex = 15 })
            floatBtn = f
            fCorner = Corner(f, 10)
            fStroke = Stroke(f, style.Color, style.Thickness)
            fGrad = New("UIGradient", { Parent = fStroke, Enabled = false })
            fLbl = New("TextLabel", { Parent = f, Position = UDim2.fromOffset(4, 2), Size = UDim2.new(1, -8, 1, -4), Text = tostring(style.Text or c.Name or "Button"),
                TextWrapped = true, TextXAlignment = Enum.TextXAlignment.Center, TextYAlignment = Enum.TextYAlignment.Center, Font = Enum.Font.GothamBold })
            local st, gr = fStroke, fGrad
            local sc = GetScale(f) sc.Scale = 0
            Tw(sc, { Scale = 1 }, 0.4, Enum.EasingStyle.Back)
            HeavyDrag(f, function()
                Tw(st, { Thickness = style.Thickness + 2 }, 0.08)
                task.delay(0.1, function() if st.Parent then Tw(st, { Thickness = style.Thickness }, 0.2) end end)
                if fcfg.Callback then safe(fcfg.Callback) end -- one-shot action on every press
            end, 7, function(p)
                savedPos = p
                Library.Flags[posKey] = { x = math.floor(p.X + 0.5), y = math.floor(p.Y + 0.5) }
            end)
            Loop(function(dt)
                if not f.Parent then return true end
                if floatBtn == f and style.Gradient and (style.Speed or 0) ~= 0 then gr.Rotation = (gr.Rotation + style.Speed * dt) % 360 end
            end)
            paintFloat()
        end
        Library.Setters[posKey] = function(v)
            if type(v) == "table" and v.x and v.y then
                savedPos = Vector2.new(v.x, v.y)
                Library.Flags[posKey] = v
                if floatBtn then Tw(floatBtn, { Position = UDim2.fromOffset(v.x, v.y) }, 0.4, EQT) end
            end
        end
        if savedPos then Library.Flags[posKey] = { x = savedPos.X, y = savedPos.Y } end
    end

    -- settings gear + panel ----------------------------------------------------------------------
    local panel, panelOpen, gear, emptyLbl
    local settingsN = 0
    local function closeSettings()
        if not panelOpen then return end
        panelOpen = false
        ANIM.FolderPanel(panel, false, panel.Position)
        Tw(gear, { ImageColor3 = Theme.SubText }, 0.2)
    end
    local function openSettings()
        local ap, as = gear.AbsolutePosition, gear.AbsoluteSize
        local cam = workspace.CurrentCamera
        local vp = cam and cam.ViewportSize or Vector2.new(800, 600)
        local x = math.clamp(ap.X + as.X - 190, 6, math.max(6, vp.X - 196))
        local y = math.min(ap.Y + as.Y + 6, vp.Y - 70)
        panelOpen = true
        ANIM.FolderPanel(panel, true, UDim2.fromOffset(x, y))
        Tw(gear, { ImageColor3 = Theme.Accent }, 0.2)
    end
    if c.Settings then
        gear = New("ImageButton", { Parent = card, AnchorPoint = Vector2.new(1, .5), Position = UDim2.new(1, -58, .5, 0), Size = UDim2.fromOffset(18, 18),
            ImageColor3 = Theme.SubText, ZIndex = 3 })
        if not SetIcon(gear, "settings") then gear.Visible = false end
        AttachTip(gear, "Settings")
        panel = New("CanvasGroup", { Parent = win.Gui, Size = UDim2.fromOffset(190, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundColor3 = Theme.Surface,
            Visible = false, GroupTransparency = 1, ZIndex = 60 })
        Corner(panel, 10) Stroke(panel, Theme.Stroke, 1) Pad(panel, 8, 8, 8, 8) List(panel, 6)
        New("TextLabel", { Parent = panel, Size = UDim2.new(1, 0, 0, 18), Text = tostring(c.Name or "Toggle") .. " — settings", Font = Enum.Font.GothamBold, TextSize = 11,
            TextColor3 = Theme.SubText, LayoutOrder = 0, TextTruncate = Enum.TextTruncate.AtEnd })
        emptyLbl = New("TextLabel", { Parent = panel, Size = UDim2.new(1, 0, 0, 20), Text = "No buttons yet", TextSize = 11, TextColor3 = Theme.SubText,
            TextXAlignment = Enum.TextXAlignment.Center, LayoutOrder = 1000 })
        Bind(gear.MouseButton1Click, function() if panelOpen then closeSettings() else openSettings() end end)
        win._panels[#win._panels + 1] = closeSettings
    end
    local function addSettingsButton(bc)
        if not panel then return nil end
        bc = bc or {}
        settingsN = settingsN + 1
        emptyLbl.Visible = false
        local b = New("TextButton", { Parent = panel, Size = UDim2.new(1, 0, 0, 28), BackgroundTransparency = 0, BackgroundColor3 = Theme.Surface2,
            Text = bc.Name or "Button", ClipsDescendants = true, LayoutOrder = settingsN })
        Corner(b, 7) Stroke(b, Theme.Stroke, 1)
        Bind(b.MouseEnter, function() FX.HoverGlow(b, true) end)
        Bind(b.MouseLeave, function() FX.HoverGlow(b, false) end)
        Bind(b.MouseButton1Click, function()
            local m = UIS:GetMouseLocation()
            FX.Ripple(b, m.X, m.Y)
            safe(bc.Callback)
        end)
        return b
    end

    if c.Flag then Library.Setters[c.Flag] = function(v) set(v) end end
    set(c.Default == true, true)
    return {
        Frame = card, Set = function(_, v) set(v) end, Get = function() return state end,
        IsFloating = function() return floatBtn ~= nil end,
        SetFloatStyle = function(_, t) applyStyle(t) if paintFloat then paintFloat() end end,
        AddSettingsButton = function(_, bc) return addSettingsButton(bc) end,
        OpenSettings = function(_, on) if panel then if on then if not panelOpen then openSettings() end else closeSettings() end end end,
    }
end

--// 7. SLIDER ---------------------------------------------------------------------
function Elements:AddSlider(c)
    c = c or {}
    local card = Card(self, 50, c.Name)
    local _, hold = Header(card, c.Name or "Slider", c.Badge, 0.6, 30)
    local min, max, inc = c.Min or 0, c.Max or 100, c.Increment or 1
    local box = New("TextBox", { Parent = card, AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -12, 0, 5), Size = UDim2.fromOffset(62, 20),
        BackgroundTransparency = 0, BackgroundColor3 = Theme.Surface2, TextSize = 11, Text = "", TextXAlignment = Enum.TextXAlignment.Center })
    Corner(box, 5) Stroke(box, Theme.Stroke, 1)
    local bar = New("Frame", { Parent = card, Position = UDim2.fromOffset(12, 36), Size = UDim2.new(1, -24, 0, 6), BackgroundColor3 = Color3.fromRGB(38, 38, 44) })
    Corner(bar, 999)
    local fill = New("Frame", { Parent = bar, Size = UDim2.new(0, 0, 1, 0) }) Acc(fill, "BackgroundColor3") Corner(fill, 999)
    local knob = New("Frame", { Parent = fill, AnchorPoint = Vector2.new(.5, .5), Position = UDim2.new(1, 0, .5, 0), Size = UDim2.fromOffset(12, 12),
        BackgroundColor3 = Color3.new(1, 1, 1) })
    Corner(knob, 999)
    local hit = New("TextButton", { Parent = card, Position = UDim2.fromOffset(0, 28), Size = UDim2.new(1, 0, 0, 22) })
    AttachTip(hit, c.Tooltip)
    local val = min
    local function set(v, silent, instant)
        v = tonumber(v)
        if not v then return end
        v = math.clamp(v, min, max)
        v = math.floor((v - min) / inc + 0.5) * inc + min
        v = tonumber(string.format("%.4f", v))
        val = v
        ANIM.SliderFill(fill, (max == min) and 0 or (v - min) / (max - min), instant)
        box.Text = tostring(v) .. (c.Suffix or "")
        if c.Flag then Library.Flags[c.Flag] = v end
        if not silent then safe(c.Callback, v) end
    end
    local dragging = false
    local function fromX(x) set(min + (max - min) * math.clamp((x - bar.AbsolutePosition.X) / bar.AbsoluteSize.X, 0, 1)) end
    local function isPress(i) return i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch end
    Bind(hit.InputBegan, function(i) if isPress(i) then dragging = true FX.KnobGrow(knob, true) fromX(i.Position.X) end end)
    Bind(UIS.InputChanged, function(i)
        if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then fromX(i.Position.X) end
    end)
    Bind(UIS.InputEnded, function(i) if dragging and isPress(i) then dragging = false FX.KnobGrow(knob, false) end end)
    Bind(box.Focused, function() box.Text = tostring(val) FX.FocusStroke(box, true) end)
    Bind(box.FocusLost, function()
        FX.FocusStroke(box, false)
        local n = tonumber(box.Text:match("-?%d+%.?%d*") or "")
        if n then set(n) else set(val, true) end
    end)
    if c.Flag then Library.Setters[c.Flag] = function(v) set(v) end end
    set(c.Default or min, true, true)
    return { Frame = card, Set = function(_, v) set(v) end, Get = function() return val end }
end

--// 8 + 9. DROPDOWN / MULTI-DROPDOWN -----------------------------------------------
local function BuildDropdown(self, c, multi)
    c = c or {}
    local card = Card(self, 34, c.Name)
    Header(card, c.Name or "Dropdown", c.Badge, 0.45)
    AttachTip(card, c.Tooltip)
    local valLbl = New("TextLabel", { Parent = card, AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -34, 0, 0), Size = UDim2.new(0.45, -10, 0, 34),
        TextXAlignment = Enum.TextXAlignment.Right, TextColor3 = Theme.SubText, TextTruncate = Enum.TextTruncate.AtEnd })
    local arrow = New("ImageLabel", { Parent = card, AnchorPoint = Vector2.new(.5, .5), Position = UDim2.new(1, -18, 0, 17), Size = UDim2.fromOffset(14, 14), ImageColor3 = Theme.SubText })
    if not SetIcon(arrow, "chevron-down") then arrow.Visible = false valLbl.Position = UDim2.new(1, -12, 0, 0) end
    local head = New("TextButton", { Parent = card, Size = UDim2.new(1, 0, 0, 34) })
    local search = New("TextBox", { Parent = card, Position = UDim2.fromOffset(8, 40), Size = UDim2.new(1, -16, 0, 24), BackgroundColor3 = Theme.Surface2,
        BackgroundTransparency = 0, PlaceholderText = "Search...", PlaceholderColor3 = Theme.SubText, Text = "", TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left })
    Corner(search, 6) Pad(search, 8, 0, 8, 0)
    local list = New("ScrollingFrame", { Parent = card, Position = UDim2.fromOffset(8, 70), Size = UDim2.new(1, -16, 0, 0), ScrollBarThickness = 2,
        CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y })
    List(list, 2)
    local opts = c.Options or {}
    local sel = multi and {} or nil
    local open, rows = false, {}
    local function ordered() local r = {} for _, o in ipairs(opts) do if sel[o] then r[#r + 1] = o end end return r end
    local function value() if multi then return ordered() end return sel end
    local function summary()
        if multi then
            local r = ordered()
            if #r == 0 then return "None" elseif #r <= 2 then return table.concat(r, ", ") else return #r .. " selected" end
        end
        return sel and tostring(sel) or "None"
    end
    local function paint()
        for o, row in pairs(rows) do
            local on = multi and sel[o] or ((not multi) and sel == o)
            Tw(row, { TextColor3 = on and Theme.Accent or Theme.SubText }, 0.2)
        end
        valLbl.Text = summary()
    end
    local function flag() if c.Flag then Library.Flags[c.Flag] = value() end end
    local setOpen
    local function build()
        for _, r in pairs(rows) do r:Destroy() end
        rows = {}
        local q, n = search.Text:lower(), 0
        for _, o in ipairs(opts) do
            if q == "" or tostring(o):lower():find(q, 1, true) then
                n = n + 1
                local row = New("TextButton", { Parent = list, Size = UDim2.new(1, -4, 0, 24), Text = tostring(o), TextSize = 11, TextColor3 = Theme.SubText,
                    BackgroundColor3 = Theme.Surface2, BackgroundTransparency = 1, LayoutOrder = n, TextXAlignment = Enum.TextXAlignment.Left })
                Corner(row, 6) Pad(row, 8, 0, 8, 0)
                rows[o] = row
                Bind(row.MouseEnter, function() Tw(row, { BackgroundTransparency = 0.3 }, 0.15) end)
                Bind(row.MouseLeave, function() Tw(row, { BackgroundTransparency = 1 }, 0.15) end)
                Bind(row.MouseButton1Click, function()
                    if multi then sel[o] = (not sel[o]) or nil else sel = o end
                    paint() flag() safe(c.Callback, value())
                    if not multi then setOpen(false) end
                end)
            end
        end
        list.Size = UDim2.new(1, -16, 0, math.min(n * 26, 130))
        if open then ANIM.DropdownExpand(card, 70 + math.min(n * 26, 130) + 8) end
        paint()
    end
    setOpen = function(v)
        open = v
        ANIM.ArrowRotate(arrow, v)
        if v then build() else ANIM.DropdownExpand(card, 34) end
    end
    Bind(head.MouseButton1Click, function() setOpen(not open) end)
    Bind(search:GetPropertyChangedSignal("Text"), function() if open then build() end end)
    local function set(v, silent)
        if multi then sel = {} for _, x in ipairs(type(v) == "table" and v or {}) do sel[x] = true end else sel = v end
        paint() flag()
        if not silent then safe(c.Callback, value()) end
    end
    if c.Default ~= nil then set(c.Default, true) else valLbl.Text = summary() end
    if c.Flag then Library.Setters[c.Flag] = function(v) set(v) end end
    return {
        Frame = card, Set = function(_, v) set(v) end, Get = function() return value() end,
        SetOptions = function(_, t) opts = t if open then build() end end,
    }
end
function Elements:AddDropdown(c) return BuildDropdown(self, c, false) end
function Elements:AddMultiDropdown(c) return BuildDropdown(self, c, true) end

--// 10. TEXTBOX -------------------------------------------------------------------
function Elements:AddTextbox(c)
    c = c or {}
    local card = Card(self, 34, c.Name)
    Header(card, c.Name or "Textbox", c.Badge, 0.4)
    AttachTip(card, c.Tooltip)
    local box = New("TextBox", { Parent = card, AnchorPoint = Vector2.new(1, .5), Position = UDim2.new(1, -8, .5, 0), Size = UDim2.new(0.5, -14, 0, 22),
        BackgroundTransparency = 0, BackgroundColor3 = Theme.Surface2, PlaceholderText = c.Placeholder or "Type here...", PlaceholderColor3 = Theme.SubText,
        Text = c.Default or "", TextSize = 11, ClearTextOnFocus = c.ClearOnFocus == true })
    Corner(box, 6) Stroke(box, Theme.Stroke, 1) Pad(box, 8, 0, 8, 0)
    Bind(box.Focused, function() FX.FocusStroke(box, true) end)
    Bind(box.FocusLost, function(enter)
        FX.FocusStroke(box, false)
        if c.Flag then Library.Flags[c.Flag] = box.Text end
        if enter then FX.TextFade(box) safe(c.Callback, box.Text) end
    end)
    if c.Flag then
        Library.Flags[c.Flag] = box.Text
        Library.Setters[c.Flag] = function(v) box.Text = tostring(v) Library.Flags[c.Flag] = box.Text safe(c.Callback, box.Text) end
    end
    return { Frame = card, Set = function(_, v) box.Text = tostring(v) end, Get = function() return box.Text end }
end

--// 11. KEYBIND -------------------------------------------------------------------
function Elements:AddKeybind(c)
    c = c or {}
    local card = Card(self, 34, c.Name)
    Header(card, c.Name or "Keybind", c.Badge, 0.6)
    AttachTip(card, c.Tooltip)
    local kb = New("TextButton", { Parent = card, AnchorPoint = Vector2.new(1, .5), Position = UDim2.new(1, -10, .5, 0), Size = UDim2.fromOffset(80, 22),
        BackgroundTransparency = 0, BackgroundColor3 = Theme.Surface2, TextSize = 11, TextColor3 = Theme.SubText, ClipsDescendants = true })
    Corner(kb, 6) Stroke(kb, Theme.Stroke, 1)
    local key, listening = c.Default or Enum.KeyCode.Unknown, false
    local function set(k, silent)
        key = k or Enum.KeyCode.Unknown
        kb.Text = key == Enum.KeyCode.Unknown and "None" or key.Name
        FX.TextFade(kb, Theme.SubText)
        if c.Flag then Library.Flags[c.Flag] = key end
        if not silent then safe(c.ChangedCallback, key) end
    end
    Bind(kb.MouseButton1Click, function()
        listening = true kb.Text = "..." FX.FocusStroke(kb, true) FX.Ripple(kb)
    end)
    Bind(UIS.InputBegan, function(i, gp)
        if listening then
            if i.UserInputType == Enum.UserInputType.Keyboard then
                listening = false
                FX.FocusStroke(kb, false)
                set(i.KeyCode == Enum.KeyCode.Escape and Enum.KeyCode.Unknown or i.KeyCode)
            end
            return
        end
        if gp then return end
        if key ~= Enum.KeyCode.Unknown and i.KeyCode == key then safe(c.Callback, key) end
    end)
    if c.Flag then Library.Setters[c.Flag] = function(v) set(v) end end
    set(key, true)
    return { Frame = card, Set = function(_, k) set(k) end, Get = function() return key end }
end

--// 12. COLOR PICKER --------------------------------------------------------------
function Elements:AddColorPicker(c)
    c = c or {}
    local card = Card(self, 34, c.Name)
    Header(card, c.Name or "Color", c.Badge, 0.6)
    AttachTip(card, c.Tooltip)
    local preview = New("Frame", { Parent = card, AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -12, 0, 8), Size = UDim2.fromOffset(30, 18) })
    Corner(preview, 5) Stroke(preview, Theme.Stroke, 1)
    local head = New("TextButton", { Parent = card, Size = UDim2.new(1, 0, 0, 34) })
    local body = New("Frame", { Parent = card, BackgroundTransparency = 1, Position = UDim2.fromOffset(0, 38), Size = UDim2.new(1, 0, 0, 116) })
    local sv = New("Frame", { Parent = body, Position = UDim2.fromOffset(12, 4), Size = UDim2.fromOffset(160, 104), ClipsDescendants = true })
    Corner(sv, 6)
    local white = New("Frame", { Parent = sv, Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(1, 1, 1) })
    New("UIGradient", { Parent = white, Transparency = NumberSequence.new(0, 1) })
    local black = New("Frame", { Parent = sv, Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(0, 0, 0) })
    New("UIGradient", { Parent = black, Rotation = 90, Transparency = NumberSequence.new(1, 0) })
    local cur = New("Frame", { Parent = sv, AnchorPoint = Vector2.new(.5, .5), Size = UDim2.fromOffset(10, 10), BackgroundTransparency = 1, ZIndex = 5 })
    Corner(cur, 999) Stroke(cur, Color3.new(1, 1, 1), 2)
    local hue = New("Frame", { Parent = body, Position = UDim2.fromOffset(180, 4), Size = UDim2.fromOffset(14, 104), BackgroundColor3 = Color3.new(1, 1, 1) })
    Corner(hue, 5)
    New("UIGradient", { Parent = hue, Rotation = 90, Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.fromHSV(0, 1, 1)), ColorSequenceKeypoint.new(1 / 6, Color3.fromHSV(1 / 6, 1, 1)),
        ColorSequenceKeypoint.new(2 / 6, Color3.fromHSV(2 / 6, 1, 1)), ColorSequenceKeypoint.new(3 / 6, Color3.fromHSV(3 / 6, 1, 1)),
        ColorSequenceKeypoint.new(4 / 6, Color3.fromHSV(4 / 6, 1, 1)), ColorSequenceKeypoint.new(5 / 6, Color3.fromHSV(5 / 6, 1, 1)),
        ColorSequenceKeypoint.new(1, Color3.fromHSV(0, 1, 1)) }) })
    local hcur = New("Frame", { Parent = hue, AnchorPoint = Vector2.new(.5, .5), Size = UDim2.new(1, 4, 0, 4), BackgroundColor3 = Color3.new(1, 1, 1) })
    Corner(hcur, 2) Stroke(hcur, Color3.new(0, 0, 0), 1)
    local hex = New("TextBox", { Parent = body, Position = UDim2.fromOffset(206, 4), Size = UDim2.new(1, -220, 0, 24), BackgroundTransparency = 0,
        BackgroundColor3 = Theme.Surface2, TextSize = 11, Text = "#FFFFFF", PlaceholderText = "#RRGGBB" })
    Corner(hex, 6) Pad(hex, 8, 0, 8, 0) Stroke(hex, Theme.Stroke, 1)
    local rgb = New("TextLabel", { Parent = body, Position = UDim2.fromOffset(206, 34), Size = UDim2.new(1, -220, 0, 18), TextSize = 11, TextColor3 = Theme.SubText, Text = "" })
    local h, s, v = Color3.toHSV(c.Default or Color3.fromRGB(255, 255, 255))
    local color = Color3.fromHSV(h, s, v)
    local function update(silent)
        color = Color3.fromHSV(h, s, v)
        sv.BackgroundColor3 = Color3.fromHSV(h, 1, 1)
        Tw(preview, { BackgroundColor3 = color }, 0.15)
        cur.Position = UDim2.fromScale(s, 1 - v)
        hcur.Position = UDim2.fromScale(.5, h)
        hex.Text = "#" .. color:ToHex():upper()
        rgb.Text = string.format("RGB  %d, %d, %d", math.floor(color.R * 255 + .5), math.floor(color.G * 255 + .5), math.floor(color.B * 255 + .5))
        if c.Flag then Library.Flags[c.Flag] = color end
        if not silent then safe(c.Callback, color) end
    end
    local function isPress(i) return i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch end
    local dragSV, dragH = false, false
    local function svFrom(p)
        s = math.clamp((p.X - sv.AbsolutePosition.X) / sv.AbsoluteSize.X, 0, 1)
        v = 1 - math.clamp((p.Y - sv.AbsolutePosition.Y) / sv.AbsoluteSize.Y, 0, 1)
        update()
    end
    local function hFrom(p) h = math.clamp((p.Y - hue.AbsolutePosition.Y) / hue.AbsoluteSize.Y, 0, 1) update() end
    Bind(sv.InputBegan, function(i) if isPress(i) then dragSV = true svFrom(UIS:GetMouseLocation()) end end)
    Bind(hue.InputBegan, function(i) if isPress(i) then dragH = true hFrom(UIS:GetMouseLocation()) end end)
    Bind(UIS.InputChanged, function(i)
        if i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch then
            local p = UIS:GetMouseLocation()
            if i.UserInputType == Enum.UserInputType.Touch then p = Vector2.new(i.Position.X, i.Position.Y) end
            if dragSV then svFrom(p) elseif dragH then hFrom(p) end
        end
    end)
    Bind(UIS.InputEnded, function(i) if isPress(i) then dragSV, dragH = false, false end end)
    Bind(hex.FocusLost, function()
        local ok, col = pcall(Color3.fromHex, hex.Text)
        if ok and col then h, s, v = Color3.toHSV(col) update() else update(true) end
    end)
    local open = false
    Bind(head.MouseButton1Click, function() open = not open ANIM.AccordionExpand(card, open and 160 or 34) end)
    local function set(col, silent) if typeof(col) == "Color3" then h, s, v = Color3.toHSV(col) update(silent) end end
    if c.Flag then Library.Setters[c.Flag] = function(x) set(x) end end
    update(true)
    return { Frame = card, Set = function(_, col) set(col) end, Get = function() return color end }
end

--// 13. PARAGRAPH -----------------------------------------------------------------
function Elements:AddParagraph(c)
    c = c or {}
    local card = Card(self, 10, c.Title)
    card.AutomaticSize = Enum.AutomaticSize.Y
    card.Size = UDim2.new(1, 0, 0, 0)
    Pad(card, 12, 10, 12, 10) List(card, 4)
    local t = New("TextLabel", { Parent = card, Text = c.Title or "", Font = Enum.Font.GothamBold, TextSize = 12, AutomaticSize = Enum.AutomaticSize.Y,
        Size = UDim2.new(1, 0, 0, 0), TextWrapped = true, LayoutOrder = 1 })
    local b = New("TextLabel", { Parent = card, Text = c.Content or "", TextSize = 11, TextColor3 = Theme.SubText, AutomaticSize = Enum.AutomaticSize.Y,
        Size = UDim2.new(1, 0, 0, 0), TextWrapped = true, TextYAlignment = Enum.TextYAlignment.Top, LayoutOrder = 2 })
    return { Frame = card, Set = function(_, title, content) if title then t.Text = title end if content then b.Text = content end end }
end

--// 14. LABEL / STATUS ------------------------------------------------------------
function Elements:AddLabel(c)
    if type(c) == "string" then c = { Text = c } end
    c = c or {}
    local card = Card(self, 28, c.Text)
    local dot
    local x = 12
    if c.Status then
        dot = New("Frame", { Parent = card, AnchorPoint = Vector2.new(0, .5), Position = UDim2.new(0, 12, .5, 0), Size = UDim2.fromOffset(8, 8), BackgroundColor3 = c.Color or Theme.Success })
        Corner(dot, 999) FX.StatusPulse(dot, 0) x = 28
    end
    local l = New("TextLabel", { Parent = card, Position = UDim2.fromOffset(x, 0), Size = UDim2.new(1, -x - 8, 1, 0), Text = c.Text or "", TextColor3 = c.Status and Theme.Text or Theme.SubText,
        TextTruncate = Enum.TextTruncate.AtEnd })
    return { Frame = card, Set = function(_, text, col)
        l.Text = tostring(text)
        FX.TextFade(l)
        if col and dot then Tw(dot, { BackgroundColor3 = col }, 0.3) end
    end }
end

--// 15. DIVIDER -------------------------------------------------------------------
function Elements:AddDivider(text)
    local win = self.Window
    win._n = win._n + 1
    local f = New("Frame", { Parent = self.Container, BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 16), LayoutOrder = win._n })
    local line = New("Frame", { Parent = f, AnchorPoint = Vector2.new(0, .5), Position = UDim2.fromScale(0, .5), Size = UDim2.new(1, 0, 0, 1), BackgroundColor3 = Color3.fromRGB(60, 60, 70) })
    FX.DividerFade(line, true)
    if text then
        New("TextLabel", { Parent = f, AnchorPoint = Vector2.new(.5, .5), Position = UDim2.fromScale(.5, .5), AutomaticSize = Enum.AutomaticSize.X, Size = UDim2.fromOffset(0, 16),
            Text = text, TextSize = 10, TextColor3 = Theme.SubText, BackgroundTransparency = 0, BackgroundColor3 = Theme.Background, TextXAlignment = Enum.TextXAlignment.Center }, { New("UIPadding", { PaddingLeft = UDim.new(0, 8), PaddingRight = UDim.new(0, 8) }) })
    end
    return f
end

--// 16. PROGRESS BAR --------------------------------------------------------------
function Elements:AddProgress(c)
    c = c or {}
    local card = Card(self, 46, c.Name)
    Header(card, c.Name or "Progress", c.Badge, 0.6, 30)
    AttachTip(card, c.Tooltip)
    local pct = New("TextLabel", { Parent = card, AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -12, 0, 0), Size = UDim2.fromOffset(50, 30), Text = "0%",
        TextColor3 = Theme.SubText, TextXAlignment = Enum.TextXAlignment.Right })
    local bar = New("Frame", { Parent = card, Position = UDim2.fromOffset(12, 32), Size = UDim2.new(1, -24, 0, 6), BackgroundColor3 = Color3.fromRGB(38, 38, 44) })
    Corner(bar, 999)
    local fill = New("Frame", { Parent = bar, Size = UDim2.new(0, 0, 1, 0) }) Acc(fill, "BackgroundColor3") Corner(fill, 999)
    local v = 0
    local function set(x) v = math.clamp(tonumber(x) or 0, 0, 100) ANIM.ProgressFill(fill, v / 100) pct.Text = math.floor(v + .5) .. "%" end
    set(c.Default or 0)
    return { Frame = card, SetValue = function(_, x) set(x) end, GetValue = function() return v end }
end

--// 25. ACCORDION  +  3. SECTION (collapsible containers) ----------------------------
local function Collapsible(self, c, isCard)
    c = c or {}
    local win = self.Window
    win._n = win._n + 1
    local hh = isCard and 34 or 28
    local frame = New("Frame", { Parent = self.Container, BackgroundColor3 = Theme.Surface, BackgroundTransparency = isCard and 0 or 1,
        Size = UDim2.new(1, 0, 0, hh), ClipsDescendants = true, LayoutOrder = win._n })
    if isCard then Corner(frame, 8) Stroke(frame, Theme.Stroke, 1) end
    Reg(self.Tab, frame, c.Name)
    local head = New("TextButton", { Parent = frame, Size = UDim2.new(1, 0, 0, hh) })
    New("TextLabel", { Parent = frame, Position = UDim2.fromOffset(isCard and 12 or 2, 0), Size = UDim2.new(0.7, 0, 0, hh), Text = isCard and (c.Name or "Card") or string.upper(c.Name or "Section"),
        Font = isCard and Enum.Font.GothamMedium or Enum.Font.GothamBold, TextSize = isCard and 12 or 10, TextColor3 = isCard and Theme.Text or Theme.SubText })
    local arrow = New("ImageLabel", { Parent = frame, AnchorPoint = Vector2.new(.5, .5), Position = UDim2.new(1, -16, 0, hh / 2), Size = UDim2.fromOffset(14, 14), ImageColor3 = Theme.SubText })
    if not SetIcon(arrow, "chevron-down") then arrow.Visible = false end
    if c.Tooltip then AttachTip(head, c.Tooltip) end
    local content = New("Frame", { Parent = frame, BackgroundTransparency = 1, Position = UDim2.fromOffset(0, hh), Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y })
    Pad(content, isCard and 8 or 0, 2, isCard and 8 or 0, 8)
    local layout = List(content, 6)
    local obj = setmetatable({ Container = content, Tab = self.Tab, Window = win, Frame = frame }, Elements)
    local open = not c.Collapsed
    local function full() return hh + layout.AbsoluteContentSize.Y + 10 end
    local anim = isCard and ANIM.AccordionExpand or ANIM.SectionCollapse
    function obj:Toggle(v)
        if v == nil then v = not open end
        open = v
        ANIM.ArrowRotate(arrow, open)
        anim(frame, open and full() or hh)
    end
    Bind(head.MouseButton1Click, function() obj:Toggle() end)
    Bind(layout:GetPropertyChangedSignal("AbsoluteContentSize"), function()
        if open then frame.Size = UDim2.new(1, 0, 0, full()) end
    end)
    if open then arrow.Rotation = 180 task.defer(function() if frame.Parent then frame.Size = UDim2.new(1, 0, 0, full()) end end) end
    return obj
end
function Elements:AddSection(c) if type(c) == "string" then c = { Name = c } end return Collapsible(self, c, false) end
function Elements:AddAccordion(c) if type(c) == "string" then c = { Name = c } end return Collapsible(self, c, true) end

--// 26. RADIO GROUP ---------------------------------------------------------------
function Elements:AddRadio(c)
    c = c or {}
    local opts = c.Options or {}
    local card = Card(self, 32 + #opts * 24 + 6, c.Name)
    Header(card, c.Name or "Radio", c.Badge, 0.8, 30)
    AttachTip(card, c.Tooltip)
    local dots, cur = {}, nil
    local function set(o, silent)
        cur = o
        for name, d in pairs(dots) do ANIM.RadioDot(d, name == o) end
        if c.Flag then Library.Flags[c.Flag] = o end
        if not silent then safe(c.Callback, o) end
    end
    for i, o in ipairs(opts) do
        local row = New("TextButton", { Parent = card, Position = UDim2.fromOffset(8, 30 + (i - 1) * 24), Size = UDim2.new(1, -16, 0, 22), ClipsDescendants = true })
        Corner(row, 6)
        local ring = New("Frame", { Parent = row, AnchorPoint = Vector2.new(0, .5), Position = UDim2.new(0, 6, .5, 0), Size = UDim2.fromOffset(16, 16), BackgroundTransparency = 1 })
        Corner(ring, 999) Stroke(ring, Theme.SubText, 1.5)
        local dot = New("Frame", { Parent = ring, AnchorPoint = Vector2.new(.5, .5), Position = UDim2.fromScale(.5, .5), Size = UDim2.fromOffset(0, 0) })
        Acc(dot, "BackgroundColor3") Corner(dot, 999)
        dots[o] = dot
        New("TextLabel", { Parent = row, Position = UDim2.fromOffset(30, 0), Size = UDim2.new(1, -34, 1, 0), Text = tostring(o), TextSize = 11 })
        Bind(row.MouseEnter, function() Tw(row, { BackgroundTransparency = 0.9, BackgroundColor3 = Color3.new(1, 1, 1) }, 0.15) end)
        Bind(row.MouseLeave, function() Tw(row, { BackgroundTransparency = 1 }, 0.15) end)
        Bind(row.MouseButton1Click, function() FX.Ripple(row) set(o) end)
    end
    if c.Flag then Library.Setters[c.Flag] = function(v) set(v) end end
    if c.Default then set(c.Default, true) end
    return { Frame = card, Set = function(_, v) set(v) end, Get = function() return cur end }
end

--// 27. STEPPER -------------------------------------------------------------------
function Elements:AddStepper(c)
    c = c or {}
    local card = Card(self, 34, c.Name)
    Header(card, c.Name or "Stepper", c.Badge, 0.55)
    AttachTip(card, c.Tooltip)
    local min, max, step = c.Min or 0, c.Max or 100, c.Step or 1
    local val = c.Default or min
    local function mk(x, icon, fb)
        local b = New("TextButton", { Parent = card, AnchorPoint = Vector2.new(1, .5), Position = UDim2.new(1, x, .5, 0), Size = UDim2.fromOffset(24, 24),
            BackgroundTransparency = 0, BackgroundColor3 = Theme.Surface2, ClipsDescendants = true })
        Corner(b, 6) Stroke(b, Theme.Stroke, 1) MakeIcon(b, icon, 12, Theme.Text, fb)
        return b
    end
    local plus = mk(-10, "plus", "+")
    local lbl = New("TextLabel", { Parent = card, AnchorPoint = Vector2.new(1, .5), Position = UDim2.new(1, -38, .5, 0), Size = UDim2.fromOffset(46, 24),
        TextXAlignment = Enum.TextXAlignment.Center, Text = "" })
    local minus = mk(-86, "minus", "-")
    local function set(x, silent)
        x = math.clamp(tonumber(x) or val, min, max)
        x = tonumber(string.format("%.4f", x))
        val = x
        lbl.Text = tostring(x)
        ANIM.StepperBump(lbl)
        if c.Flag then Library.Flags[c.Flag] = x end
        if not silent then safe(c.Callback, x) end
    end
    Bind(plus.MouseButton1Click, function() FX.Ripple(plus) set(val + step) end)
    Bind(minus.MouseButton1Click, function() FX.Ripple(minus) set(val - step) end)
    if c.Flag then Library.Setters[c.Flag] = function(v) set(v) end end
    set(val, true)
    return { Frame = card, Set = function(_, v) set(v) end, Get = function() return val end }
end

--// 28. PLAYER CARD ---------------------------------------------------------------
function Elements:AddPlayerCard(player)
    player = player or LocalPlayer
    local card = Card(self, 72, player.Name)
    local img = New("ImageLabel", { Parent = card, Position = UDim2.fromOffset(10, 9), Size = UDim2.fromOffset(54, 54), BackgroundTransparency = 0, BackgroundColor3 = Theme.Surface2 })
    Corner(img, 999) Stroke(img, Theme.Accent, 2)
    task.spawn(function()
        local ok, url = pcall(function()
            return Players:GetUserThumbnailAsync(player.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size100x100)
        end)
        if ok and img.Parent then img.Image = url end
    end)
    local days = player.AccountAge
    New("TextLabel", { Parent = card, Position = UDim2.fromOffset(74, 10), Size = UDim2.new(1, -84, 0, 16), Text = player.DisplayName .. "  (@" .. player.Name .. ")", Font = Enum.Font.GothamBold, TextTruncate = Enum.TextTruncate.AtEnd })
    New("TextLabel", { Parent = card, Position = UDim2.fromOffset(74, 29), Size = UDim2.new(1, -84, 0, 14), Text = "ID: " .. player.UserId, TextSize = 11, TextColor3 = Theme.SubText })
    New("TextLabel", { Parent = card, Position = UDim2.fromOffset(74, 45), Size = UDim2.new(1, -84, 0, 14), TextSize = 11, TextColor3 = Theme.SubText,
        Text = string.format("Account age: %d days (%.1f years)", days, days / 365) })
    return card
end

--// 29. CONSOLE / LOG VIEWER ------------------------------------------------------
local LogColors = { info = Color3.fromRGB(150, 160, 190), success = Theme.Success, warn = Theme.Warn, error = Theme.Danger }
function Elements:AddConsole(c)
    c = c or {}
    local h = c.Height or 130
    local card = Card(self, h + 30, c.Name or "Console")
    Header(card, c.Name or "Console", nil, 0.5, 26)
    local clear = New("TextButton", { Parent = card, AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -8, 0, 4), Size = UDim2.fromOffset(46, 18), Text = "Clear",
        TextSize = 10, TextColor3 = Theme.SubText, BackgroundTransparency = 0, BackgroundColor3 = Theme.Surface2 })
    Corner(clear, 5)
    local scroll = New("ScrollingFrame", { Parent = card, Position = UDim2.fromOffset(8, 28), Size = UDim2.new(1, -16, 0, h - 2), BackgroundTransparency = 0,
        BackgroundColor3 = Color3.fromRGB(10, 10, 12), CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y, ScrollBarThickness = 3 })
    Corner(scroll, 6) Pad(scroll, 6, 4, 6, 4) List(scroll, 1) FX.StyledScrollbar(scroll)
    local n = 0
    local obj = { Frame = card }
    function obj:Log(text, level)
        n = n + 1
        local col = LogColors[level or "info"] or LogColors.info
        local l = New("TextLabel", { Parent = scroll, Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, TextWrapped = true, TextSize = 10,
            Font = Enum.Font.Code, TextColor3 = col, LayoutOrder = n, RichText = false, Text = string.format("[%s] [%s] %s", os.date("%H:%M:%S"), string.upper(level or "info"), tostring(text)) })
        FX.TextFade(l)
        local kids = {}
        for _, ch in ipairs(scroll:GetChildren()) do if ch:IsA("TextLabel") then kids[#kids + 1] = ch end end
        if #kids > 120 then kids[1]:Destroy() end
        task.defer(function() if scroll.Parent then scroll.CanvasPosition = Vector2.new(0, 1e6) end end)
    end
    function obj:Clear() for _, ch in ipairs(scroll:GetChildren()) do if ch:IsA("TextLabel") then ch:Destroy() end end end
    Bind(clear.MouseButton1Click, function() obj:Clear() end)
    Library._consoles[#Library._consoles + 1] = obj
    return obj
end
function Library:Log(level, text)
    for _, cns in ipairs(Library._consoles) do pcall(cns.Log, cns, text, level) end
end

--// 22. THEME MANAGER -------------------------------------------------------------
function Elements:AddThemeManager()
    local card = Card(self, 66, "theme")
    Header(card, "Accent Theme", nil, 0.8, 30)
    local row = New("Frame", { Parent = card, BackgroundTransparency = 1, Position = UDim2.fromOffset(12, 32), Size = UDim2.new(1, -24, 0, 26) })
    List(row, 8, Enum.FillDirection.Horizontal, Enum.VerticalAlignment.Center)
    for i, name in ipairs(PresetOrder) do
        local b = New("TextButton", { Parent = row, Size = UDim2.fromOffset(24, 24), BackgroundTransparency = 0, BackgroundColor3 = Presets[name], LayoutOrder = i, ClipsDescendants = true })
        Corner(b, 999) Stroke(b, Color3.fromRGB(0, 0, 0), 1)
        AttachTip(b, name)
        Bind(b.MouseEnter, function() Tw(GetScale(b), { Scale = 1.15 }, 0.2, Enum.EasingStyle.Back) end)
        Bind(b.MouseLeave, function() Tw(GetScale(b), { Scale = 1 }, 0.2) end)
        Bind(b.MouseButton1Click, function() FX.Ripple(b) self.Window:SetAccent(Presets[name]) end)
    end
    return card
end

--// 28b. AVATAR VIEWER (skin, clothes, accessories — everything by ID) -------------------------
local AvatarTypes = { "Shirt", "Pants", "TShirt", "Face", "Head", "Torso", "LeftArm", "RightArm", "LeftLeg", "RightLeg",
    "Hat", "Hair", "Back", "Front", "Neck", "Shoulder", "Waist", "FaceAcc", "Skin" }
local AvatarProps = { Shirt = "Shirt", Pants = "Pants", TShirt = "GraphicTShirt", Face = "Face", Head = "Head", Torso = "Torso",
    LeftArm = "LeftArm", RightArm = "RightArm", LeftLeg = "LeftLeg", RightLeg = "RightLeg" }
local AvatarAcc = { Hat = "HatAccessory", Hair = "HairAccessory", Back = "BackAccessory", Front = "FrontAccessory", Neck = "NeckAccessory",
    Shoulder = "ShoulderAccessory", Waist = "WaistAccessory", FaceAcc = "FaceAccessory" }
local SkinProps = { "HeadColor", "TorsoColor", "LeftArmColor", "RightArmColor", "LeftLegColor", "RightLegColor" }

function Elements:AddAvatarViewer(c)
    c = c or {}
    local card = Card(self, 256, c.Name or "Avatar")
    Header(card, c.Name or "Avatar Viewer", nil, 0.7, 26)
    local vp = New("ViewportFrame", { Parent = card, Position = UDim2.fromOffset(10, 30), Size = UDim2.fromOffset(214, 214), BackgroundColor3 = Color3.fromRGB(10, 10, 12),
        BackgroundTransparency = 0, Ambient = Color3.fromRGB(160, 160, 170), LightColor = Color3.new(1, 1, 1), LightDirection = Vector3.new(-1, -1, -1) })
    Corner(vp, 8) Stroke(vp, Theme.Stroke, 1)
    local cam = Instance.new("Camera") cam.FieldOfView = 40 cam.Parent = vp vp.CurrentCamera = cam
    local statusLbl = New("TextLabel", { Parent = vp, Size = UDim2.fromScale(1, 1), Text = "Loading...", TextColor3 = Theme.SubText, TextXAlignment = Enum.TextXAlignment.Center, ZIndex = 5 })

    local desc, origDesc, model, token = nil, nil, nil, 0
    local yaw, pitch, zoom, panX, panY = math.pi, 0, 1, 0, 0
    local focus, baseDist = Vector3.new(0, 3, 0), 9
    local mode, dragMode, hovering = "Rotate", "Rotate", false
    local function updateCam()
        local rot = CFrame.Angles(0, yaw, 0) * CFrame.Angles(pitch, 0, 0)
        cam.CFrame = CFrame.new(focus) * rot * CFrame.new(panX, panY, baseDist * zoom)
    end
    local function resetView() yaw, pitch, zoom, panX, panY = math.pi, 0, 1, 0, 0 updateCam() end

    local function build()
        if not desc then return end
        token = token + 1
        local my = token
        statusLbl.Visible = true statusLbl.Text = "Loading..."
        task.spawn(function()
            local ok, m = pcall(function() return Players:CreateHumanoidModelFromDescription(desc, Enum.HumanoidRigType.R15) end)
            if my ~= token or not vp.Parent then if ok and m then m:Destroy() end return end
            if not ok or not m then statusLbl.Text = "Failed to load avatar" return end
            if model then model:Destroy() end
            model = m
            for _, d in ipairs(m:GetDescendants()) do if d:IsA("BasePart") then d.Anchored = true end end
            m.Parent = vp
            m:PivotTo(CFrame.new(0, 0, 0))
            local cf, size = m:GetBoundingBox()
            focus, baseDist = cf.Position, math.max(size.Y, 3) * 1.8
            updateCam()
            statusLbl.Visible = false
        end)
    end
    local function loadUser(uid)
        uid = tonumber(uid)
        if not uid then return false end
        token = token + 1
        local my = token
        statusLbl.Visible = true statusLbl.Text = "Loading..."
        task.spawn(function()
            local ok, d = pcall(function() return Players:GetHumanoidDescriptionFromUserId(uid) end)
            if my ~= token then return end
            if ok and d then desc, origDesc = d, d:Clone() build() else statusLbl.Text = "User not found" end
        end)
        return true
    end
    local function apply(kind, value)
        if not desc then return false end
        if kind == "Skin" then
            local okc, col = pcall(Color3.fromHex, tostring(value))
            if not okc or typeof(col) ~= "Color3" then
                local r, g, b = tostring(value):match("(%d+)%D+(%d+)%D+(%d+)")
                col = r and Color3.fromRGB(tonumber(r), tonumber(g), tonumber(b)) or nil
            end
            if typeof(col) ~= "Color3" then return false end
            for _, p in ipairs(SkinProps) do desc[p] = col end
        elseif AvatarProps[kind] then
            local id = tonumber(value)
            if not id then return false end
            desc[AvatarProps[kind]] = id
        elseif AvatarAcc[kind] then
            local id = tonumber(value)
            if not id then return false end
            local prop = AvatarAcc[kind]
            local cur = desc[prop]
            desc[prop] = ((cur and cur ~= "") and (cur .. ",") or "") .. tostring(id)
        else
            return false
        end
        build()
        return true
    end
    local function reset() if origDesc then desc = origDesc:Clone() build() end resetView() end

    -- drag: rotate / move (single input owns the drag, others are ignored), wheel = zoom -------------
    local active, last
    local function isPress(i) return i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.MouseButton2 or i.UserInputType == Enum.UserInputType.Touch end
    Bind(vp.MouseEnter, function() hovering = true end)
    Bind(vp.MouseLeave, function() hovering = false end)
    Bind(vp.InputBegan, function(i)
        if active or not isPress(i) then return end
        active = i
        last = Vector2.new(i.Position.X, i.Position.Y)
        dragMode = (i.UserInputType == Enum.UserInputType.MouseButton2) and "Move" or mode
    end)
    Bind(UIS.InputChanged, function(i)
        if i.UserInputType == Enum.UserInputType.MouseWheel and hovering then
            zoom = math.clamp(zoom - i.Position.Z * 0.08, 0.3, 2.5) updateCam() return
        end
        if not active then return end
        local mine = (i == active) or (active.UserInputType ~= Enum.UserInputType.Touch and i.UserInputType == Enum.UserInputType.MouseMovement)
        if not mine then return end
        local p = Vector2.new(i.Position.X, i.Position.Y)
        local d = p - last
        last = p
        if dragMode == "Move" then
            local k = baseDist * zoom * 0.0035
            panX, panY = panX - d.X * k, panY - d.Y * k
        else
            yaw = yaw - d.X * 0.012
            pitch = math.clamp(pitch - d.Y * 0.008, -1.2, 1.2)
        end
        updateCam()
    end)
    Bind(UIS.InputEnded, function(i) if i == active then active = nil end end)

    -- controls ------------------------------------------------------------------------------------------
    local X0 = 234
    local function mkBox(y, ph, text, w)
        local b = New("TextBox", { Parent = card, Position = UDim2.new(0, X0, 0, y), Size = w or UDim2.new(1, -(X0 + 10), 0, 26), BackgroundTransparency = 0, BackgroundColor3 = Theme.Surface2,
            PlaceholderText = ph, PlaceholderColor3 = Theme.SubText, Text = text or "", TextSize = 11 })
        Corner(b, 6) Stroke(b, Theme.Stroke, 1) Pad(b, 8, 0, 8, 0)
        Bind(b.Focused, function() FX.FocusStroke(b, true) end)
        Bind(b.FocusLost, function() FX.FocusStroke(b, false) end)
        return b
    end
    local function mkBtn(pos, size, text, primary, cb)
        local b = New("TextButton", { Parent = card, Position = pos, Size = size, BackgroundTransparency = 0, BackgroundColor3 = primary and Theme.Accent or Theme.Surface2,
            Text = text, TextSize = 11, ClipsDescendants = true })
        Corner(b, 6) if primary then Acc(b, "BackgroundColor3") else Stroke(b, Theme.Stroke, 1) end
        Bind(b.MouseButton1Click, function() local m = UIS:GetMouseLocation() FX.Ripple(b, m.X, m.Y) cb(b) end)
        return b
    end
    local userBox = mkBox(32, "User ID", tostring(c.UserId or (LocalPlayer and LocalPlayer.UserId) or ""), UDim2.new(1, -(X0 + 62), 0, 26))
    mkBtn(UDim2.new(1, -58, 0, 32), UDim2.fromOffset(48, 26), "Load", true, function() loadUser(userBox.Text) end)
    local ti = 1
    local typeBtn
    typeBtn = mkBtn(UDim2.fromOffset(X0, 64), UDim2.new(1, -(X0 + 10), 0, 26), "Type: " .. AvatarTypes[1], false, function()
        ti = (ti % #AvatarTypes) + 1
        typeBtn.Text = "Type: " .. AvatarTypes[ti]
    end)
    AttachTip(typeBtn, "Click to change the asset type")
    local idBox = mkBox(96, "Asset ID  (Skin: #hex or r,g,b)")
    local half = UDim2.new(0.5, -((X0 + 14) / 2), 0, 26)
    mkBtn(UDim2.fromOffset(X0, 128), half, "Apply", true, function()
        if not apply(AvatarTypes[ti], idBox.Text) then ANIM.Shake(idBox) end
    end)
    mkBtn(UDim2.new(0.5, X0 / 2 - 3, 0, 128), half, "Reset", false, reset)
    local modeBtn
    modeBtn = mkBtn(UDim2.fromOffset(X0, 160), UDim2.new(1, -(X0 + 10), 0, 26), "Drag mode: Rotate", false, function()
        mode = (mode == "Rotate") and "Move" or "Rotate"
        modeBtn.Text = "Drag mode: " .. mode
    end)
    AttachTip(modeBtn, "Rotate or Move the character (right-mouse = Move)")
    mkBtn(UDim2.fromOffset(X0, 192), UDim2.fromOffset(40, 26), "-", false, function() zoom = math.clamp(zoom + 0.15, 0.3, 2.5) updateCam() end)
    mkBtn(UDim2.fromOffset(X0 + 46, 192), UDim2.fromOffset(40, 26), "+", false, function() zoom = math.clamp(zoom - 0.15, 0.3, 2.5) updateCam() end)
    mkBtn(UDim2.new(0, X0 + 92, 0, 192), UDim2.new(1, -(X0 + 102), 0, 26), "Reset view", false, resetView)

    updateCam()
    loadUser(c.UserId or (LocalPlayer and LocalPlayer.UserId))
    return {
        Frame = card, LoadUser = function(_, uid) return loadUser(uid) end,
        Apply = function(_, kind, value) return apply(kind, value) end,
        Reset = function() reset() end, ResetView = function() resetView() end,
        GetDescription = function() return desc end,
    }
end

--// EFFECTS LAB (live demo of all 25 FX + 25 ANIM) --------------------------------
local DemoMap = {
    SliderFill = "Fill", ProgressFill = "Fill", NotifyProgress = "Fill", ToggleKnob = "Dot", ToggleColor = "Dot", TabIndicator = "Dot",
    RadioDot = "Dot", StepperBump = "Title", ArrowRotate = "Icon", KnobGrow = "Dot", StatusPulse = "Dot", RainbowText = "Title",
    TextFade = "Title", IconTint = "Icon", StyledScrollbar = "Bar", ElementStagger = "Box", ToggleGlow = "Dot",
}
local SnapProps = { "Position", "Size", "BackgroundColor3", "BackgroundTransparency", "Rotation", "TextColor3", "TextTransparency",
    "ImageColor3", "ImageTransparency", "GroupTransparency", "Scale", "Color", "Thickness", "Transparency" }
function Elements:AddEffectsLab()
    local card = Card(self, 168, "effects lab")
    Header(card, "Effects Lab  (25 FX + 25 Animations)", nil, 0.9, 28)
    local box = New("CanvasGroup", { Parent = card, Position = UDim2.fromOffset(12, 32), Size = UDim2.fromOffset(190, 124), BackgroundColor3 = Theme.Surface2 })
    Corner(box, 8) Stroke(box, Theme.Stroke, 1)
    local title = New("TextLabel", { Name = "Title", Parent = box, Position = UDim2.fromOffset(10, 8), Size = UDim2.fromOffset(120, 16), Text = "Preview", Font = Enum.Font.GothamBold })
    local icon = New("ImageLabel", { Name = "Icon", Parent = box, Position = UDim2.fromOffset(10, 32), Size = UDim2.fromOffset(22, 22), ImageColor3 = Theme.Text })
    SetIcon(icon, "sparkles")
    local dot = New("Frame", { Name = "Dot", Parent = box, AnchorPoint = Vector2.new(.5, .5), Position = UDim2.fromOffset(165, 18), Size = UDim2.fromOffset(12, 12), BackgroundColor3 = Theme.Accent })
    Corner(dot, 999)
    local bar = New("Frame", { Name = "Bar", Parent = box, Position = UDim2.fromOffset(10, 72), Size = UDim2.fromOffset(170, 8), BackgroundColor3 = Color3.fromRGB(38, 38, 44) })
    Corner(bar, 999)
    local fill = New("Frame", { Name = "Fill", Parent = bar, Size = UDim2.new(0.35, 0, 1, 0), BackgroundColor3 = Theme.Accent }) Corner(fill, 999)
    local b1 = New("Frame", { Name = "R1", Parent = box, Position = UDim2.fromOffset(10, 92), Size = UDim2.fromOffset(80, 22), BackgroundColor3 = Theme.Surface }) Corner(b1, 5) Stroke(b1, Theme.Stroke, 1)
    local b2 = New("Frame", { Name = "R2", Parent = box, Position = UDim2.fromOffset(100, 92), Size = UDim2.fromOffset(80, 22), BackgroundColor3 = Theme.Surface }) Corner(b2, 5) Stroke(b2, Theme.Stroke, 1)
    local names = {}
    for _, n in ipairs(Library.AnimationNames) do names[#names + 1] = "ANIM  " .. n end
    for _, n in ipairs(Library.EffectNames) do names[#names + 1] = "FX  " .. n end
    -- snapshot for reset
    local snap = {}
    for _, i in ipairs(box:GetDescendants()) do
        local rec = {}
        for _, p in ipairs(SnapProps) do local ok, val = pcall(function() return i[p] end) if ok then rec[p] = val end end
        snap[i] = rec
    end
    local rootRec = {}
    for _, p in ipairs(SnapProps) do local ok, val = pcall(function() return box[p] end) if ok then rootRec[p] = val end end
    snap[box] = rootRec
    local function reset()
        for i, rec in pairs(snap) do
            if i.Parent then for p, val in pairs(rec) do pcall(function() i[p] = val end) end end
        end
    end
    local idx = 1
    local current = names[1]
    local function play(name)
        local kind, fn = name:match("^(%a+)%s+(%a+)$")
        local f = (kind == "ANIM" and ANIM or FX)[fn]
        if not f then return end
        local tgt = box
        local m = DemoMap[fn]
        if m and m ~= "Box" then tgt = box:FindFirstChild(m, true) or box end
        local ok, err = pcall(f, tgt)
        Library:Log(ok and "info" or "error", (ok and "Played " or "Failed ") .. name .. (ok and "" or (": " .. tostring(err))))
        task.delay(2.2, function() if box.Parent then reset() end end)
    end
    local nameLbl = New("TextLabel", { Parent = card, Position = UDim2.new(0, 246, 0, 32), Size = UDim2.new(1, -282, 0, 26), Text = current, TextXAlignment = Enum.TextXAlignment.Center,
        TextColor3 = Theme.Accent, Font = Enum.Font.GothamBold, TextTruncate = Enum.TextTruncate.AtEnd })
    local function nav(x, icon, fb, d)
        local b = New("TextButton", { Parent = card, Position = x, Size = UDim2.fromOffset(26, 26), BackgroundTransparency = 0, BackgroundColor3 = Theme.Surface2, ClipsDescendants = true })
        Corner(b, 6) Stroke(b, Theme.Stroke, 1) MakeIcon(b, icon, 12, Theme.Text, fb)
        Bind(b.MouseButton1Click, function()
            idx = ((idx - 1 + d) % #names) + 1
            current = names[idx] nameLbl.Text = current FX.TextFade(nameLbl) FX.Ripple(b)
        end)
        return b
    end
    nav(UDim2.fromOffset(210, 32), "chevron-left", "<", -1)
    nav(UDim2.new(1, -38, 0, 32), "chevron-right", ">", 1)
    local function btn(y, text, cb)
        local b = New("TextButton", { Parent = card, Position = UDim2.new(0, 210, 0, y), Size = UDim2.new(1, -222, 0, 30), BackgroundTransparency = 0,
            BackgroundColor3 = Theme.Surface2, Text = text, ClipsDescendants = true })
        Corner(b, 7) Stroke(b, Theme.Stroke, 1)
        Bind(b.MouseButton1Click, function() local m = UIS:GetMouseLocation() FX.Ripple(b, m.X, m.Y) cb() end)
        return b
    end
    btn(70, "Play", function() play(current) end)
    local running = false
    btn(108, "Play All (50)", function()
        if running then return end
        running = true
        task.spawn(function()
            for i, n in ipairs(names) do
                if not Library._alive or not box.Parent then break end
                idx = i current = n nameLbl.Text = n play(n) task.wait(2.4)
            end
            running = false
        end)
    end)
    return card
end

--[[ ════════════════════════════════════════════════════════════
     WINDOW (OOP / metatables)
   ════════════════════════════════════════════════════════════ ]]
local WindowM = {}
WindowM.__index = WindowM

--// config serialisation (system 21) ------------------------------------------
local MemStore = {}
local function ser(v)
    local t = typeof(v)
    if t == "Color3" then return { __t = "c", v = v:ToHex() } end
    if t == "EnumItem" then return { __t = "k", v = v.Name } end
    return v
end
local function de(v)
    if type(v) == "table" and v.__t == "c" then return Color3.fromHex(v.v) end
    if type(v) == "table" and v.__t == "k" then return Enum.KeyCode[v.v] end
    return v
end
local function hasFS() return type(writefile) == "function" and type(readfile) == "function" and type(makefolder) == "function" and type(isfolder) == "function" end

function WindowM:_ensureRoot()
    if hasFS() then pcall(function() if not isfolder(self.ConfigRoot) then makefolder(self.ConfigRoot) end end) end
end
function WindowM:ListFolders()
    local names = {}
    if hasFS() and type(listfiles) == "function" then
        pcall(function()
            for _, p in ipairs(listfiles(self.ConfigRoot)) do
                local n = tostring(p):gsub("\\", "/"):match("([^/]+)/?$")
                if n and isfolder(p) then names[#names + 1] = n end
            end
        end)
    end
    for n in pairs(MemStore) do
        local dup = false
        for _, x in ipairs(names) do if x == n then dup = true end end
        if not dup then names[#names + 1] = n end
    end
    table.sort(names)
    return names
end
function WindowM:SaveFolder(name)
    local data = {}
    for k, v in pairs(Library.Flags) do data[k] = ser(v) end
    local ok, json = pcall(HttpService.JSONEncode, HttpService, data)
    if not ok then return false end
    local wrote = false
    if hasFS() then
        self:_ensureRoot()
        wrote = pcall(function()
            if not isfolder(self.ConfigRoot .. "/" .. name) then makefolder(self.ConfigRoot .. "/" .. name) end
            writefile(self.ConfigRoot .. "/" .. name .. "/config.json", json)
        end)
    end
    if not wrote then MemStore[name] = json end
    return true
end
function WindowM:LoadFolder(name)
    local json
    if hasFS() then pcall(function() json = readfile(self.ConfigRoot .. "/" .. name .. "/config.json") end) end
    json = json or MemStore[name]
    if not json then return false end
    local ok, data = pcall(HttpService.JSONDecode, HttpService, json)
    if not ok or type(data) ~= "table" then return false end
    for k, v in pairs(data) do
        local setter = Library.Setters[k]
        if setter then pcall(setter, de(v)) end
    end
    return true
end
function WindowM:DeleteFolder(name)
    MemStore[name] = nil
    if hasFS() and type(delfolder) == "function" then pcall(delfolder, self.ConfigRoot .. "/" .. name) end
    return true
end

--// theme (system 22) ---------------------------------------------------------------
function WindowM:SetAccent(col)
    Theme.Accent = col
    for _, h in ipairs(AccentHooks) do pcall(h, col) end
end

--// notifications (system 4) --------------------------------------------------------
function WindowM:Notify(c)
    c = c or {}
    local dur = c.Duration or 4
    local kinds = { success = { Theme.Success, "check-circle" }, warn = { Theme.Warn, "alert-triangle" }, error = { Theme.Danger, "x-circle" } }
    local k = kinds[c.Type or ""] or { Theme.Accent, "bell" }
    self._n = self._n + 1
    local holder = New("Frame", { Parent = self.NotifHolder, BackgroundTransparency = 1, Size = UDim2.fromOffset(280, 66), LayoutOrder = self._n })
    local card = New("Frame", { Parent = holder, Size = UDim2.fromScale(1, 1), BackgroundColor3 = Theme.Surface, ClipsDescendants = true })
    Corner(card, 8) Stroke(card, Theme.Stroke, 1)
    New("Frame", { Parent = card, Size = UDim2.new(0, 3, 1, 0), BackgroundColor3 = k[1] })
    local ic = New("ImageLabel", { Parent = card, Position = UDim2.fromOffset(14, 12), Size = UDim2.fromOffset(18, 18), ImageColor3 = k[1] })
    if not SetIcon(ic, c.Icon or k[2]) then ic.Visible = false end
    New("TextLabel", { Parent = card, Position = UDim2.fromOffset(40, 9), Size = UDim2.new(1, -50, 0, 16), Text = c.Title or "Notification", Font = Enum.Font.GothamBold, TextTruncate = Enum.TextTruncate.AtEnd })
    New("TextLabel", { Parent = card, Position = UDim2.fromOffset(40, 27), Size = UDim2.new(1, -50, 0, 30), Text = c.Content or "", TextSize = 11, TextColor3 = Theme.SubText,
        TextWrapped = true, TextYAlignment = Enum.TextYAlignment.Top })
    local prog = New("Frame", { Parent = card, Position = UDim2.new(0, 0, 1, -2), Size = UDim2.new(1, 0, 0, 2), BackgroundColor3 = k[1] })
    ANIM.NotifyIn(card, 300)
    ANIM.NotifyProgress(prog, dur)
    local closed = false
    local function close()
        if closed or not holder.Parent then return end
        closed = true
        ANIM.NotifyOut(card, function()
            if holder.Parent then Tw(holder, { Size = UDim2.fromOffset(280, 0) }, 0.25).Completed:Once(function() holder:Destroy() end) end
        end, 300)
    end
    task.delay(dur, close)
    local btn = New("TextButton", { Parent = card, Size = UDim2.fromScale(1, 1) })
    Bind(btn.MouseButton1Click, close)
end

--// modal dialog (system 17) ---------------------------------------------------------
function WindowM:Dialog(c)
    c = c or {}
    local ov = New("TextButton", { Parent = self.Main, Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(0, 0, 0), BackgroundTransparency = 1, ZIndex = 50 })
    Tw(ov, { BackgroundTransparency = 0.45 }, 0.25)
    local box = New("CanvasGroup", { Parent = ov, AnchorPoint = Vector2.new(.5, .5), Position = UDim2.fromScale(.5, .5), Size = UDim2.fromOffset(280, 0),
        AutomaticSize = Enum.AutomaticSize.Y, BackgroundColor3 = Theme.Surface })
    Corner(box, 10) Stroke(box, Theme.Stroke, 1) Pad(box, 16, 14, 16, 14) List(box, 8)
    New("TextLabel", { Parent = box, Text = c.Title or "Confirm", Font = Enum.Font.GothamBold, TextSize = 14, Size = UDim2.new(1, 0, 0, 18), LayoutOrder = 1 })
    New("TextLabel", { Parent = box, Text = c.Content or "Are you sure?", TextSize = 11, TextColor3 = Theme.SubText, TextWrapped = true, AutomaticSize = Enum.AutomaticSize.Y,
        Size = UDim2.new(1, 0, 0, 0), TextYAlignment = Enum.TextYAlignment.Top, LayoutOrder = 2 })
    local row = New("Frame", { Parent = box, BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 30), LayoutOrder = 3 })
    List(row, 8, Enum.FillDirection.Horizontal)
    local function close(v)
        Tw(ov, { BackgroundTransparency = 1 }, 0.2)
        Tw(GetScale(box), { Scale = 0.9 }, 0.2, EQ, ED.In) Fade(box, 1, 0.2)
        task.delay(0.25, function() ov:Destroy() end)
        safe(c.Callback, v)
    end
    local function mk(text, primary, v, order)
        local b = New("TextButton", { Parent = row, Size = UDim2.new(0.5, -4, 1, 0), BackgroundTransparency = 0, BackgroundColor3 = primary and Theme.Accent or Theme.Surface2,
            Text = text, Font = Enum.Font.GothamBold, ClipsDescendants = true, LayoutOrder = order })
        Corner(b, 7) if not primary then Stroke(b, Theme.Stroke, 1) end
        if primary then Acc(b, "BackgroundColor3") end
        Bind(b.MouseEnter, function() Tw(GetScale(b), { Scale = 1.03 }, 0.15) end)
        Bind(b.MouseLeave, function() Tw(GetScale(b), { Scale = 1 }, 0.15) end)
        Bind(b.MouseButton1Click, function() local m = UIS:GetMouseLocation() FX.Ripple(b, m.X, m.Y) task.delay(0.1, function() close(v) end) end)
    end
    mk(c.Cancel or "No", false, false, 1)
    mk(c.Confirm or "Yes", true, true, 2)
    ANIM.ModalPop(box)
end

--// watermark / HUD (system 23) ------------------------------------------------------
function WindowM:Watermark(c)
    c = c or {}
    if self.WM then self.WM:Destroy() end
    local wm = New("Frame", { Parent = self.Gui, AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -14, 0, 14), AutomaticSize = Enum.AutomaticSize.X,
        Size = UDim2.fromOffset(0, 26), BackgroundColor3 = Theme.Surface, ClipsDescendants = true })
    Corner(wm, 7) Stroke(wm, Theme.Stroke, 1) Pad(wm, 10, 0, 10, 0)
    local lbl = New("TextLabel", { Parent = wm, AutomaticSize = Enum.AutomaticSize.X, Size = UDim2.fromOffset(0, 26), TextSize = 11, Text = c.Name or "DarkUI" })
    FX.RgbLine(wm, 0)
    self.WM = wm
    local acc, frames = 0, 0
    Bind(RunService.RenderStepped, function() frames = frames + 1 end)
    Loop(function(dt)
        acc = acc + dt
        if acc >= 0.5 then
            local fps = math.floor(frames / acc + .5)
            frames, acc = 0, 0
            local ping = 0
            pcall(function() ping = math.floor(Stats.Network.ServerStatsItem["Data Ping"]:GetValue() + .5) end)
            lbl.Text = string.format("%s  |  %d FPS  |  %d ms  |  %s", c.Name or "DarkUI", fps, ping, os.date("%H:%M:%S"))
        end
        return not wm.Parent
    end)
    return wm
end

--// open / close ---------------------------------------------------------------------
function WindowM:Toggle(state)
    if state == nil then state = not self.Open end
    self.Open = state
    if state then
        self.Root.Visible = true
        ANIM.WindowOpen(self.RootScaleTarget, self.Main)
    else
        self:_folderPanel(false)
        for _, closer in ipairs(self._panels) do pcall(closer) end
        ANIM.WindowClose(self.RootScaleTarget, self.Main, function() if not self.Open then self.Root.Visible = false end end)
    end
end

function WindowM:_folderPanel(open)
    if self.FolderOpen == open then return end
    self.FolderOpen = open
    ANIM.FolderPanel(self.FolderPanel, open, UDim2.new(1, -66, 0, 44))
end

function WindowM:_applySearch()
    local tab = self.CurrentTab
    if not tab then return end
    local q = self.SearchBox.Text:lower()
    for _, it in ipairs(tab.Items) do
        it[1].Visible = (q == "") or (it[2]:find(q, 1, true) ~= nil)
    end
end

function WindowM:SelectTab(tab)
    local old = self.CurrentTab
    if old == tab then return end
    if old then
        old.Page:SetAttribute("Active", false)
        Tw(old.Button, { BackgroundTransparency = 1 }, 0.25)
        Tw(old.Label, { TextColor3 = Theme.SubText }, 0.25)
        Tw(old.Icon, { ImageColor3 = Theme.SubText }, 0.25)
    end
    self.CurrentTab = tab
    tab.Page:SetAttribute("Active", true)
    Tw(tab.Button, { BackgroundTransparency = 0 }, 0.25)
    Tw(tab.Label, { TextColor3 = Theme.Text }, 0.25)
    Tw(tab.Icon, { ImageColor3 = Theme.Accent }, 0.25)
    ANIM.TabIndicator(self.Indicator, 8 + (tab.Index - 1) * 34 + 6)
    ANIM.TabSwitch(tab.Page, old and old.Page)
    ANIM.ElementStagger(tab.Container)
    self:_applySearch()
end

--// tabs (system 2) --------------------------------------------------------------------
function WindowM:AddTab(c)
    if type(c) == "string" then c = { Name = c } end
    c = c or {}
    local idx = #self.Tabs + 1
    local btn = New("TextButton", { Parent = self.TabList, Size = UDim2.new(1, 0, 0, 30), BackgroundColor3 = Theme.Surface2, BackgroundTransparency = 1,
        LayoutOrder = idx, ClipsDescendants = true })
    Corner(btn, 7)
    local ic = New("ImageLabel", { Parent = btn, Position = UDim2.fromOffset(10, 7), Size = UDim2.fromOffset(16, 16), ImageColor3 = Theme.SubText })
    if not SetIcon(ic, c.Icon or "circle") then ic.Visible = false end
    local lbl = New("TextLabel", { Parent = btn, Position = UDim2.fromOffset(ic.Visible and 34 or 12, 0), Size = UDim2.new(1, -40, 1, 0), Text = c.Name or "Tab", TextColor3 = Theme.SubText })
    local page = New("CanvasGroup", { Parent = self.Content, Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Visible = false, GroupTransparency = 1 })
    local scroll = New("ScrollingFrame", { Parent = page, Size = UDim2.fromScale(1, 1), CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y,
        ScrollingDirection = Enum.ScrollingDirection.Y })
    List(scroll, 6) Pad(scroll, 0, 2, 8, 6) FX.StyledScrollbar(scroll)
    local tab = setmetatable({ Window = self, Name = c.Name, Container = scroll, Page = page, Items = {}, Button = btn, Label = lbl, Icon = ic, Index = idx }, Elements)
    tab.Tab = tab
    self.Tabs[idx] = tab
    Bind(btn.MouseEnter, function() if self.CurrentTab ~= tab then Tw(btn, { BackgroundTransparency = 0.6 }, 0.2) end end)
    Bind(btn.MouseLeave, function() if self.CurrentTab ~= tab then Tw(btn, { BackgroundTransparency = 1 }, 0.2) end end)
    Bind(btn.MouseButton1Click, function() FX.Ripple(btn, UIS:GetMouseLocation().X, UIS:GetMouseLocation().Y) self:SelectTab(tab) end)
    OnAccent(function(col) if self.CurrentTab == tab and ic.Parent then Tw(ic, { ImageColor3 = col }, 0.4) end end)
    if idx == 1 then task.defer(function() self:SelectTab(tab) end) end
    return tab
end

--// destroy / unload (system 30) ------------------------------------------------------------
function WindowM:Destroy()
    Library._alive = false
    for _, cn in ipairs(Cons) do pcall(function() cn:Disconnect() end) end
    table.clear(Cons)
    for tw in pairs(Tweens) do pcall(function() tw:Cancel() end) end
    table.clear(Tweens)
    table.clear(AccentHooks)
    table.clear(Library.Setters)
    table.clear(Library.Flags)
    table.clear(Library._consoles)
    DimFrame = nil
    Tip.Frame = nil
    if self.Gui then self.Gui:Destroy() end
    if Library.Current == self then Library.Current = nil end
end
function Library:Unload() if Library.Current then Library.Current:Destroy() end end
function Library:Notify(c) if Library.Current then Library.Current:Notify(c) end end

--// key system (system 24) -----------------------------------------------------------------
function WindowM:_keyScreen(k)
    local gui = self.Gui
    local kb = New("CanvasGroup", { Parent = gui, AnchorPoint = Vector2.new(.5, .5), Position = UDim2.fromScale(.5, .5), Size = UDim2.fromOffset(320, 196), BackgroundColor3 = Theme.Background })
    Corner(kb, 12) Stroke(kb, Theme.Stroke, 1)
    local ic = New("ImageLabel", { Parent = kb, Position = UDim2.fromOffset(16, 16), Size = UDim2.fromOffset(22, 22), ImageColor3 = Theme.Accent })
    if not SetIcon(ic, "door-open") then SetIcon(ic, "key-round") end Acc(ic, "ImageColor3")
    New("TextLabel", { Parent = kb, Position = UDim2.fromOffset(46, 14), Size = UDim2.new(1, -60, 0, 18), Text = k.Title or "Authentication", Font = Enum.Font.GothamBold, TextSize = 14 })
    New("TextLabel", { Parent = kb, Position = UDim2.fromOffset(46, 33), Size = UDim2.new(1, -60, 0, 14), Text = k.Note or "Enter your key to continue", TextSize = 11, TextColor3 = Theme.SubText })
    local box = New("TextBox", { Parent = kb, Position = UDim2.fromOffset(16, 66), Size = UDim2.new(1, -32, 0, 34), BackgroundTransparency = 0, BackgroundColor3 = Theme.Surface2,
        PlaceholderText = "Key...", PlaceholderColor3 = Theme.SubText, Text = "" })
    Corner(box, 8) Stroke(box, Theme.Stroke, 1) Pad(box, 10, 0, 10, 0)
    Bind(box.Focused, function() FX.FocusStroke(box, true) end)
    Bind(box.FocusLost, function() FX.FocusStroke(box, false) end)
    local status = New("TextLabel", { Parent = kb, Position = UDim2.fromOffset(16, 104), Size = UDim2.new(1, -32, 0, 14), Text = "", TextSize = 10, TextColor3 = Theme.SubText })
    local function mk(x, w, text, primary)
        local b = New("TextButton", { Parent = kb, Position = UDim2.new(0, x, 0, 128), Size = UDim2.fromOffset(w, 34), BackgroundTransparency = 0,
            BackgroundColor3 = primary and Theme.Accent or Theme.Surface2, Text = text, Font = Enum.Font.GothamBold, ClipsDescendants = true })
        Corner(b, 8) if primary then Acc(b, "BackgroundColor3") else Stroke(b, Theme.Stroke, 1) end
        Bind(b.MouseEnter, function() Tw(GetScale(b), { Scale = 1.03 }, 0.15) end)
        Bind(b.MouseLeave, function() Tw(GetScale(b), { Scale = 1 }, 0.15) end)
        return b
    end
    local get = mk(16, 112, "Get Key", false)
    local ok = mk(136, 100, "Verify", true)
    ok.Size = UDim2.new(1, -152, 0, 34)
    Bind(get.MouseButton1Click, function()
        FX.Ripple(get)
        if k.Link and type(setclipboard) == "function" then pcall(setclipboard, k.Link) status.Text = "Link copied to clipboard" else status.Text = k.Link or "No link provided" end
    end)
    local function valid(text)
        if type(k.Validate) == "function" then return k.Validate(text) end
        if k.Key and text == k.Key then return true end
        if type(k.Keys) == "table" then for _, x in ipairs(k.Keys) do if x == text then return true end end end
        return false
    end
    Bind(ok.MouseButton1Click, function()
        local m = UIS:GetMouseLocation()
        FX.Ripple(ok, m.X, m.Y)
        if valid(box.Text) then
            status.Text = "Key accepted" status.TextColor3 = Theme.Success
            task.delay(0.4, function()
                Fade(kb, 1, 0.3)
                Tw(GetScale(kb), { Scale = 0.9 }, 0.3, EQ, ED.In).Completed:Once(function()
                    kb:Destroy()
                    self.Authed = true
                    self.FloatBtn.Visible = true
                    self.Root.Visible = true
                    self.Open = true
                    ANIM.WindowOpen(self.RootScaleTarget, self.Main)
                    safe(k.Callback, true)
                end)
            end)
        else
            status.Text = "Invalid key" status.TextColor3 = Theme.Danger
            ANIM.Shake(kb) FX.AccentGlow(box, 0.5)
            safe(k.Callback, false)
        end
    end)
    ANIM.KeyScreenIn(kb)
end

--[[ ════════════════════════════════════════════════════════════
     CREATE WINDOW (system 1)
   ════════════════════════════════════════════════════════════ ]]
function Library:CreateWindow(cfg)
    cfg = cfg or {}
    Library._alive = true
    local self = setmetatable({ Tabs = {}, Open = true, _n = 0, _panels = {}, FolderOpen = false, Authed = true }, WindowM)
    Library.Current = self
    self.ConfigRoot = cfg.ConfigFolder or (tostring(cfg.Title or "DarkUI"):gsub("[^%w_%-]", "")) .. "_Configs"

    local gui = New("ScreenGui", { Name = "DarkUI_" .. HttpService:GenerateGUID(false):sub(1, 6), ResetOnSpawn = false,
        ZIndexBehavior = Enum.ZIndexBehavior.Sibling, IgnoreGuiInset = true, DisplayOrder = 999 })
    if syn and syn.protect_gui then pcall(syn.protect_gui, gui) end
    local okParent = pcall(function() gui.Parent = gethui and gethui() or game:GetService("CoreGui") end)
    if not okParent or not gui.Parent then gui.Parent = LocalPlayer:WaitForChild("PlayerGui") end
    self.Gui = gui
    InitTip(gui)

    -- root (586 x 339) ---------------------------------------------------------------------
    local Root = New("Frame", { Name = "Root", Parent = gui, AnchorPoint = Vector2.new(.5, .5), Position = UDim2.fromScale(.5, .5),
        Size = UDim2.fromOffset(586, 339), BackgroundTransparency = 1 })
    self.Root, self.RootScaleTarget = Root, Root
    local Main = New("CanvasGroup", { Name = "Main", Parent = Root, Size = UDim2.fromScale(1, 1), BackgroundColor3 = Theme.Background })
    Corner(Main, 12) Stroke(Main, Theme.Stroke, 1)
    self.Main = Main
    local Bg = New("Frame", { Parent = Main, Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(1, 1, 1), ZIndex = 0 })
    FX.WindowGradient(Bg, true)
    FX.Particles(Bg, 14, nil, true)

    -- top bar -------------------------------------------------------------------------------
    local Top = New("Frame", { Parent = Main, Size = UDim2.new(1, 0, 0, 40), BackgroundColor3 = Theme.Surface, ZIndex = 2 })
    New("Frame", { Parent = Top, Position = UDim2.new(0, 0, 1, -1), Size = UDim2.new(1, 0, 0, 1), BackgroundColor3 = Theme.Stroke })
    FX.AccentBar(Top, true)
    local wIcon = New("ImageLabel", { Parent = Top, Position = UDim2.fromOffset(12, 10), Size = UDim2.fromOffset(20, 20) })
    SetIcon(wIcon, cfg.Icon or "shield") Acc(wIcon, "ImageColor3")
    New("TextLabel", { Parent = Top, Position = UDim2.fromOffset(40, 5), Size = UDim2.fromOffset(190, 16), Text = cfg.Title or "DarkUI", Font = Enum.Font.GothamBold, TextSize = 13 })
    New("TextLabel", { Parent = Top, Position = UDim2.fromOffset(40, 21), Size = UDim2.fromOffset(190, 12), Text = cfg.SubTitle or "", TextSize = 10, TextColor3 = Theme.SubText })
    local dragH = New("Frame", { Parent = Top, BackgroundTransparency = 1, Size = UDim2.new(1, -262, 1, 0), ZIndex = 3 })
    Draggable(dragH, Root, nil, function(on) FX.DragLift(Root, on) end)

    local function topBtn(x, icon, fb)
        local b = New("TextButton", { Parent = Top, AnchorPoint = Vector2.new(1, .5), Position = UDim2.new(1, x, .5, 0), Size = UDim2.fromOffset(24, 24), BackgroundColor3 = Theme.Surface2,
            BackgroundTransparency = 1, ClipsDescendants = true, ZIndex = 4 })
        Corner(b, 6)
        local ic = MakeIcon(b, icon, 14, Theme.SubText, fb)
        Bind(b.MouseEnter, function() Tw(b, { BackgroundTransparency = 0 }, 0.15) Tw(ic, { ImageColor3 = Theme.Text }, 0.15) end)
        Bind(b.MouseLeave, function() Tw(b, { BackgroundTransparency = 1 }, 0.15) Tw(ic, { ImageColor3 = Theme.SubText }, 0.15) end)
        return b
    end
    local closeB = topBtn(-10, "x", "x")
    local minB = topBtn(-38, "minus", "-")
    local folderB = topBtn(-66, "folder-cog", "F")
    Bind(minB.MouseButton1Click, function() self:Toggle(false) end)
    Bind(closeB.MouseButton1Click, function()
        self:Dialog({ Title = "Unload UI", Content = "This will remove the interface and disconnect everything.", Confirm = "Unload", Cancel = "Cancel",
            Callback = function(v) if v then task.delay(0.3, function() self:Destroy() end) end end })
    end)

    -- search bar (system 20) ---------------------------------------------------------------
    local sw = New("Frame", { Parent = Top, AnchorPoint = Vector2.new(1, .5), Position = UDim2.new(1, -98, .5, 0), Size = UDim2.fromOffset(140, 24), BackgroundColor3 = Theme.Surface2, ZIndex = 4 })
    Corner(sw, 6) local sst = Stroke(sw, Theme.Stroke, 1)
    local sIcon = New("ImageLabel", { Parent = sw, Position = UDim2.fromOffset(7, 6), Size = UDim2.fromOffset(12, 12), ImageColor3 = Theme.SubText })
    if not SetIcon(sIcon, "search") then sIcon.Visible = false end
    self.SearchBox = New("TextBox", { Parent = sw, Position = UDim2.fromOffset(sIcon.Visible and 24 or 8, 0), Size = UDim2.new(1, -30, 1, 0), PlaceholderText = "Search...",
        PlaceholderColor3 = Theme.SubText, Text = "", TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left })
    Bind(self.SearchBox.Focused, function() FX.FocusStroke(sw, true) end)
    Bind(self.SearchBox.FocusLost, function() FX.FocusStroke(sw, false) end)
    Bind(self.SearchBox:GetPropertyChangedSignal("Text"), function() self:_applySearch() end)

    -- sidebar -------------------------------------------------------------------------------------
    local Side = New("Frame", { Parent = Main, Position = UDim2.fromOffset(0, 40), Size = UDim2.new(0, 140, 1, -40), BackgroundColor3 = Theme.Surface })
    New("Frame", { Parent = Side, AnchorPoint = Vector2.new(1, 0), Position = UDim2.fromScale(1, 0), Size = UDim2.new(0, 1, 1, 0), BackgroundColor3 = Theme.Stroke })
    self.TabList = New("ScrollingFrame", { Parent = Side, Size = UDim2.new(1, 0, 1, 0), CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y, ScrollBarThickness = 0 })
    List(self.TabList, 4) Pad(self.TabList, 6, 8, 6, 8)
    self.Indicator = New("Frame", { Parent = Side, Position = UDim2.fromOffset(0, 14), Size = UDim2.fromOffset(3, 18), ZIndex = 3 })
    Acc(self.Indicator, "BackgroundColor3") Corner(self.Indicator, 3)
    self.Content = New("Frame", { Parent = Main, BackgroundTransparency = 1, Position = UDim2.fromOffset(148, 48), Size = UDim2.new(1, -156, 1, -56) })

    -- notifications container ------------------------------------------------------------------------
    self.NotifHolder = New("Frame", { Parent = gui, AnchorPoint = Vector2.new(1, 1), Position = UDim2.new(1, -16, 1, -16), Size = UDim2.fromOffset(280, 500), BackgroundTransparency = 1 })
    local nl = List(self.NotifHolder, 8, Enum.FillDirection.Vertical, Enum.VerticalAlignment.Bottom, Enum.HorizontalAlignment.Right)

    -- folder button + panel (system 21) -------------------------------------------------------------
    local FolderBtn, fbHit = folderB, folderB
    self.FolderBtn = FolderBtn
    AttachTip(fbHit, "Config folders")
    Bind(fbHit.MouseEnter, function() FX.HoverGlow(sw, false) end)

    local Panel = New("CanvasGroup", { Parent = Root, AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -66, 0, 44), Size = UDim2.fromOffset(210, 236), BackgroundColor3 = Theme.Surface, Visible = false, GroupTransparency = 1, ZIndex = 10 })
    Corner(Panel, 10) Stroke(Panel, Theme.Stroke, 1)
    self.FolderPanel = Panel
    New("TextLabel", { Parent = Panel, Position = UDim2.fromOffset(12, 8), Size = UDim2.new(1, -60, 0, 22), Text = "Config Folders", Font = Enum.Font.GothamBold })
    local addB = New("TextButton", { Parent = Panel, AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -10, 0, 8), Size = UDim2.fromOffset(24, 24), BackgroundTransparency = 0,
        BackgroundColor3 = Theme.Surface2, ClipsDescendants = true })
    Corner(addB, 6) Stroke(addB, Theme.Stroke, 1) MakeIcon(addB, "folder-plus", 14, Theme.Text, "+")
    AttachTip(addB, "New folder")
    local inputRow = New("Frame", { Parent = Panel, Position = UDim2.fromOffset(10, 38), Size = UDim2.new(1, -20, 0, 0), BackgroundTransparency = 1, ClipsDescendants = true })
    local nameBox = New("TextBox", { Parent = inputRow, Size = UDim2.new(1, -34, 0, 26), BackgroundTransparency = 0, BackgroundColor3 = Theme.Surface2, PlaceholderText = "Folder name...",
        PlaceholderColor3 = Theme.SubText, Text = "", TextSize = 11 })
    Corner(nameBox, 6) Pad(nameBox, 8, 0, 8, 0) Stroke(nameBox, Theme.Stroke, 1)
    local okB = New("TextButton", { Parent = inputRow, AnchorPoint = Vector2.new(1, 0), Position = UDim2.fromScale(1, 0), Size = UDim2.fromOffset(28, 26), BackgroundTransparency = 0,
        BackgroundColor3 = Theme.Accent, ClipsDescendants = true })
    Acc(okB, "BackgroundColor3") Corner(okB, 6) MakeIcon(okB, "check", 14, Color3.new(1, 1, 1), "OK")
    local listFrame = New("ScrollingFrame", { Parent = Panel, Position = UDim2.fromOffset(10, 42), Size = UDim2.new(1, -20, 1, -52), CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y, ScrollBarThickness = 2 })
    List(listFrame, 5) FX.StyledScrollbar(listFrame)
    local emptyLbl = New("TextLabel", { Parent = Panel, Position = UDim2.fromOffset(10, 90), Size = UDim2.new(1, -20, 0, 30), Text = "No folders yet", TextColor3 = Theme.SubText, TextXAlignment = Enum.TextXAlignment.Center })
    local inputOpen = false
    local function setInput(v)
        inputOpen = v
        Tw(inputRow, { Size = UDim2.new(1, -20, 0, v and 26 or 0) }, 0.3, EQT)
        Tw(listFrame, { Position = UDim2.fromOffset(10, v and 72 or 42), Size = UDim2.new(1, -20, 1, v and -82 or -52) }, 0.3, EQT)
        if v then nameBox:CaptureFocus() end
    end
    local function refresh()
        for _, ch in ipairs(listFrame:GetChildren()) do if ch:IsA("Frame") then ch:Destroy() end end
        local names = self:ListFolders()
        emptyLbl.Visible = #names == 0
        for i, n in ipairs(names) do
            local row = New("Frame", { Parent = listFrame, Size = UDim2.new(1, -4, 0, 32), BackgroundColor3 = Theme.Surface2, LayoutOrder = i, ClipsDescendants = true })
            Corner(row, 7) Stroke(row, Theme.Stroke, 1)
            local fi = New("Frame", { Parent = row, BackgroundTransparency = 1, Position = UDim2.fromOffset(6, 0), Size = UDim2.fromOffset(18, 32) })
            MakeIcon(fi, "folder", 14, Theme.SubText, "#")
            New("TextLabel", { Parent = row, Position = UDim2.fromOffset(28, 0), Size = UDim2.new(1, -90, 1, 0), Text = n, TextTruncate = Enum.TextTruncate.AtEnd })
            local function rb(x, icon, fb, col)
                local b = New("TextButton", { Parent = row, AnchorPoint = Vector2.new(1, .5), Position = UDim2.new(1, x, .5, 0), Size = UDim2.fromOffset(24, 24), BackgroundTransparency = 1,
                    BackgroundColor3 = col, ClipsDescendants = true })
                Corner(b, 6)
                local ic = MakeIcon(b, icon, 14, col, fb)
                Bind(b.MouseEnter, function() Tw(b, { BackgroundTransparency = 0.8 }, 0.15) Tw(GetScale(b), { Scale = 1.1 }, 0.15) end)
                Bind(b.MouseLeave, function() Tw(b, { BackgroundTransparency = 1 }, 0.15) Tw(GetScale(b), { Scale = 1 }, 0.15) end)
                return b
            end
            local apply = rb(-34, "check", "V", Theme.Success) -- Lucide check
            local del = rb(-6, "trash-2", "X", Theme.Danger)   -- Lucide trash
            AttachTip(apply, "Apply folder") AttachTip(del, "Delete folder")
            Bind(apply.MouseButton1Click, function()
                FX.Ripple(apply)
                local ok = self:LoadFolder(n)
                self:Notify({ Title = ok and "Config loaded" or "Load failed", Content = n, Type = ok and "success" or "error", Icon = ok and "check" or nil })
            end)
            Bind(del.MouseButton1Click, function()
                self:Dialog({ Title = "Delete folder", Content = "Delete \"" .. n .. "\" permanently?", Confirm = "Delete", Cancel = "Cancel", Callback = function(v)
                    if v then
                        self:DeleteFolder(n) refresh()
                        self:Notify({ Title = "Folder deleted", Content = n, Type = "warn", Icon = "trash-2" })
                    end
                end })
            end)
            row.BackgroundTransparency = 1
            Tw(row, { BackgroundTransparency = 0 }, 0.35)
        end
    end
    self.RefreshFolders = refresh
    local function create()
        local n = nameBox.Text:gsub("[^%w_%-]", "")
        if n == "" then ANIM.Shake(nameBox) return end
        self:SaveFolder(n)
        nameBox.Text = "" setInput(false) refresh()
        self:Notify({ Title = "Folder created", Content = "Settings saved in \"" .. n .. "\"", Type = "success", Icon = "folder-check" })
    end
    Bind(okB.MouseButton1Click, function() FX.Ripple(okB) create() end)
    Bind(nameBox.FocusLost, function(enter) if enter then create() end end)
    Bind(addB.MouseButton1Click, function() FX.Ripple(addB) setInput(not inputOpen) end)
    Bind(fbHit.MouseButton1Click, function()
        FX.Ripple(fbHit)
        if not self.FolderOpen then refresh() end
        self:_folderPanel(not self.FolderOpen)
    end)

    -- floating toggle button (independent & draggable) ----------------------------------------------
    local Float = New("CanvasGroup", { Name = "Float", Parent = gui, Position = UDim2.new(0, 24, 0.5, -22), Size = UDim2.fromOffset(44, 44), BackgroundTransparency = 1, ZIndex = 20 })
    Corner(Float, 12)
    Stroke(Float, Color3.fromRGB(0, 0, 0), 2)
    MakeIcon(Float, cfg.FloatIcon or "layout-grid", 20, Theme.Text, "≡")
    self.FloatBtn = Float
    local fh = New("TextButton", { Parent = Float, Size = UDim2.fromScale(1, 1), ZIndex = 21 })
    Draggable(fh, Float, function() FX.Ripple(Float) self:Toggle() end, nil)
    AttachTip(fh, "Toggle UI")
    ANIM.FloatPulse(Float, 0)

    -- keyboard shortcut -------------------------------------------------------------------------------
    self.Keybind = cfg.Keybind or Enum.KeyCode.RightControl
    Bind(UIS.InputBegan, function(i, gp)
        if gp or not self.Authed then return end
        if i.KeyCode == self.Keybind then self:Toggle() end
    end)

    -- startup: intro -> (key screen) -> window ---------------------------------------------------------
    local function startUI()
        if cfg.KeySystem and cfg.KeySystem.Enabled then
            self.Authed = false
            self:_keyScreen(cfg.KeySystem)
        else
            self.Authed = true self.Open = true
            Root.Visible = true Float.Visible = true
            ANIM.WindowOpen(Root, Main)
        end
        if cfg.Watermark then self:Watermark(type(cfg.Watermark) == "table" and cfg.Watermark or { Name = cfg.Title }) end
    end
    Root.Visible = false Float.Visible = false self.Open = false self.Authed = false
    if cfg.Intro == false then
        startUI()
    else
        -- INTRO: name appears, waits 1s, a hidden gradient sweeps first letter -> last letter,
        -- then the name grows while fading out; when fully faded the UI opens.
        local text = tostring(cfg.IntroText or cfg.Title or "DarkUI")
        local layer = New("Frame", { Parent = gui, Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, ZIndex = 100 })
        local holder = New("Frame", { Parent = layer, AnchorPoint = Vector2.new(.5, .5), Position = UDim2.fromScale(.5, .5), Size = UDim2.fromOffset(700, 90), BackgroundTransparency = 1 })
        local sc = New("UIScale", { Parent = holder })
        local function mk(col)
            return New("TextLabel", { Parent = holder, Size = UDim2.fromScale(1, 1), Text = text, Font = Enum.Font.GothamBold, TextSize = 46,
                TextColor3 = col, TextXAlignment = Enum.TextXAlignment.Center, TextTransparency = 1 })
        end
        local base = mk(Color3.fromRGB(80, 80, 92))
        local over = mk(Color3.new(1, 1, 1))
        local grad = New("UIGradient", { Parent = over, Color = ColorSequence.new(Theme.Accent, Color3.fromRGB(0, 210, 255)), Transparency = NumberSequence.new(1) })
        local function reveal(p)
            if p <= 0 then grad.Transparency = NumberSequence.new(1)
            elseif p >= 1 then grad.Transparency = NumberSequence.new(0)
            else
                local a = math.clamp(p, 0.001, 0.96)
                grad.Transparency = NumberSequence.new({ NumberSequenceKeypoint.new(0, 0), NumberSequenceKeypoint.new(a, 0),
                    NumberSequenceKeypoint.new(a + 0.03, 1), NumberSequenceKeypoint.new(1, 1) })
            end
        end
        Tw(base, { TextTransparency = 0 }, 0.5)
        over.TextTransparency = 0
        task.delay(1.5, function() -- 0.5s fade-in + 1s wait
            if not layer.Parent then return end
            local t = 0
            Loop(function(dt)
                t = t + dt
                local a = math.min(t / 1.2, 1)
                reveal(TweenService:GetValue(a, Enum.EasingStyle.Quad, Enum.EasingDirection.InOut))
                if a >= 1 then
                    task.delay(0.15, function()
                        if not layer.Parent then return end
                        Tw(sc, { Scale = 2.6 }, 1.1, EQT, ED.In)
                        Tw(base, { TextTransparency = 1 }, 1.1, Enum.EasingStyle.Sine)
                        Tw(over, { TextTransparency = 1 }, 1.1, Enum.EasingStyle.Sine).Completed:Once(function()
                            layer:Destroy()
                            startUI()
                        end)
                    end)
                    return true
                end
            end)
        end)
    end
    return self
end


return Library
