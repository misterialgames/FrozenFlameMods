# HUD mods

[Back to the guide index](../README.md)

Add a personal panel or change the look and position of stock HUD elements. HUD mods are personal. Put gameplay rows and item distribution in a separate mod so that the gameplay mod can match the host's. Players can enable both. See [Widgets, pictures, and input](widgets.md) for a picture panel and an interactive HUD window. To change the main menu, see [Main menu mods](menu.md).

## Make a small damage panel

In **Mods**, select **Open Folder**. Create a folder named `my_meter` with the following two files.

`mod.json`

```json
{
  "id": "my_meter",
  "name": "My Damage Meter",
  "author": "Your name",
  "version": "1.0.0",
  "gameVersion": "0.83",
  "apiVersion": 1,
  "addon": "main"
}
```

`scripts/main.lua`

```lua
local frame = ui:frame("meter", {layout = "column", gap = 1, padding = 6})
local label = frame:text("total", {text = "Total 0", textSize = 14})
local damage = 0

events:on("combat.hit", function(hit)
    if hit.direction == "dealt" then
        damage = damage + hit.amount
    end
end)

timers:every(0.25, function()
    label:set({text = string.format("Total %.0f", damage)})
end)
```

In **Mods**, select **Refresh**, select **Enable** on your mod, and restart. Enter a world and hit a creature to see the damage readout.

## Shipped examples

- **DPS Meter (Example)** (`Mods/_Examples/dps_meter`). It shows damage per second, total damage, best hit, and fight time in one strip below chat. The meter keeps the last fight's results on screen. The next hit after at least five seconds without dealing damage starts a new fight. Fight time runs from the first hit to the last. DPS divides total damage by at least one second.
- **Health Bar Style (Example)** (`Mods/_Examples/health_bar_style`). It replaces the health bar, moves the compass down, raises the item hotbar, and shrinks both moved elements.

## Files and settings

| Key in `mod.json` | What it does |
| --- | --- |
| `apiVersion` | Use `1`. API version 1 can gain properties and event fields. Ignore fields your script does not recognize. |
| `addon` | Use a simple lowercase script name without a path or extension. `"addon": "main"` runs `scripts/main.lua`. |
| `addonImages` | Lists PNG filenames from `images`, such as `["health_back.png"]`. |
| `settings` | Holds numbers, text, or true and false values for a personal HUD mod. Setting names and text values are measured in UTF-8 bytes. Use hex strings for colours. |

Players can edit the settings in `mod.json` and restart the game. A Workshop update overwrites the file. Ship useful defaults and keep a copy of any custom settings.

```json
{
  "settings": {"scale": 1, "fill": "#70B789"}
}
```

```lua
frame:set({scale = settings:get("scale", 1)})
```

## Functions

| Function | What it does |
| --- | --- |
| `ui:frame(id, properties)` | Creates a root frame. |
| `frame:frame(id, properties)` | Creates a nested frame. |
| `frame:text(id, properties)` | Creates text. |
| `frame:image(id, properties)` | Creates an image. |
| `frame:bar(id, properties)` | Creates a bar. |
| `node:set(properties)` | Updates the node's properties. |
| `node:reset(property)` | Clears one property, for example `row:reset("margin")`. |
| `node:destroy()` | Removes the node and its children. |
| `ui:stock(id)` | Returns a stock element, or `nil` when it is unavailable. |
| `element:supported()` | Returns the properties the stock element accepts. |
| `element:set(properties)` | Sets properties on the stock element. |
| `element:reset(property)` | Clears your mod's change to one property. Omit the property to clear all of your mod's changes to that element. |
| `events:on(name, callback)` | Subscribes to an event and returns a handle. |
| `timers:every(seconds, callback)` | Calls the function at an interval and returns a handle. The callback receives the current time in seconds. |
| `handle:cancel()` | Cancels an event or timer subscription. |
| `settings:get(name, fallback)` | Reads a setting. A missing setting or a value of the wrong type uses the fallback. |

Give each node a unique ID within your HUD mod.

## Layout and appearance

