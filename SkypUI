--!nonstrict
-- SkypUI single-file bundle (generated from the modular sources; put in ONE ModuleScript named SkypUI)
local sources = {}

sources["__root"] = function(script, require)
--!nonstrict
-- SkypUI (ModuleScript) - entry point. Place in ReplicatedStorage and require it from a LocalScript.
-- Children expected: Core/, Components/, Modules/, Themes/
local SkypUI = { Version = "1.0.0", Windows = {} }

local ThemeManager = require(script.Core.ThemeManager)
local ConfigManager = require(script.Modules.ConfigManager)
local Notification = require(script.Modules.Notification)
local Extras = require(script.Modules.Extras)
local Window = require(script.Core.Window)

ThemeManager.LoadFolder(script.Themes)
SkypUI.StorageAdapters = ConfigManager.Adapters

function SkypUI:CreateWindow(opts)
	local ok, result = pcall(Window.new, self, opts)
	if not ok then
		error("[SkypUI] CreateWindow failed: " .. tostring(result), 2)
	end
	table.insert(self.Windows, result)
	result.Maid:Give(function()
		local index = table.find(self.Windows, result)
		if index then
			table.remove(self.Windows, index)
		end
	end)
	return result
end

function SkypUI:Notify(opts) return Notification.Notify(opts) end
function SkypUI:SetTheme(name) return ThemeManager.SetTheme(name) end
function SkypUI:GetThemes() return ThemeManager.GetThemes() end
function SkypUI:CreateTheme(name, colors) return ThemeManager.CreateTheme(name, colors) end
function SkypUI:CreateLoading(opts) return Extras.CreateLoading(opts) end

function SkypUI:Destroy()
	for _, window in ipairs(table.clone(self.Windows)) do
		window:Destroy()
	end
	Notification.Destroy()
end

return SkypUI
end

sources["Components/Base"] = function(script, require)
--!nonstrict
-- SkypUI/Components/Base (ModuleScript): shared "row" used by every component
-- Layout: Frame (outer) -> Header (text on the left, widget area `Right` on the right) + Body (expandable area below)
local Root = script.Parent.Parent
local Util = require(Root.Modules.Util)
local ThemeManager = require(Root.Core.ThemeManager)

local Base = {}

-- section: Section object, opts: component options, kind: string, rightWidth: px reserved for the right widget,
-- clickable: adds a full-row transparent button (`base.Click`)
function Base.Create(section, opts, kind, rightWidth, clickable)
	rightWidth = rightWidth or 0
	local window = section.Window
	local maid = Util.Maid.new()
	window.Maid:Give(maid)

	local name = tostring(opts.Name or opts.Title or kind)
	local description = tostring(opts.Description or opts.Desc or "")

	local outer = Util.Create("Frame", {
		Name = kind,
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		LayoutOrder = section:_NextOrder(),
		Parent = section.Container,
	})
	ThemeManager.Bind(outer, { BackgroundColor3 = "Panel" })
	Util.Corner(outer, 10)
	local stroke = Util.Stroke(outer, 1)
	ThemeManager.Bind(stroke, { Color = "Stroke" })
	Util.List(outer, 0)

	local header = Util.Create("Frame", {
		Name = "Header",
		BackgroundTransparency = 1,
		Size = UDim2.new(1, 0, 0, 40),
		AutomaticSize = Enum.AutomaticSize.Y,
		LayoutOrder = 1,
		Parent = outer,
	})
	local content = Util.Create("Frame", {
		Name = "Content",
		BackgroundTransparency = 1,
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		Parent = header,
	})
	Util.Padding(content, 10, 14, 10, 14)

	local textFrame = Util.Create("Frame", {
		Name = "Text",
		BackgroundTransparency = 1,
		Size = UDim2.new(1, rightWidth > 0 and -(rightWidth + 10) or 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		Parent = content,
	})
	Util.List(textFrame, 0)
	local title = Util.Create("TextLabel", {
		Name = "Title",
		Text = name,
		Size = UDim2.new(1, 0, 0, 24),
		Font = Enum.Font.GothamMedium,
		TextSize = 14,
		TextXAlignment = Enum.TextXAlignment.Left,
		TextTruncate = Enum.TextTruncate.AtEnd,
		LayoutOrder = 1,
		Parent = textFrame,
	})
	ThemeManager.Bind(title, { TextColor3 = "Text" })
	local desc = Util.Create("TextLabel", {
		Name = "Description",
		Text = description,
		Visible = description ~= "",
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		TextSize = 12,
		TextWrapped = true,
		TextXAlignment = Enum.TextXAlignment.Left,
		TextYAlignment = Enum.TextYAlignment.Top,
		LayoutOrder = 2,
		Parent = textFrame,
	})
	ThemeManager.Bind(desc, { TextColor3 = "SubText" })

	local right = Util.Create("Frame", {
		Name = "Right",
		BackgroundTransparency = 1,
		Visible = rightWidth > 0,
		AnchorPoint = Vector2.new(1, 0.5),
		Position = UDim2.fromScale(1, 0.5),
		Size = UDim2.fromOffset(rightWidth, 28),
		Parent = content,
	})
	local body = Util.Create("Frame", {
		Name = "Body",
		BackgroundTransparency = 1,
		ClipsDescendants = true,
		Size = UDim2.new(1, 0, 0, 0),
		LayoutOrder = 2,
		Parent = outer,
	})

	local click
	if clickable then
		click = Util.Create("TextButton", {
			Name = "Click",
			Text = "",
			BackgroundTransparency = 1,
			Size = UDim2.fromScale(1, 1),
			ZIndex = 3,
			Parent = header,
		})
	end

	local entry = { Frame = outer, Name = name, Description = description, Section = section }
	section.Tab:_RegisterElement(entry)
	local target = click or header
	if opts.Tooltip then
		window.Tooltip.Attach(target, opts.Tooltip)
	end
	if opts.ContextMenu then
		window:AttachContextMenu(target, opts.ContextMenu)
	end

	return {
		Frame = outer, Header = header, Right = right, Body = body, Click = click,
		Title = title, Desc = desc, Stroke = stroke, Maid = maid, Entry = entry, Name = name,
	}
end

-- Adds the methods every element shares and registers savable elements in the Config manager
function Base.Finalize(section, opts, base, obj, savable)
	local window = section.Window
	obj.Frame = base.Frame
	obj.Section = section

	function obj:SetName(text)
		base.Title.Text = tostring(text)
		base.Entry.Name = tostring(text)
	end
	function obj:SetDescription(text)
		text = tostring(text or "")
		base.Desc.Text = text
		base.Desc.Visible = text ~= ""
		base.Entry.Description = text
	end
	function obj:SetVisible(visible)
		base.Entry.UserHidden = not visible
		section.Tab:_ApplyFilter(window.Query)
	end
	function obj:Destroy()
		section.Tab:_UnregisterElement(base.Entry)
		if self.Flag then
			window.Config:Unregister(self.Flag)
		end
		base.Maid:Clean()
		base.Frame:Destroy()
	end

	if savable and opts.Save ~= false then
		obj.Flag = window.Config:Register(opts.Flag or base.Name, obj)
	end
	return obj
end

return Base
end

sources["Components/Button"] = function(script, require)
--!nonstrict
-- SkypUI/Components/Button (ModuleScript)
local Root = script.Parent.Parent
local Util = require(Root.Modules.Util)
local Animation = require(Root.Modules.Animation)
local ThemeManager = require(Root.Core.ThemeManager)
local Base = require(script.Parent.Base)

local Button = {}

function Button.Create(section, opts)
	local base = Base.Create(section, opts, "Button", 20, true)
	local obj = { Type = "Button" }
	local callback = opts.Callback
	local label = "Button '" .. tostring(base.Name) .. "'"

	local arrow = Util.Create("TextLabel", {
		Size = UDim2.fromScale(1, 1),
		Text = "›",
		TextSize = 24,
		Font = Enum.Font.GothamBold,
		TextXAlignment = Enum.TextXAlignment.Right,
		Parent = base.Right,
	})
	ThemeManager.Bind(arrow, { TextColor3 = "Accent" })

	Animation.Hover(base.Click, base.Frame, ThemeManager, "Panel", "PanelHover", "Stroke", base.Maid)
	base.Maid:Give(base.Click.Activated:Connect(function()
		Util.Safe(label, callback)
	end))

	function obj:Fire() Util.Safe(label, callback) end
	function obj:SetCallback(fn) callback = fn end
	return Base.Finalize(section, opts, base, obj, false)
end

return Button
end

sources["Components/ColorPicker"] = function(script, require)
--!nonstrict
-- SkypUI/Components/ColorPicker (ModuleScript): HSV square + hue bar + RGB / HEX boxes
local Root = script.Parent.Parent
local Util = require(Root.Modules.Util)
local Animation = require(Root.Modules.Animation)
local ThemeManager = require(Root.Core.ThemeManager)
local Base = require(script.Parent.Base)

local ColorPicker = {}

local function sameColor(a, b)
	return math.abs(a.R - b.R) < 0.002 and math.abs(a.G - b.G) < 0.002 and math.abs(a.B - b.B) < 0.002
end

function ColorPicker.Create(section, opts)
	local base = Base.Create(section, opts, "ColorPicker", 40, true)
	local default = typeof(opts.Default) == "Color3" and opts.Default or Color3.fromRGB(56, 189, 248)
	local color = default
	local h, s, v = color:ToHSV()
	local obj = { Type = "ColorPicker", Default = default }
	local callback = opts.Callback
	local label = "ColorPicker '" .. tostring(base.Name) .. "'"
	local open = false

	local swatch = Util.Create("Frame", {
		Size = UDim2.fromOffset(36, 22),
		AnchorPoint = Vector2.new(1, 0.5),
		Position = UDim2.fromScale(1, 0.5),
		BackgroundColor3 = color,
		Parent = base.Right,
	})
	Util.Corner(swatch, 6)
	ThemeManager.Bind(Util.Stroke(swatch, 1), { Color = "Stroke" })

	local pad = Util.Create("Frame", {
		BackgroundTransparency = 1,
		Position = UDim2.fromOffset(12, 4),
		Size = UDim2.new(1, -24, 0, 130),
		Parent = base.Body,
	})

	-- Saturation / Value square
	local sv = Util.Create("Frame", {
		Name = "SV",
		Size = UDim2.fromOffset(130, 130),
		BackgroundColor3 = Color3.fromHSV(h, 1, 1),
		Active = true,
		Parent = pad,
	})
	Util.Corner(sv, 6)
	local white = Util.Create("Frame", { Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(1, 1, 1), Parent = sv })
	Util.Corner(white, 6)
	Util.Create("UIGradient", { Transparency = NumberSequence.new(0, 1), Parent = white })
	local black = Util.Create("Frame", { Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(0, 0, 0), Parent = sv })
	Util.Corner(black, 6)
	Util.Create("UIGradient", { Rotation = 90, Transparency = NumberSequence.new(1, 0), Parent = black })
	local svKnob = Util.Create("Frame", {
		Size = UDim2.fromOffset(12, 12),
		AnchorPoint = Vector2.new(0.5, 0.5),
		BackgroundTransparency = 1,
		Parent = sv,
	})
	Util.Corner(svKnob, 6)
	Util.Create("UIStroke", { Color = Color3.new(1, 1, 1), Thickness = 2, Parent = svKnob })

	-- Hue bar
	local hueBar = Util.Create("Frame", {
		Name = "Hue",
		Position = UDim2.fromOffset(142, 0),
		Size = UDim2.fromOffset(16, 130),
		BackgroundColor3 = Color3.new(1, 1, 1),
		Active = true,
		Parent = pad,
	})
	Util.Corner(hueBar, 6)
	Util.Create("UIGradient", {
		Rotation = 90,
		Color = ColorSequence.new({
			ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 0, 0)),
			ColorSequenceKeypoint.new(1 / 6, Color3.fromRGB(255, 255, 0)),
			ColorSequenceKeypoint.new(2 / 6, Color3.fromRGB(0, 255, 0)),
			ColorSequenceKeypoint.new(3 / 6, Color3.fromRGB(0, 255, 255)),
			ColorSequenceKeypoint.new(4 / 6, Color3.fromRGB(0, 0, 255)),
			ColorSequenceKeypoint.new(5 / 6, Color3.fromRGB(255, 0, 255)),
			ColorSequenceKeypoint.new(1, Color3.fromRGB(255, 0, 0)),
		}),
		Parent = hueBar,
	})
	local hueKnob = Util.Create("Frame", {
		Size = UDim2.new(1, 4, 0, 6),
		AnchorPoint = Vector2.new(0.5, 0.5),
		BackgroundColor3 = Color3.new(1, 1, 1),
		Parent = hueBar,
	})
	Util.Corner(hueKnob, 3)
	Util.Create("UIStroke", { Color = Color3.new(0, 0, 0), Thickness = 1, Transparency = 0.5, Parent = hueKnob })

	-- RGB / HEX boxes
	local function makeBox(y, placeholder)
		local box = Util.Create("TextBox", {
			Position = UDim2.fromOffset(170, y),
			Size = UDim2.fromOffset(80, 28),
			Text = "",
			PlaceholderText = placeholder,
			ClearTextOnFocus = false,
			TextSize = 13,
			Parent = pad,
		})
		ThemeManager.Bind(box, { BackgroundColor3 = "Background", TextColor3 = "Text", PlaceholderColor3 = "SubText" })
		Util.Corner(box, 6)
		ThemeManager.Bind(Util.Stroke(box, 1), { Color = "Stroke" })
		return box
	end
	local rBox, gBox, bBox, hexBox = makeBox(0, "R"), makeBox(34, "G"), makeBox(68, "B"), makeBox(102, "#HEX")

	local function refresh()
		color = Color3.fromHSV(h, s, v)
		sv.BackgroundColor3 = Color3.fromHSV(h, 1, 1)
		svKnob.Position = UDim2.fromScale(s, 1 - v)
		hueKnob.Position = UDim2.fromScale(0.5, h)
		swatch.BackgroundColor3 = color
		local r, g, b = math.round(color.R * 255), math.round(color.G * 255), math.round(color.B * 255)
		if not rBox:IsFocused() then rBox.Text = tostring(r) end
		if not gBox:IsFocused() then gBox.Text = tostring(g) end
		if not bBox:IsFocused() then bBox.Text = tostring(b) end
		if not hexBox:IsFocused() then hexBox.Text = string.format("#%02X%02X%02X", r, g, b) end
	end
	refresh()

	local function setColor(newColor, silent)
		if sameColor(newColor, color) then
			return
		end
		h, s, v = newColor:ToHSV()
		refresh()
		if not silent then
			Util.Safe(label, callback, color)
		end
	end

	Util.BindDrag(sv, base.Maid, section.Tab.Page, function(position)
		local rel = (position - sv.AbsolutePosition) / Vector2.new(math.max(sv.AbsoluteSize.X, 1), math.max(sv.AbsoluteSize.Y, 1))
		s = math.clamp(rel.X, 0, 1)
		v = 1 - math.clamp(rel.Y, 0, 1)
		refresh()
		Util.Safe(label, callback, color)
	end)
	Util.BindDrag(hueBar, base.Maid, section.Tab.Page, function(position)
		h = math.clamp((position.Y - hueBar.AbsolutePosition.Y) / math.max(hueBar.AbsoluteSize.Y, 1), 0, 1)
		refresh()
		Util.Safe(label, callback, color)
	end)

	local function commitRGB()
		local r, g, b = tonumber(rBox.Text), tonumber(gBox.Text), tonumber(bBox.Text)
		if r and g and b then
			setColor(Color3.fromRGB(math.clamp(math.floor(r), 0, 255), math.clamp(math.floor(g), 0, 255), math.clamp(math.floor(b), 0, 255)), false)
		end
		refresh()
	end
	for _, box in ipairs({ rBox, gBox, bBox }) do
		base.Maid:Give(box.FocusLost:Connect(commitRGB))
	end
	base.Maid:Give(hexBox.FocusLost:Connect(function()
		local hex = (hexBox.Text:gsub("#", "")):upper()
		if hex:match("^%x%x%x%x%x%x$") then
			setColor(Color3.fromRGB(tonumber(hex:sub(1, 2), 16), tonumber(hex:sub(3, 4), 16), tonumber(hex:sub(5, 6), 16)), false)
		end
		refresh()
	end))

	Animation.Hover(base.Click, base.Frame, ThemeManager, "Panel", "PanelHover", nil, base.Maid)
	base.Maid:Give(base.Click.Activated:Connect(function()
		open = not open
		Animation.Tween(base.Body, { Size = UDim2.new(1, 0, 0, open and 142 or 0) }, Animation.Normal)
	end))

	function obj:Set(value, silent)
		if typeof(value) == "Color3" then
			setColor(value, silent)
		end
	end
	function obj:Get() return color end
	return Base.Finalize(section, opts, base, obj, true)
