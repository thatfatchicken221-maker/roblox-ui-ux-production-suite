# Viewport and Text Scaling Recipes

Responsive UI must account for both viewport layout and the player's text-size preference.

## Viewport display class

GuiService.ViewportDisplaySize provides Small, Medium, and Large categories. Use it as one signal, not as the only breakpoint. Also consider actual viewport dimensions and aspect ratio.

## Text scaling considerations

Roblox GuiService exposes PreferredTextSize. Player text-size preferences can affect how text should be laid out. UITextSizeConstraint imposes minimum/maximum sizes; TextScaled does not follow PreferredTextSize the same way as AutomaticSize and TextWrapped.

Design recommendations:
- Avoid tiny caption text for essential information.
- Use TextWrapped for descriptions that may need additional lines.
- Use AutomaticSize only when parent layout has been designed for growth.
- Do not put long text into a fixed-height frame that clips.
- Keep button text and player-generated names flexible.
- Test the largest expected text size and longest expected string.

## Example: observe text preference changes

~~~lua
--!strict
local GuiService = game:GetService("GuiService")
local root = script.Parent :: Frame

local function updateTextPreference()
    local preferred = GuiService.PreferredTextSize
    root:SetAttribute("PreferredTextSize", preferred.Name)
    -- Use this signal to switch a layout variant or refresh text sizing.
    -- Do not overwrite each TextLabel's TextSize blindly.
end

GuiService:GetPropertyChangedSignal("PreferredTextSize"):Connect(updateTextPreference)
updateTextPreference()
~~~

Use this as a signal to review layout, not as a command to scale every label identically. Check the current GuiService documentation for exact API behaviour.
