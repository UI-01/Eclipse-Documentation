

# Script UI — Documentation

A lightweight Roblox UI library featuring a dark interface, purple accents, tabs, grouped elements, and customizable controls.

---

## Table of Contents

1. Overview
2. Configuration
3. Getting Started
4. Tabs
5. Groups
6. Toggle
7. Slider
8. Dropdown
9. Color Picker
10. Textbox
11. Keybind
12. Buttons
13. Notifications
14. Menu Controls
15. Example
16. Implementation Notes

---

## 1. Overview

The UI library includes:

- Dark interface with purple accents
- Automatic UI scaling
- Draggable main window
- Multiple tabs
- Two-column group layout
- Toggle controls
- Sliders
- Dropdowns
- Color pickers
- Textboxes
- Keybind selectors
- Button variants
- Tooltips
- Notifications
- Mobile visibility toggle

---

## 2. Configuration

The library uses a configuration table named `CFG`.

| Property | Default | Description |
|---|---|---|
| MainColor | RGB(14,14,14) | Main background |
| SecondaryColor | RGB(26,26,26) | Secondary background |
| AccentColor | RGB(189,172,255) | Purple accent |
| TextColor | RGB(200,200,200) | Main text |
| TextDark | RGB(120,120,120) | Dimmed text |
| StrokeColor | RGB(40,40,40) | Element borders |
| Font | Enum.Font.Code | Default font |
| BaseSize | 600 × 450 | Base window size |

---

## 3. Getting Started

The library object is named `Library`.

After loading the library, you can create tabs and groups using its methods.

```lua
local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/UI-01/Eclipse/main/main.lua"))()

local Tab = Library:Tab("Main", 123456789)

local Group = Tab:Group("General")
```

The examples below use the same API structure as the source.

---

## 4. Tabs

### `Library:Tab(name, icon)`

Creates a new tab and returns functions for creating groups.

| Parameter | Type | Description |
|---|---|---|
| name | String | Tab name |
| icon | Number | Tab icon asset ID |

**Example:**

```lua
local Main = Library:Tab("Main", 123456789)

local Visuals = Library:Tab("Visuals", 123456789)

local Misc = Library:Tab("Misc", 123456789)
```

---

## 5. Groups

### `Tab:Group(title)`

Creates a group inside the selected tab.

Groups alternate between the left and right columns.

**Example:**

```lua
local MainGroup = Main:Group("General")

local SettingsGroup = Main:Group("Settings")
```

Groups return the element functions used to add controls.

---

## 6. Toggle

### `Group:Toggle(cfg)`

Creates an on/off toggle.

**Configuration:**

| Property | Type | Description |
|---|---|---|
| Name | String | Toggle name |
| Tooltip | String | Optional tooltip |
| Risky | Boolean | Risk indicator option |
| Callback | Function | Called with the toggle state |

**Example:**

```lua
Group:Toggle({
    Name = "Enabled",

    Tooltip = "Enable this option",

    Callback = function(value)
        print(value)
    end
})
```

**Returned methods:**

```lua
Toggle:Set(true)

Toggle:Set(false)
```

The returned object supports `Set(value)`.

---

## 7. Slider

### `Group:Slider(cfg)`

Creates a slider for selecting a numerical value.

**Configuration:**

| Property | Type | Description |
|---|---|---|
| Name | String | Slider name |
| Min | Number | Minimum value |
| Max | Number | Maximum value |
| Default | Number | Starting value |
| Unit | String | Optional value suffix |
| Tooltip | String | Optional tooltip |
| Callback | Function | Called when the value changes |

**Example:**

```lua
Group:Slider({
    Name = "Volume",

    Min = 0,

    Max = 100,

    Default = 50,

    Unit = "%",

    Callback = function(value)
        print(value)
    end
})
```

---

## 8. Dropdown

### `Group:Dropdown(cfg)`

Creates a dropdown menu with selectable options.

**Configuration:**

| Property | Type | Description |
|---|---|---|
| Name | String | Dropdown name |
| Options | Table | Available options |
| Default | String | Default selection |
| Tooltip | String | Optional tooltip |
| Callback | Function | Called when an option is selected |

**Example:**

```lua
Group:Dropdown({
    Name = "Priority",

    Options = {
        "Closest",
        "Health",
        "Distance"
    },

    Default = "Closest",

    Callback = function(value)
        print(value)
    end
})
```

---

## 9. Color Picker

### `Group:ColorPicker(cfg)`

Creates a color selection control.

**Configuration:**

| Property | Type | Description |
|---|---|---|
| Name | String | Picker name |
| Default | Color3 | Starting color |
| Tooltip | String | Optional tooltip |
| Callback | Function | Called with the selected Color3 |

**Example:**