end

return ColorPicker
end

sources["Components/Divider"] = function(script, require)
--!nonstrict
-- SkypUI/Components/Divider (ModuleScript): horizontal separator
local Root = script.Parent.Parent
local Util = require(Root.Modules.Util)
local ThemeManager = require(Root.Core.ThemeManager)

local Divider = {}

function Divider.Create(section, opts)
	local frame = Util.Create("Frame", {
		Name = "Divider",
		BackgroundTransparency = 1,
		Size = UDim2.new(1, 0, 0, 10),
		LayoutOrder = section:_NextOrder(),
		Parent = section.Container,
	})
	local line = Util.Create("Frame", {
		Size = UDim2.new(1, 0, 0, 1),
		AnchorPoint = Vector2.new(0, 0.5),
		Position = UDim2.fromScale(0, 0.5),
		Parent = frame,
	})
	ThemeManager.Bind(line, { BackgroundColor3 = "Stroke" })

	local entry = { Frame = frame, Name = "", NoSearch = true, Section = section }
	section.Tab:_RegisterElement(entry)

	local obj = { Type = "Divider", Frame = frame }
	function obj:Destroy()
		section.Tab:_UnregisterElement(entry)
		frame:Destroy()
	end
	return obj
end

return Divider
end

sources["Components/Dropdown"] = function(script, require)
--!nonstrict
-- SkypUI/Components/Dropdown (ModuleScript): single or multi select
local Root = script.Parent.Parent
local Util = require(Root.Modules.Util)
local Animation = require(Root.Modules.Animation)
local ThemeManager = require(Root.Core.ThemeManager)
local Base = require(script.Parent.Base)

local Dropdown = {}

