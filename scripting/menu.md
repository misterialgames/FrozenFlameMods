# Main menu mods

[Back to the guide index](../README.md)

Main menu mods need a 0.83 build with menu scripting. The [widget and input features](widgets.md) described below are for the next build. They can draw text, pictures, bars, and frames on a full-screen layer behind the stock menu. They can also restyle the logo and news text.

## Example

Create a mod folder named `menu_welcome` in `Mods`. Save the following files there and put your own PNG at `images/background.png`.

`mod.json`

```json
{
  "id": "menu_welcome",
  "name": "Welcome Screen",
  "author": "Your name",
  "version": "1.0.0",
  "gameVersion": "0.83",
  "apiVersion": 1,
  "menuAddon": "main",
  "menuImages": ["background.png"]
}
```

`scripts/main.lua`

```lua
local screen = ui:frame("screen", {anchor = "top_left"})
screen:image("background", {
    image = "background.png",
    anchor = "top_left",
    size = {4096, 4096}
})
screen:text("welcome", {
    text = "Welcome to Frozen Flame",
    anchor = "top_right",
    offset = {-24, -24},
    size = {400, 56},
    textSize = 24,
    layer = 1
})
```

The image stretches to the available menu canvas, up to 4,096 HUD units on each axis. Give right-anchored text an explicit size so it has room to display. In **Mods**, select **Refresh**, enable the mod, and restart.

## Scripts and images

Set `menuAddon` to a lowercase script name without its extension. `"menuAddon": "main"` runs `scripts/main.lua`. A mod can use both `menuAddon` for the main menu and `addon` for the in-game HUD. The scripts run independently.

List PNG filenames from `images` in `menuImages`. These images are available only to the menu script. See the [image limits](../getting-started/limits.md#images).

Use the HUD guide's [drawing functions](hud.md#functions) and [layout options](hud.md#layout-and-appearance) to place your content. Timers work in the menu. Player and combat events are unavailable. See the [available Lua functions](lua.md#available-lua-functions) and how to [debug with `print`](lua.md#debug-with-print).

## Stock menu elements

Get a stock element with `ui:stock(id)` and check `element:supported()` before changing it.

| ID | Element | Properties |
| --- | --- | --- |
| `menu.logo` | Game logo | `offset`, `scale`, `opacity`, `visible`, `color`, and `skin.picture` |
| `menu.news` | News text | `offset`, `scale`, `opacity`, `visible`, and `color` |

Use `skin.picture.image` to replace the logo artwork or `skin.picture.color` to tint it. The game stretches the image to fit the stock logo area, about 600 by 260 HUD units. Use that proportion for `logo.png` and list it in `menuImages`.

```lua
local logo = ui:stock("menu.logo")
local skin = logo and logo:supported().skin
if skin and skin.picture and skin.picture.image then
    logo:set({skin = {picture = {image = "logo.png"}}})
end
```

The stock buttons stay in place above mod content. Menu mods cannot play sounds, change the 3D scene, or change other menu windows. Moving or scaling the news text disables its links. If you move the news text too far, it is cut off at the edge of its own area.

## Menu controls

In the next build, use [widgets and input](widgets.md#widget-events) to add a button and handle its clicks. Players can click the new buttons or press F6 or RB to reach mod controls. Press Escape or B on a controller to return to the stock menu.

Menu controls stay within the main menu. Mod windows opened with `ui:openWindow` are for the in-game HUD. Combo boxes cannot take input in the menu because their popups would cover stock controls.

## If a script stops

One script error stops the menu script and removes its changes. Select the mod in **Mods** to see its status. The error details are in `Mods/Mods.log`. Restart after fixing the script.