| Property | Values and behaviour |
| --- | --- |
| `layout` | Canvas is the default. Use `"row"` or `"column"` to place children in creation order. |
| `align` | Cross-axis alignment in a row or column. Use `start`, `center`, `end`, or `stretch`. |
| `justify` (layout) | Main-axis alignment. Use `start`, `center`, `end`, or `space_between`. It applies when no child uses `fill`. |
| `fill` | Lets a child take available space in a row or column, for example `fill = 1`. Children otherwise take their desired size. |
| `gap`, `padding`, `margin` | Gap separates children. Padding insets all children and margin insets one child. Padding and margin take one number or four values in left, top, right, bottom order. |
| `anchor`, `alignment` | Use `top_left`, `top`, `top_right`, `left`, `center`, `right`, `bottom_left`, `bottom`, or `bottom_right`. Alignment defaults to the anchor. |
| `offset` | Position in HUD units. Use `{24, 20}` or `{x = 24, y = 20}`. X goes right and Y goes up. |
| `size`, `minSize`, `maxSize` | Width and height in HUD units. For `size`, use `{24, 20}` or `{x = 24, y = 20}`. An unsized canvas frame uses its parent space. A row or column fits its contents. |
| `scale`, `layer` | Positive scale and integer drawing layer, for example `{scale = 0.9, layer = 2}`. |
| `opacity`, `visible` | Opacity from 0 to 1 and a true or false visibility flag. |
| `color` | RGB or RGBA hex colour, for example `"#70B789"`. |
| `text`, `textSize` | UTF-8 text and font size. |
| `justify` (text) | Text alignment. Use `left`, `center`, or `right`. |
| `width`, `wrap` | Optional text width and wrapping. Text is cut when wrapping is off. |
| `outline`, `shadow` | Text styling when the current font supports it. |
| `image` | PNG from `addonImages` or an icon from `player.status`. On a bar, sets the fill image. |
| `value` | Bar fill from 0 to 1. |
| `backgroundColor` | Bar background colour, for example `"#142826"`. |
| `direction` | Bar fill direction. Use `right`, `left`, `up`, or `down`. |

```lua
local row = frame:frame("row", {layout = "row", gap = 4, align = "center"})
row:text("name", {text = "Total", margin = {0, 1, 0, 1}})
row:text("value", {text = "0", fill = 1, minSize = {20, 0}, maxSize = {120, 20}})

ui:frame("corner", {anchor = "top_right", offset = {-24, -20}, size = {136, 87}})
```

The top-right offset moves the frame left and down into the screen. A frame with no anchor or offset uses the default spot at the bottom left. Multiple panels can overlap there. The game logs the reason once. Give them an anchor or offset to move them.

### Snap to an element

Snap a canvas-positioned frame to another frame from your mod or to an available stock element. Set `target`, `side` (`above`, `below`, `left`, or `right`), `gap`, and `align` (`start`, `center`, or `end` along the edge).

```lua
local compass = ui:stock("hud.compass")
local note = ui:frame("note", {anchor = "top_right", offset = {-24, -80}})
if compass then
    note:set({snap = {target = compass, side = "below", gap = 8, align = "end"}})
end
```

If the target is missing or hidden, the frame uses its anchor and offset. Use `note:reset("snap")` to return to that position. The game rejects cycles. A snap can follow one layout update behind an animated target.

## Stock HUD elements

| ID | Element |
| --- | --- |
| `player.health` | Health bar |
| `player.stamina` | Stamina bar |
| `player.energy` | Energy bar |
| `player.status` | Status effect icons |
| `hud.group` | Group display |
| `hud.compass` | Compass |
| `hud.quests` | Quest tracker |
| `hud.abilities` | Ability slots |
| `hud.hotbar` | Item hotbar |
| `hud.chat` | Chat. Supports `offset`, `anchor`, `scale`, `opacity`, and `visible`. Chat input and behaviour stay the same. |

Check `element:supported()` before setting a property.

| Property | What it does when supported |
| --- | --- |
| `offset` | Moves the element relative to its original position. |
| `anchor` | Uses an absolute offset from a new anchor, for example `{anchor = "bottom_left", offset = {200, 100}}`. |
| `scale` | Scales relative to stock. |
| `opacity` | Sets relative opacity. |
| `visible` | Shows or hides the element. |
| `color` | Tints the element. |
| `replacement` | Draws a root frame from your mod in place of the element. Leave the frame's anchor, offset, and size unset to use the stock slot. |
| `skin` | Sets image or colour parts that the element makes available. |

```lua
local compass = ui:stock("hud.compass")
if compass and compass:supported().offset and compass:supported().scale then
    compass:set({offset = {0, -20}, scale = 0.9})
end
```