function Dropdown.Create(section, opts)
	local multi = opts.Multi == true or opts.MultiSelect == true
	local options = {}
	for _, option in ipairs(opts.Options or {}) do
		table.insert(options, tostring(option))
	end
	local selected = {} -- set: [optionName] = true
	local callback = opts.Callback
	local base = Base.Create(section, opts, "Dropdown", 170, true)
	local obj = { Type = "Dropdown" }
	local label = "Dropdown '" .. tostring(base.Name) .. "'"

	local valueLabel = Util.Create("TextLabel", {
		Size = UDim2.new(1, -22, 1, 0),
		TextSize = 13,
		TextXAlignment = Enum.TextXAlignment.Right,
		TextTruncate = Enum.TextTruncate.AtEnd,
		Parent = base.Right,
	})
	ThemeManager.Bind(valueLabel, { TextColor3 = "SubText" })
	local arrow = Util.Create("TextLabel", {
		AnchorPoint = Vector2.new(1, 0.5),
		Position = UDim2.fromScale(1, 0.5),
		Size = UDim2.fromOffset(16, 16),
		Text = "▾",
		TextSize = 16,
		Parent = base.Right,
	})
	ThemeManager.Bind(arrow, { TextColor3 = "Accent" })

	local list = Util.Create("ScrollingFrame", {
		Position = UDim2.fromOffset(8, 0),
		Size = UDim2.new(1, -16, 1, -8),
		ScrollBarThickness = 3,
		CanvasSize = UDim2.new(),
		AutomaticCanvasSize = Enum.AutomaticSize.Y,
		ScrollingDirection = Enum.ScrollingDirection.Y,
		Parent = base.Body,
	})
	ThemeManager.Bind(list, { ScrollBarImageColor3 = "Accent" })
	Util.List(list, 2)

	local open = false
	local buttons = {}

	local function selectedArray()
		local result = {}
		for _, name in ipairs(options) do
			if selected[name] then
				table.insert(result, name)
			end
		end
		return result
	end
	local function display()
		local array = selectedArray()
		valueLabel.Text = #array > 0 and table.concat(array, ", ") or tostring(opts.Placeholder or "None")
	end
	local function styleOptions()
		for name, b in pairs(buttons) do
			local on = selected[name] == true
			b.TextColor3 = ThemeManager.Get(on and "Accent" or "Text")
			b.Check.Visible = on
			b.Check.TextColor3 = ThemeManager.Get("Accent")
		end
	end
	base.Maid:Give(ThemeManager.Observe(styleOptions))
	local function fire()
		local array = selectedArray()
		Util.Safe(label, callback, multi and array or array[1])
	end
	local function bodyHeight()
		return math.min(math.max(#options, 1) * 30 + 8, 170)
	end
	local function setOpen(value)
		open = value
		Animation.Tween(base.Body, { Size = UDim2.new(1, 0, 0, value and bodyHeight() or 0) }, Animation.Normal)
		Animation.Tween(arrow, { Rotation = value and 180 or 0 }, Animation.Normal)
	end

	local function build()
		for _, b in pairs(buttons) do
			b:Destroy()
		end
		buttons = {}
		for index, name in ipairs(options) do
			local b = Util.Create("TextButton", {
				Name = name,
				Text = name,
				Size = UDim2.new(1, 0, 0, 28),
				TextSize = 13,
				TextXAlignment = Enum.TextXAlignment.Left,
				BackgroundTransparency = 1,
				LayoutOrder = index,
				Parent = list,
			})
			ThemeManager.Bind(b, { BackgroundColor3 = "PanelHover" })
			Util.Corner(b, 6)
			Util.Padding(b, 0, 28, 0, 10)
			local check = Util.Create("TextLabel", {
				Name = "Check",
				Text = "✓",
				Size = UDim2.fromOffset(18, 28),
				AnchorPoint = Vector2.new(1, 0),
				Position = UDim2.new(1, 22, 0, 0),
				TextSize = 14,
				Font = Enum.Font.GothamBold,
				Visible = false,
				Parent = b,
			})
			b.MouseEnter:Connect(function()
				Animation.Tween(b, { BackgroundTransparency = 0 }, Animation.Fast)
			end)
			b.MouseLeave:Connect(function()
				Animation.Tween(b, { BackgroundTransparency = 1 }, Animation.Fast)
			end)
			b.Activated:Connect(function()
				if multi then
					selected[name] = not selected[name] or nil
				elseif selected[name] then
					if opts.AllowNone then
						selected = {}
					end
				else
					selected = { [name] = true }
				end
				display()
				styleOptions()
				fire()
				if not multi then
					setOpen(false)
				end
			end)
			buttons[name] = b
		end
		styleOptions()
	end
	build()

	Animation.Hover(base.Click, base.Frame, ThemeManager, "Panel", "PanelHover", nil, base.Maid)
	base.Maid:Give(base.Click.Activated:Connect(function()
		setOpen(not open)
	end))

	function obj:Set(value, silent)
		local new = {}
		local function add(v)
			v = tostring(v)
			if table.find(options, v) then
				new[v] = true
			end
		end
		if type(value) == "table" then
			for _, v in ipairs(value) do add(v) end
		elseif value ~= nil then
			add(value)
		end
		if not multi then
			local first
			for _, name in ipairs(options) do
				if new[name] then first = name break end
			end
			new = first and { [first] = true } or {}
		end
		selected = new
		display()
		styleOptions()
		if not silent then
			fire()
		end
	end

	function obj:Get()
		local array = selectedArray()
		if multi then
			return array
		end
		return array[1]
	end

	-- Replace the options list. keepSelection defaults to true (selected items that still exist are kept).
	function obj:Refresh(newOptions, keepSelection)
		if type(newOptions) == "table" then
			options = {}
			for _, option in ipairs(newOptions) do
				table.insert(options, tostring(option))
			end
		end
		local kept = {}
		if keepSelection ~= false then
			for name in pairs(selected) do
				if table.find(options, name) then
					kept[name] = true
				end
			end
		end
		selected = kept
		build()
		display()
		if open then
			setOpen(true)
		end
	end

	local default = opts.Default
	obj.Default = type(default) == "table" and table.clone(default) or default
	obj:Set(default, true)
	return Base.Finalize(section, opts, base, obj, true)
end

return Dropdown
end

sources["Components/Input"] = function(script, require)
--!nonstrict
-- SkypUI/Components/Input (ModuleScript): text box
local Root = script.Parent.Parent
local Util = require(Root.Modules.Util)
local Animation = require(Root.Modules.Animation)
local ThemeManager = require(Root.Core.ThemeManager)
local Base = require(script.Parent.Base)

local Input = {}

function Input.Create(section, opts)
	local base = Base.Create(section, opts, "Input", 170, false)
	local value = tostring(opts.Default or "")
	local obj = { Type = "Input", Default = value }
	local callback = opts.Callback
	local label = "Input '" .. tostring(base.Name) .. "'"

	local box = Util.Create("TextBox", {
		Size = UDim2.fromScale(1, 1),
		Text = value,
		PlaceholderText = tostring(opts.Placeholder or ""),
		ClearTextOnFocus = opts.ClearOnFocus == true,
		TextSize = 13,
		TextXAlignment = Enum.TextXAlignment.Left,
		ClipsDescendants = true,
		Parent = base.Right,
	})
	ThemeManager.Bind(box, { BackgroundColor3 = "Background", TextColor3 = "Text", PlaceholderColor3 = "SubText" })
	Util.Corner(box, 6)
	Util.Padding(box, 0, 8, 0, 8)
	local stroke = Util.Stroke(box, 1)
	ThemeManager.Bind(stroke, { Color = "Stroke" })

	base.Maid:Give(box.Focused:Connect(function()
		Animation.Tween(stroke, { Color = ThemeManager.Get("Accent") }, Animation.Fast)
	end))
	if opts.Numeric then
		base.Maid:Give(box:GetPropertyChangedSignal("Text"):Connect(function()
			local cleaned = box.Text:gsub("[^%d%.%-]", "")
			if cleaned ~= box.Text then
				box.Text = cleaned
			end
		end))
	end
	base.Maid:Give(box.FocusLost:Connect(function()
		Animation.Tween(stroke, { Color = ThemeManager.Get("Stroke") }, Animation.Fast)
		if box.Text ~= value then
			value = box.Text
			Util.Safe(label, callback, value)
		end
	end))

	function obj:Set(text, silent)
		text = tostring(text == nil and "" or text)
		box.Text = text
		if text ~= value then
			value = text
			if not silent then
				Util.Safe(label, callback, value)
			end
		end
	end
	function obj:Get() return value end
	return Base.Finalize(section, opts, base, obj, true)
end

return Input
end

sources["Components/Keybind"] = function(script, require)
--!nonstrict
-- SkypUI/Components/Keybind (ModuleScript)
-- Callback(key) fires when the bound key is pressed. ChangedCallback(key) fires when the binding changes.
-- Keyboard only: touch-only devices cannot press keys, so use a Button for the same action on mobile.
local UserInputService = game:GetService("UserInputService")

local Root = script.Parent.Parent
local Util = require(Root.Modules.Util)
local Animation = require(Root.Modules.Animation)
local ThemeManager = require(Root.Core.ThemeManager)
local Base = require(script.Parent.Base)

local Keybind = {}

local function toKey(value)
	if typeof(value) == "EnumItem" and value.EnumType == Enum.KeyCode then
		return value
	end
	if type(value) == "string" then
		local ok, key = pcall(function() return Enum.KeyCode[value] end)
		if ok and key then
			return key
		end
	end
	return Enum.KeyCode.Unknown
end

function Keybind.Create(section, opts)
	local base = Base.Create(section, opts, "Keybind", 120, false)
	local key = toKey(opts.Default)
	local obj = { Type = "Keybind", Default = key }
	local callback, changed = opts.Callback, opts.ChangedCallback
	local label = "Keybind '" .. tostring(base.Name) .. "'"
	local listening = false

	local button = Util.Create("TextButton", {
		Size = UDim2.fromScale(1, 1),
		TextSize = 13,
		Font = Enum.Font.GothamMedium,
		Parent = base.Right,
	})
	ThemeManager.Bind(button, { BackgroundColor3 = "Background" })
	Util.Corner(button, 6)
	local stroke = Util.Stroke(button, 1)
	ThemeManager.Bind(stroke, { Color = "Stroke" })

	local function render()
		button.Text = listening and "..." or (key == Enum.KeyCode.Unknown and "None" or key.Name)
		button.TextColor3 = ThemeManager.Get(listening and "Accent" or "Text")
		Animation.Tween(stroke, { Color = ThemeManager.Get(listening and "Accent" or "Stroke") }, Animation.Fast)
	end
	render()
	base.Maid:Give(ThemeManager.Observe(render))

	local function set(newKey, silent)
		newKey = toKey(newKey)
		if newKey == key then
			return
		end
		key = newKey
		render()
		if not silent then
			Util.Safe(label .. " (changed)", changed, key)
		end
	end

	base.Maid:Give(button.Activated:Connect(function()
		listening = not listening
		render()
	end))
	base.Maid:Give(UserInputService.InputBegan:Connect(function(input, processed)
		if listening then
			if input.UserInputType ~= Enum.UserInputType.Keyboard then
				return
			end
			listening = false
			if input.KeyCode ~= Enum.KeyCode.Escape then
				set(input.KeyCode == Enum.KeyCode.Backspace and Enum.KeyCode.Unknown or input.KeyCode, false)
			end
			render()
			return
		end
		if processed or key == Enum.KeyCode.Unknown then
			return
		end
		if input.UserInputType == Enum.UserInputType.Keyboard and input.KeyCode == key then
			Util.Safe(label, callback, key)
		end
	end))

	function obj:Set(value, silent) set(value, silent) end
	function obj:Get() return key end
	return Base.Finalize(section, opts, base, obj, true)
end

return Keybind
end

sources["Components/Label"] = function(script, require)
--!nonstrict
-- SkypUI/Components/Label (ModuleScript): plain text row
local Root = script.Parent.Parent
local Base = require(script.Parent.Base)

local Label = {}

function Label.Create(section, opts)
	local o = setmetatable({ Name = tostring(opts.Text or opts.Name or "Label") }, { __index = opts })
	local base = Base.Create(section, o, "Label", 0, false)
	base.Frame.BackgroundTransparency = 1
	base.Stroke.Transparency = 1
	base.Title.TextWrapped = true
	base.Title.TextTruncate = Enum.TextTruncate.None
	base.Title.AutomaticSize = Enum.AutomaticSize.Y

	local obj = { Type = "Label" }
	function obj:SetText(text) self:SetName(text) end
	function obj:Set(text) self:SetName(text) end
	return Base.Finalize(section, o, base, obj, false)
end

return Label
end

sources["Components/Paragraph"] = function(script, require)
--!nonstrict
-- SkypUI/Components/Paragraph (ModuleScript): title + wrapped content, both can be updated at runtime
local Root = script.Parent.Parent
local Base = require(script.Parent.Base)

local Paragraph = {}

function Paragraph.Create(section, opts)
	local o = setmetatable({
		Name = tostring(opts.Title or opts.Name or "Paragraph"),
		Description = tostring(opts.Content or opts.Description or ""),
	}, { __index = opts })
	local base = Base.Create(section, o, "Paragraph", 0, false)
	base.Title.TextWrapped = true
	base.Title.TextTruncate = Enum.TextTruncate.None
	base.Title.AutomaticSize = Enum.AutomaticSize.Y

	local obj = { Type = "Paragraph" }
	function obj:SetTitle(text) self:SetName(text) end
	function obj:SetContent(text) self:SetDescription(text) end
	-- Set("Title", "Content") or Set({ Title = "...", Content = "..." })
	function obj:Set(title, content)
		if type(title) == "table" then
			title, content = title.Title, title.Content
		end
		if title ~= nil then self:SetName(title) end
		if content ~= nil then self:SetDescription(content) end
	end
	return Base.Finalize(section, o, base, obj, false)
end

return Paragraph
end

sources["Components/Slider"] = function(script, require)
--!nonstrict
-- SkypUI/Components/Slider (ModuleScript)
local Root = script.Parent.Parent
local Util = require(Root.Modules.Util)
local Animation = require(Root.Modules.Animation)
local ThemeManager = require(Root.Core.ThemeManager)
local Base = require(script.Parent.Base)

local Slider = {}

function Slider.Create(section, opts)
	local min = tonumber(opts.Min) or 0
	local max = tonumber(opts.Max) or 100
	if max <= min then
		max = min + 1
	end
	local increment = tonumber(opts.Increment) or 1
	local suffix = tostring(opts.Suffix or "")

	local function snap(v)
		v = math.clamp(tonumber(v) or min, min, max)
		return math.clamp(Util.Round(Util.Round(v - min, increment) + min, 0.000001), min, max)
	end

	local value = snap(opts.Default or min)
	local base = Base.Create(section, opts, "Slider", 80, false)
	local obj = { Type = "Slider", Default = value }
	local callback = opts.Callback
	local label = "Slider '" .. tostring(base.Name) .. "'"

	local valueLabel = Util.Create("TextLabel", {
		Size = UDim2.fromScale(1, 1),
		TextSize = 13,
		Font = Enum.Font.GothamMedium,
		TextXAlignment = Enum.TextXAlignment.Right,
		Parent = base.Right,
	})
	ThemeManager.Bind(valueLabel, { TextColor3 = "Accent" })

	base.Body.Size = UDim2.new(1, 0, 0, 28)
	local hit = Util.Create("TextButton", {
		Name = "Hit",
		Text = "",
		BackgroundTransparency = 1,
		Size = UDim2.new(1, -24, 1, 0),
		Position = UDim2.fromOffset(12, 0),
		Parent = base.Body,
	})
	local track = Util.Create("Frame", {
		Size = UDim2.new(1, 0, 0, 6),
		AnchorPoint = Vector2.new(0, 0.5),
		Position = UDim2.fromOffset(0, 10),
		Parent = hit,
	})
	ThemeManager.Bind(track, { BackgroundColor3 = "Stroke" })
	Util.Corner(track, 3)
	local fill = Util.Create("Frame", { Size = UDim2.fromScale(0, 1), Parent = track })
	ThemeManager.Bind(fill, { BackgroundColor3 = "Accent" })
	Util.Corner(fill, 3)
	local knob = Util.Create("Frame", {
		Size = UDim2.fromOffset(14, 14),
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0, 0.5),
		Parent = track,
	})
	ThemeManager.Bind(knob, { BackgroundColor3 = "Text" })
	Util.Corner(knob, 7)
	ThemeManager.Bind(Util.Stroke(knob, 2), { Color = "Accent" })

	local function render(animate)
		local rel = (value - min) / (max - min)
		valueLabel.Text = tostring(value) .. suffix
		if animate then
			Animation.Tween(fill, { Size = UDim2.fromScale(rel, 1) }, Animation.Fast)
			Animation.Tween(knob, { Position = UDim2.fromScale(rel, 0.5) }, Animation.Fast)
		else
			fill.Size = UDim2.fromScale(rel, 1)
			knob.Position = UDim2.fromScale(rel, 0.5)
		end
	end
	render(false)

	local function set(v, silent)
		v = snap(v)
		if v == value then
			return
		end
		value = v
		render(true)
		if not silent then
			Util.Safe(label, callback, value)
		end
	end

	Util.BindDrag(hit, base.Maid, section.Tab.Page, function(position)
		local rel = math.clamp((position.X - track.AbsolutePosition.X) / math.max(track.AbsoluteSize.X, 1), 0, 1)
		set(min + (max - min) * rel)
	end)

	function obj:Set(v, silent) set(v, silent) end
	function obj:Get() return value end
	return Base.Finalize(section, opts, base, obj, true)
end

return Slider
end

sources["Components/Toggle"] = function(script, require)
--!nonstrict
-- SkypUI/Components/Toggle (ModuleScript)
local Root = script.Parent.Parent
local Util = require(Root.Modules.Util)
local Animation = require(Root.Modules.Animation)
local ThemeManager = require(Root.Core.ThemeManager)
local Base = require(script.Parent.Base)

local Toggle = {}

function Toggle.Create(section, opts)
	local base = Base.Create(section, opts, "Toggle", 42, true)
	local state = opts.Default == true
	local obj = { Type = "Toggle", Default = state }
	local callback = opts.Callback
	local label = "Toggle '" .. tostring(base.Name) .. "'"

	local track = Util.Create("Frame", {
		Size = UDim2.fromOffset(40, 22),
		AnchorPoint = Vector2.new(1, 0.5),
		Position = UDim2.fromScale(1, 0.5),
		Parent = base.Right,
	})
	Util.Corner(track, 11)
	local knob = Util.Create("Frame", {
		Size = UDim2.fromOffset(16, 16),
		AnchorPoint = Vector2.new(0, 0.5),
		BackgroundColor3 = Color3.new(1, 1, 1),
		Parent = track,
	})
	Util.Corner(knob, 8)

	local built = false
	local function render()
		local color = ThemeManager.Get(state and "Accent" or "Stroke")
		local position = state and UDim2.new(1, -19, 0.5, 0) or UDim2.new(0, 3, 0.5, 0)
		if built then
			Animation.Tween(track, { BackgroundColor3 = color }, Animation.Normal)
			Animation.Tween(knob, { Position = position }, Animation.Normal)
		else
			track.BackgroundColor3 = color
			knob.Position = position
		end
	end
	render()
	built = true
	base.Maid:Give(ThemeManager.Observe(render))

	Animation.Hover(base.Click, base.Frame, ThemeManager, "Panel", "PanelHover", nil, base.Maid)

	local function set(value, silent)
		value = value == true
		if value == state then
			return
		end
		state = value
		render()
		if not silent then
			Util.Safe(label, callback, state)
		end
	end
	base.Maid:Give(base.Click.Activated:Connect(function()
		set(not state)
	end))

	function obj:Set(value, silent) set(value, silent) end
	function obj:Get() return state end
	function obj:Toggle() set(not state) end
	return Base.Finalize(section, opts, base, obj, true)
end

return Toggle
end

sources["Core/Tabs"] = function(script, require)
--!nonstrict
-- SkypUI/Core/Tabs (ModuleScript): sidebar tab buttons, pages and sections
local Root = script.Parent.Parent
local Util = require(Root.Modules.Util)
local Animation = require(Root.Modules.Animation)
local Icons = require(Root.Modules.Icons)
local ThemeManager = require(script.Parent.ThemeManager)

local Tabs = {}

----------------------------------------------------------------- Section
local Section = {}
Section.__index = Section

local COMPONENTS = {
	Button = require(Root.Components.Button),
	Toggle = require(Root.Components.Toggle),
	Slider = require(Root.Components.Slider),
	Dropdown = require(Root.Components.Dropdown),
	Input = require(Root.Components.Input),
	Keybind = require(Root.Components.Keybind),
	ColorPicker = require(Root.Components.ColorPicker),
	Label = require(Root.Components.Label),
	Paragraph = require(Root.Components.Paragraph),
	Divider = require(Root.Components.Divider),
}

function Section:_NextOrder()
	self._order += 1
	return self._order
end

function Section:SetTitle(text)
	if self.TitleLabel then
		self.TitleLabel.Text = tostring(text):upper()
	end
end

for name, component in pairs(COMPONENTS) do
	Section["Create" .. name] = function(self, opts)
		if type(opts) == "string" then
			opts = { Name = opts, Text = opts, Title = opts }
		elseif opts == nil then
			opts = {}
		end
		local ok, result = pcall(component.Create, self, opts)
		if not ok then
			error(("[SkypUI] Could not create %s: %s"):format(name, tostring(result)), 2)
		end
		return result
	end
end

----------------------------------------------------------------- Tab
local Tab = {}
Tab.__index = Tab

function Tab:_NextOrder()
	self._order += 1
	return self._order
end

function Tab:_RegisterElement(entry)
	table.insert(self.Entries, entry)
end

function Tab:_UnregisterElement(entry)
	local index = table.find(self.Entries, entry)
	if index then
		table.remove(self.Entries, index)
	end
end

-- Hides elements that don't match the search text. Returns the number of real matches.
function Tab:_ApplyFilter(query)
	query = tostring(query or ""):lower()
	local searching = query ~= ""
	local count = 0
	for _, entry in ipairs(self.Entries) do
		local match = true
		if searching then
			match = false
			if not entry.NoSearch then
				match = (tostring(entry.Name or ""):lower():find(query, 1, true) ~= nil)
					or (tostring(entry.Description or ""):lower():find(query, 1, true) ~= nil)
			end
			if match then
				count += 1
			end
		end
		entry.Frame.Visible = match and not entry.UserHidden
	end
	for _, section in ipairs(self.Sections) do
		local any = not searching
		if searching then
			for _, entry in ipairs(self.Entries) do
				if entry.Section == section and not entry.NoSearch and entry.Frame.Visible then
					any = true
					break
				end
			end
		end
		section.Frame.Visible = any
	end
	return count
end

function Tab:_Render()
	local on = self.Active
	Animation.Tween(self.Button, { BackgroundTransparency = on and 0.86 or 1 }, Animation.Fast)
	Animation.Tween(self.Indicator, { BackgroundTransparency = on and 0 or 1 }, Animation.Fast)
	local color = ThemeManager.Get(on and "Accent" or "SubText")
	Animation.Tween(self.Label, { TextColor3 = color }, Animation.Fast)
	Animation.Tween(self.Icon, { [Icons.ColorProp(self.Icon)] = color }, Animation.Fast)
end

function Tab:_SetActive(active)
	self.Active = active
	self:_Render()
end

function Tab:_SetCompact(compact)
	self.Label.Visible = not compact
	if compact then
		self.Icon.AnchorPoint = Vector2.new(0.5, 0.5)
		self.Icon.Position = UDim2.fromScale(0.5, 0.5)
	else
		self.Icon.AnchorPoint = Vector2.new(0, 0.5)
		self.Icon.Position = UDim2.new(0, 14, 0.5, 0)
	end
	self.Tip:SetText(compact and self.Name or "")
end

function Tab:Select()
	self.Window:SelectTab(self)
end

function Tab:CreateSection(title)
	local section = setmetatable({}, Section)
	section.Tab = self
	section.Window = self.Window
	section._order = 0

	section.Frame = Util.Create("Frame", {
		Name = "Section",
		BackgroundTransparency = 1,
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		LayoutOrder = self:_NextOrder(),
		Parent = self.Page,
	})
	Util.List(section.Frame, 6)
	title = tostring(title or "")
	if title ~= "" then
		section.TitleLabel = Util.Create("TextLabel", {
			Name = "Title",
			Text = title:upper(),
			Size = UDim2.new(1, 0, 0, 20),
			TextSize = 12,
			Font = Enum.Font.GothamBold,
			TextXAlignment = Enum.TextXAlignment.Left,
			LayoutOrder = 0,
			Parent = section.Frame,
		})
		ThemeManager.Bind(section.TitleLabel, { TextColor3 = "Accent" })
	end
	section.Container = Util.Create("Frame", {
		Name = "Container",
		BackgroundTransparency = 1,
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		LayoutOrder = 1,
		Parent = section.Frame,
	})
	Util.List(section.Container, 6)
	table.insert(self.Sections, section)
	return section
end

-- opts: Name, Icon (name from Icons.Map, rbxassetid or short text)
function Tabs.CreateTab(window, opts)
	local tab = setmetatable({}, Tab)
	tab.Window = window
	tab.Name = tostring(opts.Name or "Tab")
	tab.Sections, tab.Entries = {}, {}
	tab._order = 0
	tab.Active = false
	tab.Maid = Util.Maid.new()
	window.Maid:Give(tab.Maid)

	local button = Util.Create("TextButton", {
		Name = tab.Name,
		Text = "",
		Size = UDim2.new(1, 0, 0, 38),
		BackgroundTransparency = 1,
		LayoutOrder = #window.TabsList + 1,
		Parent = window.TabListFrame,
	})
	ThemeManager.Bind(button, { BackgroundColor3 = "Accent" })
	Util.Corner(button, 8)
	tab.Button = button
	tab.Indicator = Util.Create("Frame", {
		Size = UDim2.fromOffset(3, 18),
		AnchorPoint = Vector2.new(0, 0.5),
		Position = UDim2.new(0, 2, 0.5, 0),
		BackgroundTransparency = 1,
		Parent = button,
	})
	ThemeManager.Bind(tab.Indicator, { BackgroundColor3 = "Accent" })
	Util.Corner(tab.Indicator, 2)
	tab.Icon = Icons.Create(opts.Icon or "default", {
		Name = "Icon",
		Size = UDim2.fromOffset(20, 20),
		AnchorPoint = Vector2.new(0, 0.5),
		Position = UDim2.new(0, 14, 0.5, 0),
		Parent = button,
	})
	tab.Label = Util.Create("TextLabel", {
		Name = "Label",
		Text = tab.Name,
		Position = UDim2.fromOffset(42, 0),
		Size = UDim2.new(1, -48, 1, 0),
		Font = Enum.Font.GothamMedium,
		TextSize = 13,
		TextXAlignment = Enum.TextXAlignment.Left,
		TextTruncate = Enum.TextTruncate.AtEnd,
		Parent = button,
	})
	tab.Tip = window.Tooltip.Attach(button, "")

	tab.Maid:Give(button.MouseEnter:Connect(function()
		if not tab.Active then
			Animation.Tween(button, { BackgroundTransparency = 0.93 }, Animation.Fast)
		end
	end))
	tab.Maid:Give(button.MouseLeave:Connect(function()
		if not tab.Active then
			Animation.Tween(button, { BackgroundTransparency = 1 }, Animation.Fast)
		end
	end))
	tab.Maid:Give(button.Activated:Connect(function()
		window:SelectTab(tab)
	end))
	tab.Maid:Give(ThemeManager.Observe(function()
		tab:_Render()
	end))

	tab.Group = Util.Create("CanvasGroup", {
		Name = tab.Name,
		BackgroundTransparency = 1,
		Size = UDim2.fromScale(1, 1),
		Visible = false,
		Parent = window.Content,
	})
	tab.Page = Util.Create("ScrollingFrame", {
		Name = "Page",
		Size = UDim2.fromScale(1, 1),
		ScrollBarThickness = 3,
		CanvasSize = UDim2.new(),
		AutomaticCanvasSize = Enum.AutomaticSize.Y,
		ScrollingDirection = Enum.ScrollingDirection.Y,
		Parent = tab.Group,
	})
	ThemeManager.Bind(tab.Page, { ScrollBarImageColor3 = "Accent" })
	Util.Padding(tab.Page, 12, 12, 12, 12)
	Util.List(tab.Page, 14)

	table.insert(window.TabsList, tab)
	tab:_SetCompact(window.Compact)
	if not window.CurrentTab then
		window:SelectTab(tab)
	end
	return tab
end

return Tabs
end

sources["Core/ThemeManager"] = function(script, require)
--!nonstrict
-- SkypUI/Core/ThemeManager (ModuleScript): theme registry + live re-colouring of every bound instance
local Root = script.Parent.Parent
local Animation = require(Root.Modules.Animation)
local Util = require(Root.Modules.Util)

local KEYS = {
	"Background", "Topbar", "Sidebar", "Panel", "PanelHover", "Stroke", "Accent",
	"Text", "SubText", "Success", "Warning", "Error", "Info",
}
local CUSTOM = "Custom"

local ThemeManager = { Themes = {}, Order = {}, Current = nil, CurrentName = "", Keys = KEYS }
local bindings = {} -- [instance] = { Property = "ThemeKey" }
local observers = {} -- [function] = true

local function apply(animate)
	local theme = ThemeManager.Current
	if not theme then
		return
	end
	for inst, map in pairs(bindings) do
		for prop, key in pairs(map) do
			local color = theme[key]
			if color then
				if animate then
					Animation.Tween(inst, { [prop] = color }, Animation.Normal)
				else
					inst[prop] = color
				end
			end
		end
	end
	local list = {}
	for fn in pairs(observers) do
		table.insert(list, fn)
	end
	for _, fn in ipairs(list) do
		Util.Safe("theme observer", fn, theme)
	end
end

function ThemeManager.Register(name, colors)
	assert(type(name) == "string" and type(colors) == "table", "Theme needs a name and a colour table")
	local base = ThemeManager.Themes["Sky Blue"]
	local theme = {}
	for _, key in ipairs(KEYS) do
		local value = colors[key]
		if typeof(value) ~= "Color3" then
			value = base and base[key] or Color3.fromRGB(255, 0, 255)
		end
		theme[key] = value
	end
	if not ThemeManager.Themes[name] then
		table.insert(ThemeManager.Order, name)
	end
	ThemeManager.Themes[name] = theme
	return theme
end

ThemeManager.CreateTheme = ThemeManager.Register

function ThemeManager.LoadFolder(folder)
	local modules = {}
	for _, child in ipairs(folder:GetChildren()) do
		if child:IsA("ModuleScript") then
			table.insert(modules, child)
		end
	end
	local function priority(m)
		return m.Name == "SkyBlue" and 0 or 1
	end
	table.sort(modules, function(a, b)
		if priority(a) ~= priority(b) then
			return priority(a) < priority(b)
		end
		return a.Name < b.Name
	end)
	for _, m in ipairs(modules) do
		local ok, data = pcall(require, m)
		if ok and type(data) == "table" then
			ThemeManager.Register(data.Name or m.Name, data.Colors or data)
		else
			warn(("[SkypUI] Failed to load theme '%s': %s"):format(m.Name, tostring(data)))
		end
	end
	if not ThemeManager.Current and ThemeManager.Themes["Sky Blue"] then
		ThemeManager.SetTheme("Sky Blue")
	end
end

function ThemeManager.Get(key)
	return ThemeManager.Current and ThemeManager.Current[key] or Color3.new(1, 0, 1)
end

function ThemeManager.GetThemes()
	return table.clone(ThemeManager.Order)
end

function ThemeManager.SetTheme(name)
	local theme = ThemeManager.Themes[name]
	if not theme then
		warn(("[SkypUI] Unknown theme '%s'"):format(tostring(name)))
		return false
	end
	ThemeManager.Current = theme
	ThemeManager.CurrentName = name
	apply(true)
	return true
end

-- Changes one colour of the active theme in real time. Built-in themes are copied into a "Custom" theme first.
function ThemeManager.SetColor(key, color, derive)
	if typeof(color) ~= "Color3" or not table.find(KEYS, key) then
		return false
	end
	if ThemeManager.CurrentName ~= CUSTOM then
		ThemeManager.Register(CUSTOM, ThemeManager.Current)
		ThemeManager.Current = ThemeManager.Themes[CUSTOM]
		ThemeManager.CurrentName = CUSTOM
	end
	local theme = ThemeManager.Current
	theme[key] = color
	if derive then
		local white = Color3.new(1, 1, 1)
		if key == "Background" then
			theme.Topbar = color:Lerp(white, 0.03)
		elseif key == "Panel" then
			theme.PanelHover = color:Lerp(white, 0.06)
			theme.Stroke = color:Lerp(white, 0.12)
		elseif key == "Accent" then
			theme.Info = color
		end
	end
	apply(false)
	return true
end

-- Binds { Property = "ThemeKey" } on an instance; it is re-coloured whenever the theme changes
function ThemeManager.Bind(inst, map)
	local entry = bindings[inst]
	if not entry then
		entry = {}
		bindings[inst] = entry
		inst.Destroying:Once(function()
			bindings[inst] = nil
		end)
	end
	for prop, key in pairs(map) do
		entry[prop] = key
		if ThemeManager.Current then
			inst[prop] = ThemeManager.Current[key]
		end
	end
	return inst
end

-- Runs fn now and after every theme change. Returns a disconnect function.
function ThemeManager.Observe(fn)
	observers[fn] = true
	Util.Safe("theme observer", fn, ThemeManager.Current)
	return function()
		observers[fn] = nil
	end
end

return ThemeManager
end

sources["Core/Window"] = function(script, require)
--!nonstrict
-- SkypUI/Core/Window (ModuleScript): window, topbar, sidebar, floating button, search, config/theme helper tabs
local UserInputService = game:GetService("UserInputService")
local Players = game:GetService("Players")

local Root = script.Parent.Parent
local Util = require(Root.Modules.Util)
local Animation = require(Root.Modules.Animation)
local Icons = require(Root.Modules.Icons)
local Extras = require(Root.Modules.Extras)
local Notification = require(Root.Modules.Notification)
local ConfigManager = require(Root.Modules.ConfigManager)
local ThemeManager = require(script.Parent.ThemeManager)
local Tabs = require(script.Parent.Tabs)

local TOPBAR = 46
local Window = {}
Window.__index = Window

-- opts: Title, Description, Icon, Theme, Size (UDim2 offset), ToggleKey (Enum.KeyCode | false), FloatingButton (bool),
--       ConfirmClose (bool), Storage (config adapter), ConfigName, Parent, OnDestroy
function Window.new(lib, opts)
	opts = type(opts) == "table" and opts or {}
	local self = setmetatable({}, Window)
	self.Library = lib
	self.Maid = Util.Maid.new()
	self.Theme = ThemeManager
	self.TabsList = {}
	self.Query = ""
	self.Visible = false
	self.Minimized = false
	self.Destroyed = false
	self.Compact = false
	self.Title = tostring(opts.Title or "SkypUI")
	self.Creator = tostring(opts.Creator or "SkypUI")
	self.ToggleKey = opts.ToggleKey == nil and Enum.KeyCode.RightControl or opts.ToggleKey
	self.RequestedSize = opts.Size or UDim2.fromOffset(650, 450)
	self.OnDestroy = opts.OnDestroy
	self._token = 0
	self.Maximized = false
	self.MinSize = typeof(opts.MinSize) == "Vector2" and opts.MinSize or Vector2.new(380, 260)

	if opts.Theme then
		ThemeManager.SetTheme(opts.Theme)
	end
	self.Config = ConfigManager.new(opts.Storage, opts.ConfigName or self.Title)

	local gui = Util.Create("ScreenGui", {
		Name = "SkypUI_" .. self.Title,
		ResetOnSpawn = false,
		DisplayOrder = 100,
		ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
	})
	gui.Parent = opts.Parent or Util.GetGuiParent()
	self.Gui = gui
	self.Maid:Give(gui)

	local ctx = { Gui = gui, Maid = self.Maid }
	self._ctx = ctx
	self.Tooltip = Extras.CreateTooltip(ctx)

	----------------------------------------------------------------- main frame
	local main = Util.Create("CanvasGroup", {
		Name = "Main",
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0.5, 0.5),
		Size = UDim2.fromOffset(600, 400),
		GroupTransparency = 1,
		Parent = gui,
	})
	ThemeManager.Bind(main, { BackgroundColor3 = "Background" })
	Util.Corner(main, 16)
	Util.Create("UIGradient", { Rotation = 90, Color = ColorSequence.new(Color3.new(1, 1, 1), Color3.fromRGB(215, 215, 215)), Parent = main })
	ThemeManager.Bind(Util.Stroke(main, 1), { Color = "Stroke" })
	self.Main = main
	self.Scale = Util.Create("UIScale", { Scale = 0.94, Parent = main })

	----------------------------------------------------------------- topbar
	local top = Util.Create("Frame", { Name = "Topbar", Size = UDim2.new(1, 0, 0, TOPBAR), Parent = main })
	ThemeManager.Bind(top, { BackgroundColor3 = "Topbar" })
	Util.Create("UIGradient", { Rotation = 90, Color = ColorSequence.new(Color3.new(1, 1, 1), Color3.fromRGB(205, 205, 205)), Parent = top })
	local topLine = Util.Create("Frame", { Size = UDim2.new(1, 0, 0, 1), Position = UDim2.new(0, 0, 1, -1), Parent = top })
	ThemeManager.Bind(topLine, { BackgroundColor3 = "Accent" })
	Util.Create("UIGradient", {
		Transparency = NumberSequence.new({
			NumberSequenceKeypoint.new(0, 0.25),
			NumberSequenceKeypoint.new(0.5, 0.8),
			NumberSequenceKeypoint.new(1, 1),
		}),
		Parent = topLine,
	})

	local textX = 16
	if opts.Icon then
		local chip = Util.Create("Frame", {
			Size = UDim2.fromOffset(32, 32),
			AnchorPoint = Vector2.new(0, 0.5),
			Position = UDim2.new(0, 12, 0.5, 0),
			BackgroundTransparency = 0.85,
			Parent = top,
		})
		ThemeManager.Bind(chip, { BackgroundColor3 = "Accent" })
		Util.Corner(chip, 9)
		local icon = Icons.Create(opts.Icon, {
			Size = UDim2.fromOffset(20, 20),
			AnchorPoint = Vector2.new(0.5, 0.5),
			Position = UDim2.fromScale(0.5, 0.5),
			Parent = chip,
		})
		Icons.Bind(icon, "Accent")
		textX = 54
	end
	local titleBox = Util.Create("Frame", {
		BackgroundTransparency = 1,
		Position = UDim2.fromOffset(textX, 0),
		Size = UDim2.new(1, -(textX + 118), 1, 0),
		Parent = top,
	})
	local titleLayout = Util.List(titleBox, 0)
	titleLayout.VerticalAlignment = Enum.VerticalAlignment.Center
	self.TitleLabel = Util.Create("TextLabel", {
		Text = self.Title,
		Size = UDim2.new(1, 0, 0, 20),
		Font = Enum.Font.GothamBold,
		TextSize = 15,
		TextXAlignment = Enum.TextXAlignment.Left,
		TextTruncate = Enum.TextTruncate.AtEnd,
		LayoutOrder = 1,
		Parent = titleBox,
	})
	ThemeManager.Bind(self.TitleLabel, { TextColor3 = "Text" })
	local description = tostring(opts.Description or "")
	self.DescLabel = Util.Create("TextLabel", {
		Text = description,
		Visible = description ~= "",
		Size = UDim2.new(1, 0, 0, 14),
		TextSize = 11,
		TextXAlignment = Enum.TextXAlignment.Left,
		TextTruncate = Enum.TextTruncate.AtEnd,
		LayoutOrder = 2,
		Parent = titleBox,
	})
	ThemeManager.Bind(self.DescLabel, { TextColor3 = "SubText" })

	local function topButton(text, offsetX, hoverKey)
		local b = Util.Create("TextButton", {
			Text = text,
			Size = UDim2.fromOffset(30, 30),
			AnchorPoint = Vector2.new(1, 0.5),
			Position = UDim2.new(1, offsetX, 0.5, 0),
			TextSize = 16,
			Font = Enum.Font.GothamBold,
			BackgroundTransparency = 1,
			Parent = top,
		})
		Util.Corner(b, 8)
		ThemeManager.Bind(b, { BackgroundColor3 = hoverKey, TextColor3 = "SubText" })
		self.Maid:Give(b.MouseEnter:Connect(function()
			Animation.Tween(b, { BackgroundTransparency = 0, TextColor3 = ThemeManager.Get("Text") }, Animation.Fast)
		end))
		self.Maid:Give(b.MouseLeave:Connect(function()
			Animation.Tween(b, { BackgroundTransparency = 1, TextColor3 = ThemeManager.Get("SubText") }, Animation.Fast)
		end))
		return b
	end
	local minButton = topButton("–", -80, "PanelHover")
	local maxButton = topButton("□", -46, "PanelHover")
	local closeButton = topButton("✕", -12, "Error")
	self.Maid:Give(minButton.Activated:Connect(function()
		self:ToggleMinimize()
	end))
	self.Maid:Give(maxButton.Activated:Connect(function()
		self:ToggleMaximize()
	end))
	self.Maid:Give(closeButton.Activated:Connect(function()
		if opts.ConfirmClose == false then
			self:Destroy()
		else
			self:Confirm({
				Title = "Close " .. self.Title,
				Content = "The interface will be destroyed. You can recreate it by running the script again.",
				ConfirmText = "Close",
				Callback = function(ok)
					if ok then
						self:Destroy()
					end
				end,
			})
		end
	end))
	Util.Draggable(top, main, self.Maid, gui)

	----------------------------------------------------------------- drag handle (always right under the window)
	self.ShowDragHandle = opts.DragHandle ~= false
	local zone = Util.Create("TextButton", {
		Name = "DragHandle",
		Text = "",
		BackgroundTransparency = 1,
		AnchorPoint = Vector2.new(0.5, 0),
		Size = UDim2.fromOffset(300, 22),
		ZIndex = 15,
		Visible = false,
		Parent = gui,
	})
	-- full-width bar (same width as the window) with a centered grip line
	local bar = Util.Create("Frame", { Name = "Bar", Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Parent = zone })
	ThemeManager.Bind(bar, { BackgroundColor3 = "Panel" })
	Util.Corner(bar, 8)
	local barStroke = Util.Stroke(bar, 1)
	barStroke.Transparency = 1
	ThemeManager.Bind(barStroke, { Color = "Stroke" })
	local pill = Util.Create("Frame", {
		Name = "Pill",
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0.5, 0.5),
		Size = UDim2.new(0.3, 0, 0, 4),
		BackgroundTransparency = 1,
		Parent = bar,
	})
	ThemeManager.Bind(pill, { BackgroundColor3 = "SubText" })
	Util.Corner(pill, 2)
	self.DragZone, self.DragBar, self.DragStroke, self.DragPill = zone, bar, barStroke, pill
	local gripping, hovering = false, false
	local function stylePill()
		local active = gripping or hovering
		Animation.Tween(pill, {
			Size = UDim2.new(active and 0.36 or 0.3, 0, 0, active and 6 or 4),
			BackgroundColor3 = ThemeManager.Get(active and "Accent" or "SubText"),
		}, Animation.Fast)
	end
	self.Maid:Give(zone.MouseEnter:Connect(function() hovering = true stylePill() end))
	self.Maid:Give(zone.MouseLeave:Connect(function() hovering = false stylePill() end))
	self.Maid:Give(zone.InputBegan:Connect(function(input)
		if Util.IsPointer(input) then gripping = true stylePill() end
	end))
	self.Maid:Give(UserInputService.InputEnded:Connect(function(input)
		if gripping and Util.IsPointer(input) then gripping = false stylePill() end
	end))
	Util.Draggable(zone, main, self.Maid, gui, true)

	local function placeHandle()
		local position, size, viewport = main.AbsolutePosition, main.AbsoluteSize, gui.AbsoluteSize
		zone.Size = UDim2.fromOffset(size.X, 22)
		zone.Position = UDim2.fromOffset(position.X + size.X / 2, math.min(position.Y + size.Y + 6, viewport.Y - 24))
	end
	self.Maid:Give(main:GetPropertyChangedSignal("AbsolutePosition"):Connect(placeHandle))
	self.Maid:Give(main:GetPropertyChangedSignal("AbsoluteSize"):Connect(placeHandle))
	placeHandle()

	----------------------------------------------------------------- body: sidebar + content
	local body = Util.Create("Frame", {
		Name = "Body",
		BackgroundTransparency = 1,
		Position = UDim2.fromOffset(0, TOPBAR),
		Size = UDim2.new(1, 0, 1, -TOPBAR),
		Parent = main,
	})
	self.Body = body
	local sidebar = Util.Create("Frame", { Name = "Sidebar", Size = UDim2.new(0, 168, 1, 0), Parent = body })
	ThemeManager.Bind(sidebar, { BackgroundColor3 = "Sidebar" })
	local sideLine = Util.Create("Frame", { Size = UDim2.new(0, 1, 1, 0), Position = UDim2.new(1, -1, 0, 0), Parent = sidebar })
	ThemeManager.Bind(sideLine, { BackgroundColor3 = "Stroke" })
	self.Sidebar = sidebar

	local search = Util.Create("TextBox", {
		Name = "Search",
		Position = UDim2.fromOffset(8, 8),
		Size = UDim2.new(1, -16, 0, 30),
		Text = "",
		PlaceholderText = "Search...",
		ClearTextOnFocus = false,
		TextSize = 13,
		TextXAlignment = Enum.TextXAlignment.Left,
		Parent = sidebar,
	})
	ThemeManager.Bind(search, { BackgroundColor3 = "Background", TextColor3 = "Text", PlaceholderColor3 = "SubText" })
	Util.Corner(search, 8)
	Util.Padding(search, 0, 8, 0, 10)
	ThemeManager.Bind(Util.Stroke(search, 1), { Color = "Stroke" })
	self.Search = search
	self.Maid:Give(search:GetPropertyChangedSignal("Text"):Connect(function()
		self:_Search(search.Text)
	end))

	self.TabListFrame = Util.Create("ScrollingFrame", {
		Name = "Tabs",
		Position = UDim2.fromOffset(0, 46),
		Size = UDim2.new(1, 0, 1, -46),
		ScrollBarThickness = 0,
		CanvasSize = UDim2.new(),
		AutomaticCanvasSize = Enum.AutomaticSize.Y,
		ScrollingDirection = Enum.ScrollingDirection.Y,
		Parent = sidebar,
	})
	Util.Padding(self.TabListFrame, 4, 8, 8, 8)
	Util.List(self.TabListFrame, 4)

	self.Content = Util.Create("Frame", {
		Name = "Content",
		BackgroundTransparency = 1,
		ClipsDescendants = true,
		Position = UDim2.fromOffset(168, 0),
		Size = UDim2.new(1, -168, 1, 0),
		Parent = body,
	})

	----------------------------------------------------------------- floating button
	-- profile card (bottom-left): avatar headshot + display name + @username of the player running the script
	self.ShowProfile = opts.ShowProfile ~= false
	local player = Players.LocalPlayer
	local card = Util.Create("Frame", {
		Name = "Profile",
		Visible = self.ShowProfile,
		AnchorPoint = Vector2.new(0, 1),
		Position = UDim2.new(0, 8, 1, -8),
		Size = UDim2.new(1, -16, 0, 48),
		Parent = sidebar,
	})
	ThemeManager.Bind(card, { BackgroundColor3 = "Panel" })
	Util.Corner(card, 10)
	ThemeManager.Bind(Util.Stroke(card, 1), { Color = "Stroke" })
	local avatar = Util.Create("ImageLabel", {
		Name = "Avatar",
		Size = UDim2.fromOffset(34, 34),
		AnchorPoint = Vector2.new(0, 0.5),
		Position = UDim2.new(0, 7, 0.5, 0),
		BackgroundTransparency = 0,
		ScaleType = Enum.ScaleType.Crop,
		Parent = card,
	})
	ThemeManager.Bind(avatar, { BackgroundColor3 = "PanelHover" })
	Util.Corner(avatar, 100)
	ThemeManager.Bind(Util.Stroke(avatar, 2), { Color = "Accent" })
	local profileText = Util.Create("Frame", {
		BackgroundTransparency = 1,
		Position = UDim2.fromOffset(49, 0),
		Size = UDim2.new(1, -55, 1, 0),
		Parent = card,
	})
	local profileLayout = Util.List(profileText, 0)
	profileLayout.VerticalAlignment = Enum.VerticalAlignment.Center
	local displayName = Util.Create("TextLabel", {
		Text = player and player.DisplayName or "Player",
		Size = UDim2.new(1, 0, 0, 17),
		Font = Enum.Font.GothamBold,
		TextSize = 13,
		TextXAlignment = Enum.TextXAlignment.Left,
		TextTruncate = Enum.TextTruncate.AtEnd,
		LayoutOrder = 1,
		Parent = profileText,
	})
	ThemeManager.Bind(displayName, { TextColor3 = "Text" })
	local userName = Util.Create("TextLabel", {
		Text = "@" .. (player and player.Name or "player"),
		Size = UDim2.new(1, 0, 0, 14),
		TextSize = 11,
		TextXAlignment = Enum.TextXAlignment.Left,
		TextTruncate = Enum.TextTruncate.AtEnd,
		LayoutOrder = 2,
		Parent = profileText,
	})
	ThemeManager.Bind(userName, { TextColor3 = "SubText" })
	self.Footer, self.ProfileAvatar, self.ProfileText = card, avatar, profileText
	if player then
		task.spawn(function()
			local ok, image = pcall(function()
				return Players:GetUserThumbnailAsync(player.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size100x100)
			end)
			if ok and not self.Destroyed and avatar.Parent then
				avatar.Image = image
			end
		end)
	end

	-- resize handle (bottom-right corner)
	local handle = Util.Create("TextButton", {
		Name = "ResizeHandle",
		Text = "◢",
		TextSize = 14,
		Size = UDim2.fromOffset(26, 26),
		AnchorPoint = Vector2.new(1, 1),
		Position = UDim2.new(1, -2, 1, -2),
		BackgroundTransparency = 1,
		ZIndex = 30,
		Parent = main,
	})
	ThemeManager.Bind(handle, { TextColor3 = "SubText" })
	self.ResizeHandle = handle
	self.Maid:Give(handle.MouseEnter:Connect(function()
		Animation.Tween(handle, { TextColor3 = ThemeManager.Get("Accent") }, Animation.Fast)
	end))
	self.Maid:Give(handle.MouseLeave:Connect(function()
		Animation.Tween(handle, { TextColor3 = ThemeManager.Get("SubText") }, Animation.Fast)
	end))
	local resize = {}
	Util.BindDrag(handle, self.Maid, nil, function(position, began)
		if began then
			resize.start, resize.size, resize.position = position, self.FullSize, main.Position
			return
		end
		if not resize.start or self.Minimized or self.Maximized then
			return
		end
		local viewport = gui.AbsoluteSize
		local w = math.clamp(resize.size.X + (position.X - resize.start.X), math.min(self.MinSize.X, viewport.X), math.max(viewport.X - 16, 1))
		local h = math.clamp(resize.size.Y + (position.Y - resize.start.Y), math.min(self.MinSize.Y, viewport.Y), math.max(viewport.Y - 16, 1))
		local dx, dy = w - resize.size.X, h - resize.size.Y
		main.Position = UDim2.new(
			resize.position.X.Scale, resize.position.X.Offset + dx / 2,
			resize.position.Y.Scale, resize.position.Y.Offset + dy / 2
		)
		self.RequestedSize = UDim2.fromOffset(w, h)
		self:_Layout(false)
	end)

	----------------------------------------------------------------- floating button
	if opts.FloatingButton ~= false then
		local size = tonumber(opts.FloatingSize) or (Util.IsMobile() and 54 or 46)
		local fb = Util.Create("TextButton", {
			Name = "FloatingButton",
			Text = "",
			Size = UDim2.fromOffset(size, size),
			AnchorPoint = Vector2.new(0, 0.5),
			Position = UDim2.new(0, 16, 0.5, 0),
			ZIndex = 20,
			Parent = gui,
		})
		ThemeManager.Bind(fb, { BackgroundColor3 = "Accent" })
		Util.Corner(fb, 100)
		local fbScale = Util.Create("UIScale", { Parent = fb })
		ThemeManager.Bind(Util.Stroke(fb, 2), { Color = "Accent" })
		self._fbFallback = opts.Icon or self.Title:sub(1, 1):upper()
		self.FloatingButton = fb
		self:SetFloatingImage(opts.FloatingImage)
		local drag = Util.Draggable(fb, fb, self.Maid, gui)
		self.Maid:Give(fb.MouseEnter:Connect(function()
			Animation.Tween(fbScale, { Scale = 1.08 }, Animation.Fast)
		end))
		self.Maid:Give(fb.MouseLeave:Connect(function()
			Animation.Tween(fbScale, { Scale = 1 }, Animation.Fast)
		end))
		self.Maid:Give(fb.Activated:Connect(function()
			if not drag.Moved then
				self:Toggle()
			end
		end))
		self.FloatingButton = fb
	end

	----------------------------------------------------------------- keyboard toggle + responsive layout
	self.Maid:Give(UserInputService.InputBegan:Connect(function(input, processed)
		if not processed and self.ToggleKey and input.KeyCode == self.ToggleKey then
			self:Toggle()
		end
	end))
	self.Maid:Give(gui:GetPropertyChangedSignal("AbsoluteSize"):Connect(function()
		self:_Layout(false)
	end))
	self:_Layout(false)
	self:Show()
	return self