```lua
Group:ColorPicker({
    Name = "Box Color",

    Default = Color3.fromRGB(255, 255, 255),

    Callback = function(color)
        print(color)
    end
})
```

---

## 10. Textbox

### `Group:Textbox(cfg)`

Creates a textbox for user input.

**Configuration:**

| Property | Type | Description |
|---|---|---|
| Name | String | Textbox name |
| Placeholder | String | Placeholder text |
| Tooltip | String | Optional tooltip |
| Callback | Function | Called when input loses focus |

**Example:**

```lua
Group:Textbox({
    Name = "Username",

    Placeholder = "Enter text...",

    Callback = function(text)
        print(text)
    end
})
```

---

## 11. Keybind

### `Group:Keybind(cfg)`

Creates a keybind selector.

**Configuration:**

| Property | Type | Description |
|---|---|---|
| Name | String | Keybind name |
| Default | Enum.KeyCode | Starting key |
| Tooltip | String | Optional tooltip |
| Callback | Function | Called when the selected key changes |

**Example:**

```lua
Group:Keybind({
    Name = "Menu Key",

    Default = Enum.KeyCode.Insert,

    Callback = function(key)
        print(key.Name)
    end
})
```

**Note:** The current implementation handles selecting a new key. It does not invoke this callback when the selected key is pressed.

---

## 12. Buttons

### `Group:Button(cfg)`

Creates a clickable button.

**Configuration:**

| Property | Type | Description |
|---|---|---|
| Name | String | Button text |
| Variant | String | Button style |
| Tooltip | String | Optional tooltip |
| Callback | Function | Called when clicked |

### Available Variants

| Variant | Appearance |
|---|---|
| Default | Secondary background |
| Primary | Purple accent |
| Danger | Red background |

**Default Button:**

```lua
Group:Button({
    Name = "Button",

    Callback = function()
        print("Clicked")
    end
})
```

**Primary Button:**

```lua
Group:Button({
    Name = "Primary",

    Variant = "Primary",

    Callback = function()
        print("Primary clicked")
    end
})
```

**Danger Button:**

```lua
Group:Button({
    Name = "Danger",

    Variant = "Danger",

    Callback = function()
        print("Danger clicked")
    end
})
```

---

## 13. Notifications

### `Library:Notify(message, type)`

Displays a notification on the screen.

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| message | String | Notification text |
| type | String | Notification style |

### Available Types

- `success` — Green indicator
- `warning` — Red indicator
- Default — Purple accent

**Examples:**

```lua
Library:Notify("Successfully loaded!", "success")

Library:Notify("Something went wrong!", "warning")

Library:Notify("Welcome!")
```

Notifications automatically disappear after approximately three seconds.

---

## 14. Menu Controls

### Menu Key

The default menu key is `Insert`.

You can change it using:

```lua
Library.MenuKey = Enum.KeyCode.Insert
```

Pressing the configured key toggles the main window's visibility.

### Mobile Toggle

The library also creates a floating button.

Clicking it toggles the main window's visibility.

---

## 15. Complete Example

This example demonstrates the available UI elements together.

```lua
local Main = Library:Tab("Main", 123456789)

local General = Main:Group("General")

General:Toggle({
    Name = "Enabled",

    Callback = function(value)
        print(value)
    end
})

General:Slider({
    Name = "Volume",

    Min = 0,

    Max = 100,

    Default = 50,

    Unit = "%",

    Callback = function(value)
        print(value)
    end
})

General:Dropdown({
    Name = "Priority",

    Options = {
        "Closest",
        "Health",
        "Distance"
    },

    Default = "Closest",

    Callback = function(value)
        print(value)
    end
})

General:ColorPicker({
    Name = "Color",

    Default = Color3.fromRGB(255, 255, 255),

    Callback = function(color)
        print(color)
    end
})

General:Textbox({
    Name = "Input",

    Placeholder = "Enter something...",

    Callback = function(text)
        print(text)
    end
})

General:Keybind({
    Name = "Menu Key",

    Default = Enum.KeyCode.Insert,

    Callback = function(key)
        print(key.Name)
    end
})

General:Button({
    Name = "Click Me",

    Callback = function()
        print("Button clicked!")
    end
})
```

---

## 16. Implementation Notes

- The library currently creates its `ScreenGui` under `CoreGui`. For a standard Roblox Studio experience, use `PlayerGui` from a LocalScript instead.
- The slider implementation does not currently return a setter object.
- The toggle implementation returns an object with a `Set(value)` method.
- The keybind callback runs when the selected key changes, not when that key is pressed.
- The color picker should be tested with its configured default color to confirm the initial picker display.
- The example UI is created in the same source file as the library. Separate the library from the demo when turning it into a reusable module.

---

**End of Documentation**

