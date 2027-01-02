# Widgets, pictures, and input

[Back to the guide index](../README.md)

These examples and controls are for the next 0.83 build. They use Lua API version 1.

## A picture panel on the HUD

In **Mods**, select **Open Folder**. Create `picture_panel` with the two files below and put your own PNG at `images/panel.png`.

`mod.json`

```json
{
  "id": "picture_panel",
  "name": "Picture Panel",
  "author": "Your name",
  "version": "1.0.0",
  "gameVersion": "0.83",
  "apiVersion": 1,
  "addon": "main"
}
```

`scripts/main.lua`

```lua
ui:create("Image", "panel", {
    properties = {Brush = {image = "panel.png"}},
    slot = {LayoutData = {
        Offsets = {left = 24, top = 24, right = 320, bottom = 160}
    }}
})
```

Refresh the Mods list, enable the mod, and restart. Enter a world to see the picture. It appears after the PNG loads.

## A HUD window with a button and hotkey

Create a separate folder named `note_window` in `Mods`.

`mod.json`

```json
{
  "id": "note_window",
  "name": "Note Window",
  "author": "Your name",
  "version": "1.0.0",
  "gameVersion": "0.83",
  "apiVersion": 1,
  "addon": "main"
}
```

`scripts/main.lua`

```lua
local window = ui:create("Button", "note", {
    slot = {LayoutData = {
        Offsets = {left = 40, top = 80, right = 240, bottom = 60}
    }}
})
window:create("TextBlock", "label", {properties = {Text = "Close note"}})

assert(ui:window(window))
assert(window:on("click", function()
    ui:closeWindow()
end))

assert(ui:hotkey("show_note", "F7", function()
    local opened, reason = ui:openWindow(window)
    if not opened then print(reason) end
end))
```

Enable the mod and restart. In a world, press F7 to open the note. Select **Close note**, press Escape, or press B on a controller to close it. If F7 is already bound, choose an unused key.

## Create widgets

Use `ui:create(class, id, spec)` for a root widget or `parent:create(class, id, spec)` for a child. Give each widget a unique ID in your script. Use stock widget class names such as `Image`, `TextBlock`, `Button`, or `VerticalBox`.

| Part of the spec | What it does |
| --- | --- |
| `properties` | Sets writable properties on the widget, such as `Text` on a `TextBlock`. Match the property's spelling and case. |
| `slot` | Sets how the widget sits in its parent. A canvas slot uses `LayoutData`. A grid slot can use `Row` and `Column`. |

Use the same structure with `widget:set(spec)` to update the widget. A widget with no explicit canvas size can size to its content. Choose a parent that can contain the children you need.

## Pictures, materials, and fonts

Use `Brush = {image = "panel.png"}` for a PNG in the mod's `images` folder. Use the filename alone. The game loads the PNG when the widget needs it.

Use `ui:picture("panel.png")` to request the picture ahead of time or to check the load. Its `:status()` returns `pending`, `ready`, or `failed`, and a reason on failure.

For a game texture or UI material, use `Brush = {asset = "/Game/Path/To/Asset"}` with the path of the asset you want. For text, use `Font = {name = "/Game/Path/To/Font", Size = 18}`. Use `name = "default"` for the default font. Game assets load as needed. Use assets that ship with the game and the right asset type for the property.

See [picture limits](../getting-started/limits.md#images) for size and memory limits.

## Widget events

Use `widget:on(event, callback)`. It returns a subscription, or `nil` and a reason if the widget cannot use that event. Use `:cancel()` to stop listening. The callback receives a table with the widget's `id` and fields for that event.

| Events | Examples of the callback data |
| --- | --- |
| `click`, `press`, `release`, `hover`, `unhover` | Buttons and pointer interactions. Pointer events can include `x`, `y`, and `key`. |
| `focus`, `blur`, `drag`, `drop`, `wheel` | Focus and pointer events. A drop can include the dragged widget's `source` ID. A wheel event includes `delta`. |
| `valueChanged` | A slider or checkbox sends its new `value`. |
| `textChanged`, `textCommitted` | A text field sends `text`. A commit also sends `method`. |
| `selectionChanged` | A selection control sends its selected `value` where available. |

The supported events depend on the widget. You can also use a compatible stock event name such as `OnClicked` or `OnValueChanged`.

## HUD windows and shortcuts

| Call | What it does |
| --- | --- |
| `ui:window(root)` | Marks your own root widget as a window and keeps it hidden until opened. |
| `ui:openWindow(root)` | Opens the window if the player can use it. Returns whether the request was accepted and a reason if blocked. |
| `ui:closeWindow()` | Closes your mod's open window. |
| `ui:onWindowClosed(callback)` | Listens for the window closing. The callback receives a `reason`. |
| `ui:hotkey(id, key, callback, changed)` | Registers a digital key. The optional `changed` callback receives `accepted`, `key` when bound, and `reason` when blocked. |

A hotkey registration returns a handle, or `nil` and a reason if the request is invalid. The handle's `:status()` returns whether the key is bound, the key if bound, and the reason if blocked. Use `:cancel()` to remove the registration.

Game bindings take priority. If two mods use the same key, the lower mod in the Mods list wins. Within one mod, the most recent registration for a key wins. Escape and F6 on the keyboard and B and RB on a controller are reserved for navigation.

Only one HUD mod window can be open at a time. Opening is blocked while travelling, while a stock window or gameplay input lock is active, or when there is no living local player. An open window closes if the player dies or a stock window takes over. If the player closes the window, reopen it from a click or hotkey.

## Menu controls

Menu scripts can add buttons that run Lua callbacks. Players can click a mod button or move focus to mod controls with F6 or RB. Press Escape or B on a controller to return focus to the stock menu. See [main menu mods](menu.md#menu-controls) for the menu controls.

## Boundaries

Use built-in widgets and writable properties. Mods cannot call arbitrary widget methods, open web pages, create separate game scenes, or control the actual game window. Widgets that create independent popups or other widgets, and widgets that need their own render target, are also blocked. These limits keep mod content inside the game's UI and its resource budgets.

Hover tooltips are outside the mod input area. Combo boxes cannot take input in the main menu because their popup would cover the stock controls. Ordinary HUD drawings stay out of the way of game input. Put interactive HUD widgets in a mod window.

See [Lua UI limits](../getting-started/limits.md#hud-lua) for budgets and [debugging with `print`](lua.md#debug-with-print) for errors.