end

----------------------------------------------------------------- layout / visibility
function Window:_Layout(animate)
	if self.Destroyed then
		return
	end
	local viewport, request = self.Gui.AbsoluteSize, self.RequestedSize
	local w = request.X.Scale * viewport.X + request.X.Offset
	local h = request.Y.Scale * viewport.Y + request.Y.Offset
	w = math.max(math.min(w, viewport.X - 16), math.min(self.MinSize.X, viewport.X))
	h = math.max(math.min(h, viewport.Y - 16), math.min(self.MinSize.Y, viewport.Y))
	self.FullSize = Vector2.new(w, h)

	local compact = w < 520
	self.Compact = compact
	local sidebarWidth = compact and 54 or 168
	self.Sidebar.Size = UDim2.new(0, sidebarWidth, 1, 0)
	self.Content.Position = UDim2.fromOffset(sidebarWidth, 0)
	self.Content.Size = UDim2.new(1, -sidebarWidth, 1, 0)
	self.Search.Visible = not compact
	-- profile card: avatar only on narrow layouts
	self.ProfileText.Visible = not compact
	self.ProfileAvatar.AnchorPoint = compact and Vector2.new(0.5, 0.5) or Vector2.new(0, 0.5)
	self.ProfileAvatar.Position = compact and UDim2.fromScale(0.5, 0.5) or UDim2.new(0, 7, 0.5, 0)
	local top = compact and 6 or 46
	local reserve = self.ShowProfile and 64 or 0
	self.TabListFrame.Position = UDim2.fromOffset(0, top)
	self.TabListFrame.Size = UDim2.new(1, 0, 1, -(top + reserve))
	self.ResizeHandle.Visible = not self.Minimized and not self.Maximized
	for _, tab in ipairs(self.TabsList) do
		tab:_SetCompact(compact)
	end

	self:_UpdateHandle()
	local target = UDim2.fromOffset(w, self.Minimized and TOPBAR or h)
	if animate then
		Animation.Tween(self.Main, { Size = target }, Animation.Normal)
	else
		self.Main.Size = target
	end