The game logs each unsupported property once per element, skips it, and applies the other properties in the call. If multiple HUD mods set the same property, the lower mod in the Mods list wins. Gameplay controls stay the same.

### Stock skin parts

Check which named parts the element supports. Use a PNG from `addonImages` for a new image. A stock replacement still controls whether the original art is visible.

`player.health` supports `background` for the empty part of the bar, `fill` for current health, `damageTrail` for the brief trail after damage, and `gain` for the brief highlight as health rises. Each part accepts `color`, `image`, or both. A color keeps the stock artwork. An image replaces the artwork for that part. The background is easiest to see after taking damage.

```lua
local health = ui:stock("player.health")
local supported = health and health:supported().skin
if supported and supported.background and supported.background.image then
    health:set({skin = {background = {image = "health_back.png", color = "#70B789"}}})
end
```

## Events and timers

| Event | Fields and behaviour |
| --- | --- |
| `combat.hit` | `amount`, `direction` (`dealt` or `taken`), `critical`, and `time`. A hit with several damage types counts once. In multiplayer, totals cover the hits your game receives. |
| `player.health` | `current`, `max`, and `time`. For a bar, use `bar:set({value = v.current / v.max})` when `v.max` is positive. |
| `player.stamina` | `current`, `max`, and `time`. Use `label:set({text = tostring(v.current)})` to show the current value. |
| `player.energy` | `current`, `max`, and `time`. Use the same fields as for stamina. |
| `player.status` | `effects` and `time`. Each effect has `id`, `name`, and `stacks`. It may also have `icon`, `remaining` seconds, and `kind` (`buff` or `debuff`). When `effect.icon` is present, pass it to an image node with `icon:set({image = effect.icon})`. |

Health, stamina, energy, and status subscriptions receive the current values when they start and then receive changes. Remaining effect time rounds up to whole seconds. Each new displayed second counts as a change. Permanent effects omit `remaining`.

Timers run even when there are no hits. Timer times and hit times use the same local clock in seconds. Lua locals survive callbacks while the same HUD is active. Death pauses the mod. On respawn, the current HUD resumes with fresh player values. Loading a new HUD or travelling starts the script with fresh locals.

## Lua and limits

See the [available Lua functions](lua.md#available-lua-functions) and [HUD Lua limits](../getting-started/limits.md#hud-lua) for the latest 0.83 build.

| Limit | Value |
| --- | --- |
| Event and timer subscriptions per mod | 32 combined |
| Shortest timer interval | 0.1 seconds |
| Settings per mod | 32 |
| Repeated errors | The script stops after 3 errors within 30 seconds. |

### Load Lua modules with require

HUD mods using `apiVersion: 1` can use `require` in the latest 0.83 build. Save modules under the mod's own `scripts` folder. Use plain UTF-8 `.lua` files without a byte order mark. The game ignores non-Lua files in `scripts`. Do not use symbolic links or junctions. Module filenames before `.lua` and subfolder names can use ASCII letters, digits, and underscores. Match case exactly. Give modules distinct names even when compared without case.

Call `require` at the top of the entry script. Callbacks can reuse cached modules. The game refuses to load a module for the first time during a callback to protect the callback budget.

```lua
local stats = require("stats")       -- scripts/stats.lua
local ui_stats = require("ui.stats") -- scripts/ui/stats.lua
```

Use dots for subfolders. Leave out the extension and slashes. A HUD mod can load only its own modules. The entry script cannot be required, and modules cannot load each other in a cycle.

The game compiles every Lua file when it imports the mod, including unused modules. The first `require` runs the module once and caches its return value for the HUD session. If the module returns `nil`, it caches `true`. A new HUD session starts with an empty cache.

For a large HUD mod, split the code into modules and return a table from each module.

## Finding errors

If a callback fails, the game discards its display changes and logs the script location. Repeated errors or three slow callbacks in a row can stop the script. A startup error stops it immediately and removes its changes.

Select the mod in **Mods** to see whether its script stopped. The error and line number are in `Mods/Mods.log`. The first mod error or [`print` output](lua.md#debug-with-print) of each run starts a fresh log. Restart after fixing the script. To restore the normal HUD, disable the mod and restart.

## Next

See [Sharing on Steam Workshop](../getting-started/workshop.md).
