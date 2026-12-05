# SkypUI — Roblox Luau UI Framework

Modular, dark, sky-blue UI library. Works on PC, tablet and mobile (mouse + touch). **Client-side only** (LocalScript).

> Not run inside Roblox Studio by the author of this package — test it in Studio first and report/fix anything that behaves differently.

## Install (multi-file)
Create this tree under `ReplicatedStorage` (ModuleScripts; folders are plain Folders). If you use Rojo, copy the `SkypUI/` folder as-is (`init.lua` becomes the root ModuleScript).

```
ReplicatedStorage
└── SkypUI              (ModuleScript  <- init.lua)
    ├── Core            (Folder)  Window, Tabs, ThemeManager
    ├── Components      (Folder)  Base, Button, Toggle, Slider, Dropdown, Input, Keybind, ColorPicker, Label, Paragraph, Divider
    ├── Modules         (Folder)  Util, Animation, Icons, Notification, Extras, ConfigManager
    └── Themes          (Folder)  SkyBlue, Purple, Emerald, Crimson
```
Then put `Example.client.lua` in `StarterPlayerScripts` as a **LocalScript**.

## Install (single file)
Put `SkypUI_Bundle.lua` into one ModuleScript named `SkypUI` in ReplicatedStorage. It contains the same modules (generated from these files, no duplicated logic).

## Quick start
```lua
local SkypUI = require(game.ReplicatedStorage.SkypUI)
local Window = SkypUI:CreateWindow({ Title = "SkypUI", Theme = "Sky Blue", Size = UDim2.fromOffset(650, 450) })
local Tab = Window:CreateTab({ Name = "Home", Icon = "home" })
local Section = Tab:CreateSection("Main")
Section:CreateButton({ Name = "Example Button", Callback = function() print("Hello SkypUI") end })
Section:CreateToggle({ Name = "Example Toggle", Default = false, Callback = function(v) print(v) end })
```

## API
**Library** `SkypUI:CreateWindow(opts)` · `:Notify(opts)` · `:SetTheme(name)` · `:GetThemes()` · `:CreateTheme(name, colors)` · `:CreateLoading(opts)` · `:Destroy()` · `.StorageAdapters`

**CreateWindow options**: `Title, Description, Icon, Theme, Size, ToggleKey (Enum.KeyCode or false), FloatingButton (default true), ConfirmClose (default true), Storage, ConfigName, Parent, OnDestroy`

**Window** `:CreateTab{Name, Icon}` · `:SelectTab(tab)` · `:Show/Hide/Toggle()` · `:Minimize/Restore()` · `:Notify(opts)` · `:Confirm(opts)` · `:ContextMenu(items, pos)` · `:AttachContextMenu(gui, items)` · `:AttachTooltip(gui, text)` · `:SetTheme/GetThemes/CreateTheme` · `:CreateThemeEditor()` · `:CreateConfigTab()` · `:SaveConfig/LoadConfig/ResetConfig/SetConfigName/GetConfigName/GetConfig/ListConfigs/SetStorageAdapter` · `:SetTitle/SetDescription` · `:Destroy()`

**Tab** `:CreateSection(title)` · `:Select()`

**Section** `:CreateButton / Toggle / Slider / Dropdown / Input / Keybind / ColorPicker / Label / Paragraph / Divider`

| Component | Options | Methods |
|---|---|---|
| Button | Name, Description, Callback | Fire(), SetCallback(fn) |
| Toggle | Name, Default, Callback(bool) | Set(v, silent), Get(), Toggle() |
| Slider | Name, Min, Max, Default, Increment, Suffix, Callback(n) | Set, Get |
| Dropdown | Name, Options, Default, Multi, AllowNone, Placeholder, Callback(value or list) | Set, Get, Refresh(options, keepSelection) |
| Input | Name, Placeholder, Default, ClearOnFocus, Numeric, Callback(text) | Set, Get |
| Keybind | Name, Default (KeyCode), Callback(key), ChangedCallback(key) | Set, Get |
| ColorPicker | Name, Default (Color3), Callback(Color3) | Set, Get |
| Label | Text | SetText(text) |
| Paragraph | Title, Content | SetTitle, SetContent, Set |
| Divider | – | – |

Every element also accepts `Description`, `Tooltip`, `ContextMenu`, `Flag`, `Save=false` and has `SetName, SetDescription, SetVisible, Destroy`.
`Set(value, silent)` fires the callback unless `silent` is true. Callbacks do **not** fire on creation. Callbacks run in `pcall`; errors are `warn`ed instead of breaking the UI.

**Notify** `{Title, Content, Duration, Type = "Success"|"Warning"|"Error"|"Info", Icon}` — click a toast to dismiss. Duration 0 = stays.
**Confirm** `{Title, Content, ConfirmText, CancelText, Callback(bool)}`
**ContextMenu items** `{ {Name, Callback, Disabled}, {Divider = true} }` — right-click or touch long-press.
**Search**: type in the sidebar box; matches Name/Description of elements and jumps to the first tab with a match (hidden on narrow/mobile layouts).
**Themes**: Sky Blue, Purple, Emerald, Crimson. Custom: `SkypUI:CreateTheme("Mine", { Accent = Color3.fromRGB(...), Background = ..., ... })` (missing keys fall back to Sky Blue). Keys: Background, Topbar, Sidebar, Panel, PanelHover, Stroke, Accent, Text, SubText, Success, Warning, Error, Info. `Window:CreateThemeEditor()` edits colours live (stored as theme "Custom").

## Config & storage (important)
`ConfigManager` only talks to a **storage adapter**; it saves Toggle, Slider, Dropdown, Input, Keybind and ColorPicker values (flag = `Flag` option or element `Name`; duplicates get `#2`, `#3`…).
Default adapter = **Memory: values are lost when the player leaves.** Roblox clients cannot write files or DataStores directly, so for persistence:
```lua
local adapter = SkypUI.StorageAdapters.Custom({
	Persistent = true, Name = "MyServerStore",
	Write = function(name, json) return remote:InvokeServer("write", name, json) end, -- you implement the server DataStore side
	Read = function(name) return remote:InvokeServer("read", name) end,
	Delete = function(name) return remote:InvokeServer("delete", name) end,
	List = function() return remote:InvokeServer("list") end,
})
SkypUI:CreateWindow({ Title = "App", Storage = adapter })
```
`SkypUI.StorageAdapters.File()` only works where a file API (`writefile`/`readfile`) exists; elsewhere it reports "not available" and `Persistent = false`.

## Notes / limits
- Keybind is keyboard-only (touch devices have no keys; use a Button).
- Tooltips show on mouse hover only.
- Icon names (`home`, `settings`, …) are text glyphs; pass `"rbxassetid://ID"` for image icons.
- `Window:Destroy()` disconnects every connection and destroys all GUIs created by that window.