end

-- Shows / hides the drag handle that sits under the window (hidden while the window is hidden or maximized)
function Window:_UpdateHandle()
	local zone = self.DragZone
	if not zone then
		return
	end
	local on = self.ShowDragHandle and self.Visible and not self.Maximized
	local info = on and Animation.Normal or Animation.Fast
	if on then
		zone.Visible = true
	end
	Animation.Tween(self.DragBar, { BackgroundTransparency = on and 0.05 or 1 }, info)
	Animation.Tween(self.DragStroke, { Transparency = on and 0.3 or 1 }, info)
	Animation.Tween(self.DragPill, { BackgroundTransparency = on and 0.1 or 1 }, info, function()
		local still = self.ShowDragHandle and self.Visible and not self.Maximized
		if not still and zone.Parent then
			zone.Visible = false
		end
	end)
end

function Window:SetDragHandle(visible)
	self.ShowDragHandle = visible ~= false
	self:_UpdateHandle()
end

function Window:Show()
	if self.Destroyed or self.Visible then
		return
	end
	self.Visible = true
	self._token += 1
	self.Main.Visible = true
	self:_UpdateHandle()
	Animation.Tween(self.Scale, { Scale = 1 }, Animation.Pop)
	Animation.Tween(self.Main, { GroupTransparency = 0 }, Animation.Normal)
end

function Window:Hide()
	if self.Destroyed or not self.Visible then
		return
	end
	self.Visible = false
	self._token += 1
	local token = self._token
	self:_UpdateHandle()
	Animation.Tween(self.Scale, { Scale = 0.94 }, Animation.Normal)
	Animation.Tween(self.Main, { GroupTransparency = 1 }, Animation.Normal, function()
		if self._token == token and not self.Destroyed then
			self.Main.Visible = false
		end
	end)
end

function Window:Toggle()
	if self.Visible then
		self:Hide()
	else
		self:Show()
	end
end

function Window:Minimize()
	if self.Destroyed or self.Minimized then
		return
	end
	self.Minimized = true
	self:_Layout(true)
	task.delay(Animation.Normal.Time, function()
		if self.Minimized and not self.Destroyed then
			self.Body.Visible = false
		end
	end)
end

function Window:Restore()
	if self.Destroyed or not self.Minimized then
		return
	end
	self.Minimized = false
	self.Body.Visible = true
	self:_Layout(true)
end

function Window:ToggleMinimize()
	if self.Minimized then
		self:Restore()
	else
		self:Minimize()
	end
end

----------------------------------------------------------------- tabs / search
function Window:ToggleMaximize()
	if self.Destroyed then
		return
	end
	if self.Minimized then
		self:Restore()
	end
	if self.Maximized then
		self.Maximized = false
		self.RequestedSize = self._prevSize or UDim2.fromOffset(650, 450)
		Animation.Tween(self.Main, { Position = self._prevPosition or UDim2.fromScale(0.5, 0.5) }, Animation.Normal)
	else
		self._prevSize, self._prevPosition = self.RequestedSize, self.Main.Position
		self.Maximized = true
		self.RequestedSize = UDim2.new(1, -16, 1, -16)
		Animation.Tween(self.Main, { Position = UDim2.fromScale(0.5, 0.5) }, Animation.Normal)
	end
	self:_Layout(true)
end

-- Window:SetSize(UDim2.fromOffset(700, 480))
function Window:SetSize(size)
	if typeof(size) == "UDim2" and not self.Destroyed then
		self.Maximized = false
		self.RequestedSize = size
		self:_Layout(true)
	end
end

-- Floating button picture: Roblox asset id (number, "123456" or "rbxassetid://123456"). nil = letter / icon.
function Window:SetFloatingImage(image)
	local button = self.FloatingButton
	if not button then
		return
	end
	if self._fbGlyph then
		self._fbGlyph:Destroy()
		self._fbGlyph = nil
	end
	if type(image) == "number" then
		image = "rbxassetid://" .. image
	elseif type(image) == "string" and image:match("^%d+$") then
		image = "rbxassetid://" .. image
	end
	if type(image) == "string" and image ~= "" then
		local picture = Util.Create("ImageLabel", {
			Name = "Picture",
			Size = UDim2.fromScale(1, 1),
			Image = image,
			ScaleType = Enum.ScaleType.Crop,
			ZIndex = 21,
			Parent = button,
		})
		Util.Corner(picture, 100)
		self._fbGlyph = picture
	else
		local glyph = Icons.Create(self._fbFallback, { Size = UDim2.fromScale(1, 1), TextSize = 20, ZIndex = 21, Parent = button })
		Icons.Bind(glyph, "Background")
		self._fbGlyph = glyph
	end
end

function Window:CreateTab(opts)
	if type(opts) ~= "table" then
		opts = { Name = tostring(opts or "Tab") }
	end
	return Tabs.CreateTab(self, opts)
end

function Window:SelectTab(tab)
	if self.Destroyed or self.CurrentTab == tab then
		return
	end
	local old = self.CurrentTab
	self.CurrentTab = tab
	if old then
		old:_SetActive(false)
		Animation.Tween(old.Group, { GroupTransparency = 1 }, Animation.Fast, function()
			if self.CurrentTab ~= old and old.Group.Parent then
				old.Group.Visible = false
			end
		end)
	end
	tab:_SetActive(true)
	tab.Group.Position = UDim2.fromOffset(0, 10)
	tab.Group.GroupTransparency = 1
	tab.Group.Visible = true
	Animation.Tween(tab.Group, { GroupTransparency = 0, Position = UDim2.fromOffset(0, 0) }, Animation.Normal)
end

function Window:_Search(text)
	self.Query = text
	local firstMatch, currentCount
	for _, tab in ipairs(self.TabsList) do
		local count = tab:_ApplyFilter(text)
		if tab == self.CurrentTab then
			currentCount = count
		end
		if count > 0 and not firstMatch then
			firstMatch = tab
		end
	end
	if text ~= "" and currentCount == 0 and firstMatch then
		self:SelectTab(firstMatch)
	end
end

function Window:SetTitle(text)
	self.Title = tostring(text)
	self.TitleLabel.Text = self.Title
end

function Window:SetDescription(text)
	text = tostring(text or "")
	self.DescLabel.Text = text
	self.DescLabel.Visible = text ~= ""
end

----------------------------------------------------------------- extras
function Window:Notify(opts)
	return Notification.Notify(opts)
end

function Window:Confirm(opts)
	return Extras.Confirm(self._ctx, opts)
end

function Window:ContextMenu(items, position)
	return Extras.OpenContextMenu(self._ctx, items, position)
end

function Window:AttachContextMenu(guiObject, items)
	Extras.AttachContextMenu(self._ctx, guiObject, items)
end

function Window:AttachTooltip(guiObject, text)
	return self.Tooltip.Attach(guiObject, text)
end

----------------------------------------------------------------- theme
function Window:SetTheme(name) return ThemeManager.SetTheme(name) end
function Window:GetThemes() return ThemeManager.GetThemes() end
function Window:CreateTheme(name, colors) return ThemeManager.CreateTheme(name, colors) end

-- Adds a "Theme" tab: theme picker + live colour editing (edits are stored in a theme called "Custom")
function Window:CreateThemeEditor(tabOpts)
	tabOpts = type(tabOpts) == "table" and tabOpts or {}
	local tab = self:CreateTab({ Name = tabOpts.Name or "Theme", Icon = tabOpts.Icon or "palette" })
	local picker = tab:CreateSection("Theme")
	local dropdown = picker:CreateDropdown({
		Name = "Theme",
		Description = "Switch the colour theme of the whole UI",
		Options = ThemeManager.GetThemes(),
		Default = ThemeManager.CurrentName,
		Save = false,
		Callback = function(name)
			ThemeManager.SetTheme(name)
		end,
	})
	local editor = tab:CreateSection("Customize")
	local pickers, lastCount = {}, #ThemeManager.Order
	for _, key in ipairs({ "Accent", "Background", "Sidebar", "Panel", "Text" }) do
		pickers[key] = editor:CreateColorPicker({
			Name = key,
			Default = ThemeManager.Get(key),
			Save = false,
			Callback = function(color)
				ThemeManager.SetColor(key, color, true)
			end,
		})
	end
	editor:CreateButton({
		Name = "Reset to Sky Blue",
		Callback = function()
			ThemeManager.SetTheme("Sky Blue")
		end,
	})
	self.Maid:Give(ThemeManager.Observe(function()
		if self.Destroyed then
			return
		end
		for key, element in pairs(pickers) do
			element:Set(ThemeManager.Get(key), true)
		end
		if #ThemeManager.Order ~= lastCount then
			lastCount = #ThemeManager.Order
			dropdown:Refresh(ThemeManager.GetThemes())
		end
		dropdown:Set(ThemeManager.CurrentName, true)
	end))
	return tab
end

----------------------------------------------------------------- config
function Window:SaveConfig(name) return self.Config:Save(name) end
function Window:LoadConfig(name, silent) return self.Config:Load(name, silent) end
function Window:ResetConfig() return self.Config:Reset() end
function Window:SetConfigName(name) return self.Config:SetName(name) end
function Window:GetConfigName() return self.Config:GetName() end
function Window:GetConfig() return self.Config:Get() end
function Window:ListConfigs() return self.Config:List() end
function Window:SetStorageAdapter(adapter) self.Config:SetAdapter(adapter) end

-- Adds a "Config" tab with name box + Save / Load / Reset buttons
function Window:CreateConfigTab(tabOpts)
	tabOpts = type(tabOpts) == "table" and tabOpts or {}
	local tab = self:CreateTab({ Name = tabOpts.Name or "Config", Icon = tabOpts.Icon or "config" })
	local section = tab:CreateSection("Config")
	section:CreateInput({
		Name = "Config name",
		Default = self.Config:GetName(),
		Save = false,
		Callback = function(text)
			if not self:SetConfigName(text) then
				self:Notify({ Title = "Config", Content = "Invalid config name", Type = "Warning" })
			end
		end,
	})
	local function report(ok, info, okText)
		if ok then
			self:Notify({ Title = "Config", Content = okText, Type = "Success" })
		else
			self:Notify({ Title = "Config", Content = tostring(info), Type = "Error" })
		end
	end
	section:CreateButton({ Name = "Save config", Callback = function()
		local ok, err = self:SaveConfig()
		report(ok, err, "Saved '" .. self:GetConfigName() .. "'")
	end })
	section:CreateButton({ Name = "Load config", Callback = function()
		local ok, info = self:LoadConfig()
		report(ok, info, "Loaded '" .. self:GetConfigName() .. "'")
	end })
	section:CreateButton({ Name = "Reset to defaults", Callback = function()
		self:ResetConfig()
		report(true, nil, "All values reset")
	end })
	section:CreateParagraph({ Title = "Storage", Content = self.Config:Describe() })
	return tab
end

----------------------------------------------------------------- destroy
function Window:Destroy()
	if self.Destroyed then
		return
	end
	self.Destroyed = true
	self.Visible = false
	self.Maid:Clean()
	Util.Safe("OnDestroy", self.OnDestroy)
end

return Window
end

sources["Modules/Animation"] = function(script, require)
--!nonstrict
-- SkypUI/Modules/Animation (ModuleScript): shared tween presets
local TweenService = game:GetService("TweenService")

local Animation = {}

local function info(time, style, direction)
	return TweenInfo.new(time, style or Enum.EasingStyle.Quint, direction or Enum.EasingDirection.Out)
end

Animation.Fast = info(0.15, Enum.EasingStyle.Quad)
Animation.Normal = info(0.25)
Animation.Slow = info(0.4)
Animation.Pop = info(0.3, Enum.EasingStyle.Back)

function Animation.Tween(instance, props, tweenInfo, onDone)
	local tween = TweenService:Create(instance, tweenInfo or Animation.Normal, props)
	if onDone then
		tween.Completed:Once(function()
			onDone()
		end)
	end
	tween:Play()
	return tween
end

-- Hover / press colour feedback. `theme` is the ThemeManager module (passed in to avoid a circular require).
function Animation.Hover(button, target, theme, normalKey, hoverKey, pressKey, maid)
	local hovering = false
	local function to(key)
		Animation.Tween(target, { BackgroundColor3 = theme.Get(key) }, Animation.Fast)
	end
	maid:Give(button.MouseEnter:Connect(function()
		hovering = true
		to(hoverKey)
	end))
	maid:Give(button.MouseLeave:Connect(function()
		hovering = false
		to(normalKey)
	end))
	if pressKey then
		maid:Give(button.MouseButton1Down:Connect(function()
			to(pressKey)
		end))
		maid:Give(button.MouseButton1Up:Connect(function()
			to(hovering and hoverKey or normalKey)
		end))
	end
end

return Animation
end

sources["Modules/ConfigManager"] = function(script, require)
--!nonstrict
-- SkypUI/Modules/ConfigManager (ModuleScript)
-- The manager only talks to a *Storage Adapter*:
--   adapter:Write(name, jsonString) -> ok, err
--   adapter:Read(name) -> jsonString | nil
--   adapter:Delete(name) -> ok, err
--   adapter:List() -> { names }
--   adapter.Persistent (boolean) - whether data survives the session
-- Built-in adapters: Memory (session only), Custom (your own functions, e.g. via a RemoteFunction to a server DataStore),
-- File (only works where a file API exists; otherwise it reports unavailable instead of pretending to save).
local HttpService = game:GetService("HttpService")

local ConfigManager = {}
ConfigManager.__index = ConfigManager
ConfigManager.Adapters = {}

----------------------------------------------------------------- adapters
function ConfigManager.Adapters.Memory()
	local store = {}
	return {
		Name = "Memory",
		Persistent = false,
		Write = function(_, name, data) store[name] = data return true end,
		Read = function(_, name) return store[name] end,
		Delete = function(_, name) store[name] = nil return true end,
		List = function()
			local list = {}
			for name in pairs(store) do table.insert(list, name) end
			table.sort(list)
			return list
		end,
	}
end

-- callbacks = { Write = function(name, json), Read = function(name), Delete = function(name), List = function(), Persistent = true/false, Name = "..." }
function ConfigManager.Adapters.Custom(callbacks)
	assert(type(callbacks) == "table" and callbacks.Write and callbacks.Read, "Custom adapter needs Write and Read")
	return {
		Name = callbacks.Name or "Custom",
		Persistent = callbacks.Persistent == true,
		Write = function(_, name, data) return callbacks.Write(name, data) end,
		Read = function(_, name) return callbacks.Read(name) end,
		Delete = function(_, name) if callbacks.Delete then return callbacks.Delete(name) end return false, "Delete not supported" end,
		List = function() if callbacks.List then return callbacks.List() end return {} end,
	}
end

local function lookup(name)
	local ok, value = pcall(function() return getfenv()[name] end)
	return ok and value or nil
end

function ConfigManager.Adapters.File(folder)
	folder = folder or "SkypUI"
	local writefile, readfile, isfile, delfile = lookup("writefile"), lookup("readfile"), lookup("isfile"), lookup("delfile")
	local listfiles, makefolder, isfolder = lookup("listfiles"), lookup("makefolder"), lookup("isfolder")
	local available = type(writefile) == "function" and type(readfile) == "function" and type(isfile) == "function"
	local unavailable = "File storage is not available in this environment"
	if available and type(makefolder) == "function" and type(isfolder) == "function" and not isfolder(folder) then
		pcall(makefolder, folder)
	end
	local function path(name) return folder .. "/" .. name .. ".json" end
	return {
		Name = "File",
		Persistent = available,
		Available = available,
		Write = function(_, name, data)
			if not available then return false, unavailable end
			local ok, err = pcall(writefile, path(name), data)
			return ok, not ok and tostring(err) or nil
		end,
		Read = function(_, name)
			if not available or not isfile(path(name)) then return nil end
			local ok, data = pcall(readfile, path(name))
			return ok and data or nil
		end,
		Delete = function(_, name)
			if not available or type(delfile) ~= "function" then return false, unavailable end
			local ok, err = pcall(delfile, path(name))
			return ok, not ok and tostring(err) or nil
		end,
		List = function()
			local names = {}
			if available and type(listfiles) == "function" then
				local ok, files = pcall(listfiles, folder)
				if ok then
					for _, file in ipairs(files) do
						local n = tostring(file):match("([^/\\]+)%.json$")
						if n then table.insert(names, n) end
					end
				end
			end
			table.sort(names)
			return names
		end,
	}
end

----------------------------------------------------------------- (de)serialisation
local function encode(value)
	local kind = typeof(value)
	if kind == "Color3" then
		return { __t = "Color3", r = value.R, g = value.G, b = value.B }
	elseif kind == "EnumItem" then
		return { __t = "KeyCode", name = value.Name }
	end
	return value
end

local function decode(value)
	if type(value) == "table" and value.__t == "Color3" then
		return Color3.new(tonumber(value.r) or 0, tonumber(value.g) or 0, tonumber(value.b) or 0)
	elseif type(value) == "table" and value.__t == "KeyCode" then
		local ok, key = pcall(function() return Enum.KeyCode[value.name] end)
		return ok and key or Enum.KeyCode.Unknown
	end
	return value
end

----------------------------------------------------------------- manager
function ConfigManager.new(adapter, name)
	local self = setmetatable({}, ConfigManager)
	self.Adapter = adapter or ConfigManager.Adapters.Memory()
	self.Name = tostring(name or "default")
	self.Items = {}
	return self
end

function ConfigManager:SetAdapter(adapter)
	assert(type(adapter) == "table" and adapter.Write and adapter.Read, "Invalid storage adapter")
	self.Adapter = adapter
end

function ConfigManager:SetName(name)
	name = tostring(name or ""):gsub("[^%w_%-%. ]", ""):gsub("^%s+", ""):gsub("%s+$", "")
	if name == "" then
		return false
	end
	self.Name = name
	return true
end

function ConfigManager:GetName()
	return self.Name
end

function ConfigManager:Describe()
	if self.Adapter.Persistent then
		return ("Storage: %s adapter (persistent)."):format(tostring(self.Adapter.Name))
	end
	return ("Storage: %s adapter. Values are NOT saved after you leave the game. Provide a persistent adapter (Storage option) to keep them."):format(tostring(self.Adapter.Name))
end

-- Returns the final (unique) flag used
function ConfigManager:Register(flag, element)
	flag = tostring(flag)
	local final, n = flag, 1
	while self.Items[final] do
		n += 1
		final = ("%s #%d"):format(flag, n)
	end
	self.Items[final] = element
	return final
end

function ConfigManager:Unregister(flag)
	self.Items[flag] = nil
end

function ConfigManager:Get()
	local values = {}
	for flag, element in pairs(self.Items) do
		local ok, value = pcall(function() return element:Get() end)
		if ok then
			values[flag] = value
		end
	end
	return values
end

function ConfigManager:Save(name)
	name = name or self.Name
	local encoded = {}
	for flag, value in pairs(self:Get()) do
		encoded[flag] = encode(value)
	end
	local okJson, json = pcall(HttpService.JSONEncode, HttpService, { version = 1, values = encoded })
	if not okJson then
		return false, tostring(json)
	end
	local okCall, okWrite, err = pcall(self.Adapter.Write, self.Adapter, name, json)
	if not okCall then
		return false, tostring(okWrite)
	end
	if not okWrite then
		return false, err or "Adapter refused to write"
	end
	return true
end

function ConfigManager:Load(name, silent)
	name = name or self.Name
	local okCall, json = pcall(self.Adapter.Read, self.Adapter, name)
	if not okCall then
		return false, tostring(json)
	end
	if type(json) ~= "string" then
		return false, "Config not found"
	end
	local okDecode, data = pcall(HttpService.JSONDecode, HttpService, json)
	if not okDecode or type(data) ~= "table" or type(data.values) ~= "table" then
		return false, "Config data is corrupted"
	end
	local applied = 0
	for flag, value in pairs(data.values) do
		local element = self.Items[flag]
		if element then
			local ok, err = pcall(function() element:Set(decode(value), silent) end)
			if ok then
				applied += 1
			else
				warn(("[SkypUI] Could not apply '%s': %s"):format(flag, tostring(err)))
			end
		end
	end
	return true, applied
end

function ConfigManager:Reset()
	for flag, element in pairs(self.Items) do
		local ok, err = pcall(function() element:Set(element.Default) end)
		if not ok then
			warn(("[SkypUI] Could not reset '%s': %s"):format(flag, tostring(err)))
		end
	end
	return true
end

function ConfigManager:List()
	local ok, list = pcall(self.Adapter.List, self.Adapter)
	return ok and list or {}
end

function ConfigManager:Delete(name)
	local ok, res, err = pcall(self.Adapter.Delete, self.Adapter, name or self.Name)
	if not ok then
		return false, tostring(res)
	end
	return res, err
end

return ConfigManager
end

sources["Modules/Extras"] = function(script, require)
--!nonstrict
-- SkypUI/Modules/Extras (ModuleScript): Tooltip, Confirm dialog, Context menu, Loading screen
-- `ctx` is { Gui = ScreenGui, Maid = Maid } supplied by the Window.
local Root = script.Parent.Parent
local Util = require(script.Parent.Util)
local Animation = require(script.Parent.Animation)
local ThemeManager = require(Root.Core.ThemeManager)

local Extras = {}

----------------------------------------------------------------- Tooltip
function Extras.CreateTooltip(ctx)
	local tip = Util.Create("Frame", {
		Name = "Tooltip",
		Visible = false,
		ZIndex = 500,
		Size = UDim2.new(0, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.XY,
		BackgroundColor3 = ThemeManager.Get("Panel"),
		Parent = ctx.Gui,
	})
	ThemeManager.Bind(tip, { BackgroundColor3 = "Panel" })
	Util.Corner(tip, 6)
	local stroke = Util.Stroke(tip, 1)
	ThemeManager.Bind(stroke, { Color = "Stroke" })
	Util.Padding(tip, 6, 10, 6, 10)
	local label = Util.Create("TextLabel", {
		ZIndex = 501,
		Size = UDim2.new(0, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.XY,
		TextSize = 12,
		TextWrapped = true,
		TextXAlignment = Enum.TextXAlignment.Left,
		Parent = tip,
	})
	ThemeManager.Bind(label, { TextColor3 = "Text" })
	Util.Create("UISizeConstraint", { MaxSize = Vector2.new(220, math.huge), Parent = label })

	local service = {}
	function service.Attach(guiObject, text)
		local handle = { Text = text }
		local hovering = false
		local function place()
			local mouse, viewport, size = Util.GetMouse(), ctx.Gui.AbsoluteSize, tip.AbsoluteSize
			tip.Position = UDim2.fromOffset(
				math.clamp(mouse.X + 14, 4, math.max(4, viewport.X - size.X - 4)),
				math.clamp(mouse.Y + 18, 4, math.max(4, viewport.Y - size.Y - 4))
			)
		end
		ctx.Maid:Give(guiObject.MouseEnter:Connect(function()
			if tostring(handle.Text or "") == "" then
				return
			end
			hovering = true
			label.Text = tostring(handle.Text)
			tip.Visible = true
			place()
		end))
		ctx.Maid:Give(guiObject.MouseMoved:Connect(function()
			if hovering then
				place()
			end
		end))
		ctx.Maid:Give(guiObject.MouseLeave:Connect(function()
			hovering = false
			tip.Visible = false
		end))
		function handle:SetText(value)
			self.Text = value
		end
		return handle
	end
	return service
end

----------------------------------------------------------------- Confirm dialog
-- opts: Title, Content, ConfirmText, CancelText, Callback(boolean)
function Extras.Confirm(ctx, opts)
	opts = type(opts) == "table" and opts or {}
	local closed = false

	local overlay = Util.Create("TextButton", {
		Name = "ConfirmDialog",
		Text = "",
		BackgroundColor3 = Color3.new(0, 0, 0),
		BackgroundTransparency = 1,
		Size = UDim2.fromScale(1, 1),
		ZIndex = 400,
		Parent = ctx.Gui,
	})
	local card = Util.Create("Frame", {
		Active = true,
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0.5, 0.5),
		Size = UDim2.new(0, 320, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		Parent = overlay,
	})
	ThemeManager.Bind(card, { BackgroundColor3 = "Panel" })
	Util.Corner(card, 12)
	ThemeManager.Bind(Util.Stroke(card, 1), { Color = "Stroke" })
	Util.Padding(card, 16, 16, 16, 16)
	Util.List(card, 10)
	local scale = Util.Create("UIScale", { Scale = 0.9, Parent = card })
	Util.Create("UISizeConstraint", { MaxSize = Vector2.new(math.huge, math.huge), MinSize = Vector2.new(0, 0), Parent = card })

	local title = Util.Create("TextLabel", {
		Text = tostring(opts.Title or "Confirm"),
		Size = UDim2.new(1, 0, 0, 22),
		TextSize = 16,
		Font = Enum.Font.GothamBold,
		TextXAlignment = Enum.TextXAlignment.Left,
		LayoutOrder = 1,
		Parent = card,
	})
	ThemeManager.Bind(title, { TextColor3 = "Text" })
	local body = Util.Create("TextLabel", {
		Text = tostring(opts.Content or "Are you sure?"),
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		TextSize = 13,
		TextWrapped = true,
		TextXAlignment = Enum.TextXAlignment.Left,
		TextYAlignment = Enum.TextYAlignment.Top,
		LayoutOrder = 2,
		Parent = card,
	})
	ThemeManager.Bind(body, { TextColor3 = "SubText" })

	local row = Util.Create("Frame", { BackgroundTransparency = 1, Size = UDim2.new(1, 0, 0, 34), LayoutOrder = 3, Parent = card })
	local rowLayout = Util.List(row, 8, true)
	rowLayout.HorizontalAlignment = Enum.HorizontalAlignment.Right

	local function close(result)
		if closed then
			return
		end
		closed = true
		Animation.Tween(overlay, { BackgroundTransparency = 1 }, Animation.Fast)
		Animation.Tween(scale, { Scale = 0.9 }, Animation.Fast, function()
			overlay:Destroy()
		end)
		Util.Safe("Confirm callback", opts.Callback, result)
	end

	local function makeButton(text, order, accent)
		local b = Util.Create("TextButton", {
			Text = text,
			Size = UDim2.fromOffset(96, 34),
			TextSize = 13,
			Font = Enum.Font.GothamMedium,
			LayoutOrder = order,
			Parent = row,
		})
		Util.Corner(b, 8)
		if accent then
			ThemeManager.Bind(b, { BackgroundColor3 = "Accent", TextColor3 = "Background" })
		else
			ThemeManager.Bind(b, { BackgroundColor3 = "PanelHover", TextColor3 = "Text" })
		end
		return b
	end
	makeButton(tostring(opts.CancelText or "Cancel"), 1, false).Activated:Connect(function()
		close(false)
	end)
	makeButton(tostring(opts.ConfirmText or "Confirm"), 2, true).Activated:Connect(function()
		close(true)
	end)
	overlay.Activated:Connect(function()
		close(false)
	end)

	Animation.Tween(overlay, { BackgroundTransparency = 0.45 }, Animation.Normal)
	Animation.Tween(scale, { Scale = 1 }, Animation.Pop)
	return { Close = function() close(false) end }
end

----------------------------------------------------------------- Context menu
-- items: { { Name = "Copy", Callback = fn, Disabled = false }, { Divider = true }, ... } (or a function returning that table)
function Extras.OpenContextMenu(ctx, items, position)
	if type(items) == "function" then
		local ok, result = pcall(items)
		items = ok and result or nil
	end
	if type(items) ~= "table" or #items == 0 then
		return nil
	end
	position = position or Util.GetMouse()

	local catcher = Util.Create("TextButton", {
		Name = "ContextMenu",
		Text = "",
		BackgroundTransparency = 1,
		Size = UDim2.fromScale(1, 1),
		ZIndex = 450,
		Parent = ctx.Gui,
	})
	local menu = Util.Create("Frame", {
		Active = true,
		Position = UDim2.fromOffset(position.X, position.Y),
		Size = UDim2.new(0, 180, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		Parent = catcher,
	})
	ThemeManager.Bind(menu, { BackgroundColor3 = "Panel" })
	Util.Corner(menu, 8)
	ThemeManager.Bind(Util.Stroke(menu, 1), { Color = "Stroke" })
	Util.Padding(menu, 4, 4, 4, 4)
	Util.List(menu, 2)
	local scale = Util.Create("UIScale", { Scale = 0.92, Parent = menu })

	local function close()
		if catcher.Parent then
			catcher:Destroy()
		end
	end

	for index, item in ipairs(items) do
		if item.Divider then
			local line = Util.Create("Frame", { Size = UDim2.new(1, 0, 0, 1), LayoutOrder = index, Parent = menu })
			ThemeManager.Bind(line, { BackgroundColor3 = "Stroke" })
		else
			local b = Util.Create("TextButton", {
				Text = tostring(item.Name or "Item"),
				Size = UDim2.new(1, 0, 0, 30),
				TextSize = 13,
				TextXAlignment = Enum.TextXAlignment.Left,
				BackgroundTransparency = 1,
				LayoutOrder = index,
				Parent = menu,
			})
			Util.Corner(b, 6)
			Util.Padding(b, 0, 10, 0, 10)
			ThemeManager.Bind(b, { BackgroundColor3 = "PanelHover", TextColor3 = item.Disabled and "SubText" or "Text" })
			if not item.Disabled then
				b.MouseEnter:Connect(function()
					Animation.Tween(b, { BackgroundTransparency = 0 }, Animation.Fast)
				end)
				b.MouseLeave:Connect(function()
					Animation.Tween(b, { BackgroundTransparency = 1 }, Animation.Fast)
				end)
				b.Activated:Connect(function()
					close()
					Util.Safe("Context menu item '" .. tostring(item.Name) .. "'", item.Callback)
				end)
			end
		end
	end

	catcher.Activated:Connect(close)
	catcher.MouseButton2Click:Connect(close)
	Animation.Tween(scale, { Scale = 1 }, Animation.Fast)
	task.defer(function()
		if menu.Parent then
			local viewport, size = ctx.Gui.AbsoluteSize, menu.AbsoluteSize
			menu.Position = UDim2.fromOffset(
				math.clamp(position.X, 4, math.max(4, viewport.X - size.X - 4)),
				math.clamp(position.Y, 4, math.max(4, viewport.Y - size.Y - 4))
			)
		end
	end)
	return { Close = close }
end

-- Right click (mouse) or long press (touch) opens the menu
function Extras.AttachContextMenu(ctx, guiObject, items)
	ctx.Maid:Give(guiObject.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton2 then
			Extras.OpenContextMenu(ctx, items, Util.GetMouse())
		elseif input.UserInputType == Enum.UserInputType.Touch then
			local held = true
			local start = Vector2.new(input.Position.X, input.Position.Y)
			local conn
			conn = input:GetPropertyChangedSignal("UserInputState"):Connect(function()
				if input.UserInputState == Enum.UserInputState.End or input.UserInputState == Enum.UserInputState.Cancel then
					held = false
					conn:Disconnect()
				end
			end)
			task.delay(0.5, function()
				local now = Vector2.new(input.Position.X, input.Position.Y)
				if held and (now - start).Magnitude < 12 then
					Extras.OpenContextMenu(ctx, items, now)
				end
			end)
		end
	end))
end

----------------------------------------------------------------- Loading screen
-- opts: Title, Subtitle. Returns { SetProgress(0..1), SetText(title, subtitle), Close() }
function Extras.CreateLoading(opts)
	opts = type(opts) == "table" and opts or {}
	local gui = Util.Create("ScreenGui", {
		Name = "SkypUI_Loading",
		ResetOnSpawn = false,
		DisplayOrder = 2000,
		IgnoreGuiInset = true,
		ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
	})
	gui.Parent = opts.Parent or Util.GetGuiParent()

	local bg = Util.Create("Frame", { Size = UDim2.fromScale(1, 1), Active = true, Parent = gui })
	ThemeManager.Bind(bg, { BackgroundColor3 = "Background" })
	local center = Util.Create("CanvasGroup", {
		BackgroundTransparency = 1,
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0.5, 0.5),
		Size = UDim2.new(0, 300, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		Parent = bg,
	})
	Util.List(center, 10)
	local title = Util.Create("TextLabel", {
		Text = tostring(opts.Title or "SkypUI"),
		Size = UDim2.new(1, 0, 0, 36),
		TextSize = 30,
		Font = Enum.Font.GothamBold,
		LayoutOrder = 1,
		Parent = center,
	})
	ThemeManager.Bind(title, { TextColor3 = "Accent" })
	local subtitle = Util.Create("TextLabel", {
		Text = tostring(opts.Subtitle or "Loading..."),
		Size = UDim2.new(1, 0, 0, 18),
		TextSize = 13,
		LayoutOrder = 2,
		Parent = center,
	})
	ThemeManager.Bind(subtitle, { TextColor3 = "SubText" })
	local track = Util.Create("Frame", { Size = UDim2.new(1, 0, 0, 6), ClipsDescendants = true, LayoutOrder = 3, Parent = center })
	ThemeManager.Bind(track, { BackgroundColor3 = "Panel" })
	Util.Corner(track, 3)
	local fill = Util.Create("Frame", { Size = UDim2.fromScale(0.3, 1), Position = UDim2.fromScale(-0.3, 0), Parent = track })
	ThemeManager.Bind(fill, { BackgroundColor3 = "Accent" })
	Util.Corner(fill, 3)

	local obj = {}
	local determinate, closed = false, false
	task.spawn(function()
		while not determinate and not closed and gui.Parent do
			fill.Position = UDim2.fromScale(-0.3, 0)
			fill.Size = UDim2.fromScale(0.3, 1)
			local tween = Animation.Tween(fill, { Position = UDim2.fromScale(1, 0) },
				TweenInfo.new(1, Enum.EasingStyle.Quad, Enum.EasingDirection.InOut))
			tween.Completed:Wait()
		end
	end)

	function obj:SetProgress(value)
		if closed then
			return
		end
		if not determinate then
			determinate = true
			fill.Position = UDim2.fromScale(0, 0)
			fill.Size = UDim2.fromScale(0, 1)
		end
		Animation.Tween(fill, { Size = UDim2.fromScale(math.clamp(tonumber(value) or 0, 0, 1), 1) }, Animation.Normal)
	end
	function obj:SetText(newTitle, newSubtitle)
		if newTitle then title.Text = tostring(newTitle) end
		if newSubtitle then subtitle.Text = tostring(newSubtitle) end
	end
	function obj:Close()
		if closed then
			return
		end
		closed = true
		Animation.Tween(center, { GroupTransparency = 1 }, Animation.Normal)
		Animation.Tween(bg, { BackgroundTransparency = 1 }, Animation.Slow, function()
			gui:Destroy()
		end)
	end
	obj.Destroy = function() closed = true gui:Destroy() end
	return obj
end

return Extras
end

sources["Modules/Icons"] = function(script, require)
--!nonstrict
-- SkypUI/Modules/Icons (ModuleScript)
-- Icon names map to simple text glyphs. You can also pass "rbxassetid://123", a number (asset id) or any short text/emoji.
local Root = script.Parent.Parent
local Util = require(script.Parent.Util)
local ThemeManager = require(Root.Core.ThemeManager)

local Icons = {}

Icons.Map = {
	default = "◆", home = "⌂", settings = "⚙", user = "☺", star = "★", info = "ℹ", search = "⌕",
	combat = "⚔", world = "◍", tools = "⚒", palette = "✎", bell = "🔔", lock = "🔒", code = "‹›",
	list = "☰", heart = "♥", bolt = "⚡", check = "✓", close = "✕", eye = "◉", config = "💾",
	theme = "✎", misc = "…",
}

local function isImage(icon)
	return type(icon) == "string" and (icon:find("^rbxassetid://") ~= nil or icon:find("^rbxasset://") ~= nil)
end

function Icons.Create(icon, props)
	if type(icon) == "number" then
		icon = "rbxassetid://" .. icon
	end
	props = props or {}
	if isImage(icon) then
		props.Image = icon
		return Util.Create("ImageLabel", props)
	end
	local glyph = Icons.Map[tostring(icon or "default"):lower()]
	if not glyph then
		glyph = (type(icon) == "string" and #icon > 0 and #icon <= 8) and icon or Icons.Map.default
	end
	props.Text = glyph
	props.TextSize = props.TextSize or 18
	props.Font = Enum.Font.GothamBold
	return Util.Create("TextLabel", props)
end

function Icons.ColorProp(inst)
	return inst:IsA("ImageLabel") and "ImageColor3" or "TextColor3"
end

function Icons.Bind(inst, key)
	ThemeManager.Bind(inst, { [Icons.ColorProp(inst)] = key })
end

return Icons
end

sources["Modules/Notification"] = function(script, require)
--!nonstrict
-- SkypUI/Modules/Notification (ModuleScript): stacked toast notifications (Success / Warning / Error / Info)
local Root = script.Parent.Parent
local Util = require(script.Parent.Util)
local Animation = require(script.Parent.Animation)
local ThemeManager = require(Root.Core.ThemeManager)

local Notification = {}
local gui, holder
local counter = 0
local active = {}
local MAX_VISIBLE = 6

local STYLES = {
	Success = { "Success", "✓" },
	Warning = { "Warning", "!" },
	Error = { "Error", "✕" },
	Info = { "Info", "i" },
}

local function ensureHost()
	if gui and gui.Parent then
		return
	end
	active = {}
	gui = Util.Create("ScreenGui", {
		Name = "SkypUI_Notifications",
		ResetOnSpawn = false,
		DisplayOrder = 1000,
		IgnoreGuiInset = true,
		ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
	})
	gui.Parent = Util.GetGuiParent()
	holder = Util.Create("Frame", {
		Name = "Holder",
		BackgroundTransparency = 1,
		AnchorPoint = Vector2.new(1, 1),
		Position = UDim2.new(1, -14, 1, -14),
		Size = UDim2.new(1, -28, 1, -28),
		Parent = gui,
	})
	Util.Create("UISizeConstraint", { MaxSize = Vector2.new(320, math.huge), Parent = holder })
	Util.Create("UIListLayout", {
		Padding = UDim.new(0, 8),
		SortOrder = Enum.SortOrder.LayoutOrder,
		VerticalAlignment = Enum.VerticalAlignment.Bottom,
		Parent = holder,
	})
end

-- opts: Title, Content, Duration (seconds, 0 = stays until clicked), Type, Icon
function Notification.Notify(opts)
	if type(opts) ~= "table" then
		opts = { Content = tostring(opts) }
	end
	ensureHost()
	counter += 1
	local style = STYLES[opts.Type] or STYLES.Info
	local color = ThemeManager.Get(style[1])
	local duration = tonumber(opts.Duration) or 4
	local handle = {}

	local wrapper = Util.Create("Frame", {
		Name = "Notification",
		BackgroundTransparency = 1,
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		LayoutOrder = counter,
		Parent = holder,
	})
	local card = Util.Create("TextButton", {
		Name = "Card",
		Text = "",
		Size = UDim2.new(1, 0, 0, 52),
		AutomaticSize = Enum.AutomaticSize.Y,
		Position = UDim2.new(1.2, 0, 0, 0),
		BackgroundColor3 = ThemeManager.Get("Panel"),
		Parent = wrapper,
	})
	Util.Corner(card, 10)
	Util.Create("UIStroke", { Color = ThemeManager.Get("Stroke"), Thickness = 1, Parent = card })
	Util.Padding(card, 12, 12, 12, 12)

	local badge = Util.Create("Frame", {
		Name = "Icon",
		Size = UDim2.fromOffset(28, 28),
		BackgroundColor3 = color,
		BackgroundTransparency = 0.8,
		Parent = card,
	})
	Util.Corner(badge, 14)
	Util.Create("TextLabel", {
		Size = UDim2.fromScale(1, 1),
		Text = tostring(opts.Icon or style[2]),
		TextColor3 = color,
		TextSize = 15,
		Font = Enum.Font.GothamBold,
		Parent = badge,
	})

	local textFrame = Util.Create("Frame", {
		BackgroundTransparency = 1,
		Position = UDim2.fromOffset(38, 0),
		Size = UDim2.new(1, -38, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		Parent = card,
	})
	Util.List(textFrame, 2)
	Util.Create("TextLabel", {
		Text = tostring(opts.Title or opts.Type or "Notification"),
		Size = UDim2.new(1, 0, 0, 18),
		TextSize = 14,
		Font = Enum.Font.GothamBold,
		TextColor3 = ThemeManager.Get("Text"),
		TextXAlignment = Enum.TextXAlignment.Left,
		TextTruncate = Enum.TextTruncate.AtEnd,
		LayoutOrder = 1,
		Parent = textFrame,
	})
	local content = tostring(opts.Content or opts.Description or "")
	if content ~= "" then
		Util.Create("TextLabel", {
			Text = content,
			Size = UDim2.new(1, 0, 0, 0),
			AutomaticSize = Enum.AutomaticSize.Y,
			TextSize = 12,
			TextWrapped = true,
			TextColor3 = ThemeManager.Get("SubText"),
			TextXAlignment = Enum.TextXAlignment.Left,
			TextYAlignment = Enum.TextYAlignment.Top,
			LayoutOrder = 2,
			Parent = textFrame,
		})
	end

	local dismissed = false
	local function dismiss()
		if dismissed then
			return
		end
		dismissed = true
		local index = table.find(active, handle)
		if index then
			table.remove(active, index)
		end
		if not wrapper.Parent then
			return
		end
		Animation.Tween(card, { Position = UDim2.new(1.2, 0, 0, 0) }, Animation.Fast, function()
			if not wrapper.Parent then
				return
			end
			wrapper.AutomaticSize = Enum.AutomaticSize.None
			wrapper.Size = UDim2.new(1, 0, 0, wrapper.AbsoluteSize.Y)
			Animation.Tween(wrapper, { Size = UDim2.new(1, 0, 0, 0) }, Animation.Fast, function()
				wrapper:Destroy()
			end)
		end)
	end
	handle.Dismiss = dismiss
	card.Activated:Connect(dismiss)

	table.insert(active, handle)
	if #active > MAX_VISIBLE then
		active[1].Dismiss()
	end

	Animation.Tween(card, { Position = UDim2.new(0, 0, 0, 0) }, Animation.Normal)
	if duration > 0 and duration < math.huge then
		task.delay(duration, dismiss)
	end
	return handle
end

function Notification.Destroy()
	if gui then
		gui:Destroy()
	end
	gui, holder, active = nil, nil, {}
end

return Notification
end

sources["Modules/Util"] = function(script, require)
--!nonstrict
-- SkypUI/Modules/Util (ModuleScript): instance helpers, Maid (connection cleanup), drag helpers
local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local GuiService = game:GetService("GuiService")

local Util = {}

----------------------------------------------------------------- Maid
local Maid = {}
Maid.__index = Maid

function Maid.new()
	return setmetatable({ _tasks = {} }, Maid)
end

function Maid:Give(task)
	table.insert(self._tasks, task)
	return task
end

function Maid:Clean()
	local tasks = self._tasks
	self._tasks = {}
	for _, t in ipairs(tasks) do
		local kind = typeof(t)
		if kind == "RBXScriptConnection" then
			t:Disconnect()
		elseif kind == "Instance" then
			t:Destroy()
		elseif kind == "function" then
			pcall(t)
		elseif kind == "table" and type(t.Destroy) == "function" then
			pcall(t.Destroy, t)
		end
	end
end
Maid.Destroy = Maid.Clean
Util.Maid = Maid

----------------------------------------------------------------- Instances
function Util.Create(className, props, children)
	local inst = Instance.new(className)
	if inst:IsA("GuiObject") then
		inst.BorderSizePixel = 0
	end
	if inst:IsA("TextLabel") or inst:IsA("ImageLabel") or inst:IsA("ScrollingFrame") then
		inst.BackgroundTransparency = 1
	end
	if inst:IsA("GuiButton") then
		inst.AutoButtonColor = false
	end
	if inst:IsA("TextLabel") or inst:IsA("TextButton") or inst:IsA("TextBox") then
		inst.Font = Enum.Font.Gotham
		inst.TextSize = 14
		inst.TextColor3 = Color3.new(1, 1, 1)
	end
	local parent
	for key, value in pairs(props or {}) do
		if key == "Parent" then
			parent = value
		else
			inst[key] = value
		end
	end
	for _, child in ipairs(children or {}) do
		child.Parent = inst
	end
	inst.Parent = parent
	return inst
end

function Util.Corner(parent, radius)
	return Util.Create("UICorner", { CornerRadius = UDim.new(0, radius or 8), Parent = parent })
end

function Util.Stroke(parent, thickness)
	return Util.Create("UIStroke", {
		Thickness = thickness or 1,
		ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
		Parent = parent,
	})
end

function Util.Padding(parent, top, right, bottom, left)
	return Util.Create("UIPadding", {
		PaddingTop = UDim.new(0, top or 0),
		PaddingRight = UDim.new(0, right or top or 0),
		PaddingBottom = UDim.new(0, bottom or top or 0),
		PaddingLeft = UDim.new(0, left or right or top or 0),
		Parent = parent,
	})
end

function Util.List(parent, padding, horizontal)
	return Util.Create("UIListLayout", {
		Padding = UDim.new(0, padding or 0),
		SortOrder = Enum.SortOrder.LayoutOrder,
		FillDirection = horizontal and Enum.FillDirection.Horizontal or Enum.FillDirection.Vertical,
		Parent = parent,
	})
end

----------------------------------------------------------------- Misc
function Util.GetGuiParent()
	local player = Players.LocalPlayer
	assert(player, "[SkypUI] SkypUI must run on the client (LocalScript).")
	return player:WaitForChild("PlayerGui")
end

function Util.IsMobile()
	return UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled
end

function Util.IsPointer(input)
	return input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch
end

-- Mouse position in the same coordinate space as a ScreenGui (IgnoreGuiInset = false)
function Util.GetMouse()
	return UserInputService:GetMouseLocation() - GuiService:GetGuiInset()
end

-- Calls fn inside pcall and warns instead of breaking the UI when a user callback errors
function Util.Safe(label, fn, ...)
	if type(fn) ~= "function" then
		return false
	end
	local ok, err = pcall(fn, ...)
	if not ok then
		warn(("[SkypUI] Error in %s: %s"):format(tostring(label), tostring(err)))
	end
	return ok
end

function Util.Round(value, increment)
	increment = (increment and increment > 0) and increment or 1
	local rounded = math.floor(value / increment + 0.5) * increment
	return tonumber(string.format("%.8g", rounded)) or rounded
end

----------------------------------------------------------------- Dragging
-- Slider-like dragging that works with mouse and touch. onUpdate(Vector2 position, began)
function Util.BindDrag(target, maid, scrollLock, onUpdate)
	local active, activeInput = false, nil

	local function isEnd(input)
		if input == activeInput then
			return true
		end
		return activeInput ~= nil
			and activeInput.UserInputType == Enum.UserInputType.MouseButton1
			and input.UserInputType == Enum.UserInputType.MouseButton1
	end

	maid:Give(target.InputBegan:Connect(function(input)
		if Util.IsPointer(input) then
			active, activeInput = true, input
			if scrollLock then
				scrollLock.ScrollingEnabled = false
			end
			onUpdate(Vector2.new(input.Position.X, input.Position.Y), true)
		end
	end))
	maid:Give(UserInputService.InputChanged:Connect(function(input)
		if active and (input == activeInput or input.UserInputType == Enum.UserInputType.MouseMovement) then
			onUpdate(Vector2.new(input.Position.X, input.Position.Y), false)
		end
	end))
	maid:Give(UserInputService.InputEnded:Connect(function(input)
		if active and isEnd(input) then
			active, activeInput = false, nil
			if scrollLock then
				scrollLock.ScrollingEnabled = true
			end
		end
	end))
end

-- Moves `target` when `handle` is dragged. Returned table has .Moved (true if last gesture was a drag)
-- keepBottom = true keeps ~30px of screen free under the target (room for a drag handle placed below it)
function Util.Draggable(handle, target, maid, gui, keepBottom)
	local state = { Moved = false }
	local dragging, tracked, startInput, startPos, startAbs = false, nil, nil, nil, nil

	maid:Give(handle.InputBegan:Connect(function(input)
		if Util.IsPointer(input) then
			dragging, tracked = true, input
			state.Moved = false
			startInput = Vector2.new(input.Position.X, input.Position.Y)
			startPos = target.Position
			startAbs = target.AbsolutePosition
		end
	end))
	maid:Give(UserInputService.InputChanged:Connect(function(input)
		if not dragging then
			return
		end
		if input == tracked or input.UserInputType == Enum.UserInputType.MouseMovement then
			local delta = Vector2.new(input.Position.X, input.Position.Y) - startInput
			if delta.Magnitude > 6 then
				state.Moved = true
			end
			if not state.Moved then
				return
			end
			local viewport, size = gui.AbsoluteSize, target.AbsoluteSize
			local nx = math.clamp(startAbs.X + delta.X, 60 - size.X, viewport.X - 60)
			local maxY = keepBottom and math.max(0, viewport.Y - size.Y - 30) or (viewport.Y - 40)
			local ny = math.clamp(startAbs.Y + delta.Y, 0, maxY)
			local d = Vector2.new(nx, ny) - startAbs
			target.Position = UDim2.new(
				startPos.X.Scale, startPos.X.Offset + d.X,
				startPos.Y.Scale, startPos.Y.Offset + d.Y
			)
		end
	end))
	maid:Give(UserInputService.InputEnded:Connect(function(input)
		if dragging and (input == tracked or (tracked.UserInputType == Enum.UserInputType.MouseButton1
			and input.UserInputType == Enum.UserInputType.MouseButton1)) then
			dragging = false
		end
	end))
	return state
end

return Util
end

sources["Themes/Crimson"] = function(script, require)
--!nonstrict
-- SkypUI/Themes/Crimson (ModuleScript)
return {
	Name = "Crimson",
	Colors = {
		Background = Color3.fromRGB(17, 9, 11),
		Topbar = Color3.fromRGB(25, 12, 15),
		Sidebar = Color3.fromRGB(21, 11, 14),
		Panel = Color3.fromRGB(36, 19, 23),
		PanelHover = Color3.fromRGB(50, 27, 32),
		Stroke = Color3.fromRGB(76, 40, 48),
		Accent = Color3.fromRGB(225, 29, 72),
		Text = Color3.fromRGB(255, 255, 255),
		SubText = Color3.fromRGB(148, 163, 184),
		Success = Color3.fromRGB(34, 197, 94),
		Warning = Color3.fromRGB(245, 158, 11),
		Error = Color3.fromRGB(239, 68, 68),
		Info = Color3.fromRGB(225, 29, 72),
	},
}
end

sources["Themes/Emerald"] = function(script, require)
--!nonstrict
-- SkypUI/Themes/Emerald (ModuleScript)
return {
	Name = "Emerald",
	Colors = {
		Background = Color3.fromRGB(8, 16, 16),
		Topbar = Color3.fromRGB(11, 22, 22),
		Sidebar = Color3.fromRGB(10, 19, 19),
		Panel = Color3.fromRGB(17, 32, 31),
		PanelHover = Color3.fromRGB(24, 45, 43),
		Stroke = Color3.fromRGB(35, 60, 57),
		Accent = Color3.fromRGB(16, 185, 129),
		Text = Color3.fromRGB(255, 255, 255),
		SubText = Color3.fromRGB(148, 163, 184),
		Success = Color3.fromRGB(34, 197, 94),
		Warning = Color3.fromRGB(245, 158, 11),
		Error = Color3.fromRGB(239, 68, 68),
		Info = Color3.fromRGB(16, 185, 129),
	},
}
end

sources["Themes/Purple"] = function(script, require)
--!nonstrict
-- SkypUI/Themes/Purple (ModuleScript)
return {
	Name = "Purple",
	Colors = {
		Background = Color3.fromRGB(12, 9, 22),
		Topbar = Color3.fromRGB(17, 13, 31),
		Sidebar = Color3.fromRGB(14, 11, 27),
		Panel = Color3.fromRGB(26, 20, 46),
		PanelHover = Color3.fromRGB(36, 28, 64),
		Stroke = Color3.fromRGB(52, 41, 88),
		Accent = Color3.fromRGB(168, 85, 247),
		Text = Color3.fromRGB(255, 255, 255),
		SubText = Color3.fromRGB(148, 163, 184),
		Success = Color3.fromRGB(34, 197, 94),
		Warning = Color3.fromRGB(245, 158, 11),
		Error = Color3.fromRGB(239, 68, 68),
		Info = Color3.fromRGB(168, 85, 247),
	},
}
end

sources["Themes/SkyBlue"] = function(script, require)
--!nonstrict
-- SkypUI/Themes/SkyBlue (ModuleScript)
return {
	Name = "Sky Blue",
	Colors = {
		Background = Color3.fromRGB(9, 13, 22),
		Topbar = Color3.fromRGB(13, 19, 32),
		Sidebar = Color3.fromRGB(11, 17, 29),
		Panel = Color3.fromRGB(19, 28, 45),
		PanelHover = Color3.fromRGB(27, 39, 62),
		Stroke = Color3.fromRGB(36, 50, 76),
		Accent = Color3.fromRGB(56, 189, 248),
		Text = Color3.fromRGB(255, 255, 255),
		SubText = Color3.fromRGB(148, 163, 184),
		Success = Color3.fromRGB(34, 197, 94),
		Warning = Color3.fromRGB(245, 158, 11),
		Error = Color3.fromRGB(239, 68, 68),
		Info = Color3.fromRGB(56, 189, 248),
	},
}
end


local Node = {}
Node.__index = function(t, k)
	local kids = rawget(t, "_kids")
	if kids[k] then return kids[k] end
	return Node[k]
end
local function newNode(name, parent, src)
	local n = setmetatable({ Name = name, Parent = parent, _kids = {}, _order = {}, _src = src }, Node)
	if parent then
		parent._kids[name] = n
		table.insert(parent._order, n)
	end
	return n
end
function Node:GetChildren() return table.clone(self._order) end
function Node:IsA(className) return className == "Instance" or (className == "ModuleScript" and self._src ~= nil) end

local root = newNode("SkypUI", nil, sources["__root"])
for path, fn in pairs(sources) do
	if path ~= "__root" then
		local parent = root
		local parts = string.split(path, "/")
		for i = 1, #parts - 1 do
			parent = parent._kids[parts[i]] or newNode(parts[i], parent, nil)
		end
		newNode(parts[#parts], parent, fn)
	end
end

local cache = {}
local function load(node)
	if cache[node] ~= nil then return cache[node].value end
	assert(type(node) == "table" and node._src, "[SkypUI bundle] invalid require")
	local value = node._src(node, load)
	cache[node] = { value = value }
	return value
end
return load(root)
