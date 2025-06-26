Custom launchers allow you to build your own launcher interface using whitelisted [CustomTkinter widgets](https://customtkinter.tomschimansky.com/documentation/).




<h2 id="setup">Setup</h2>

- Open file explorer and go to `%LOCALAPPDATA%/Kliko's modloader`
- Create the `Launchers` directory (if it doesn't exist yet)
- Inside of the `Launchers` directory, create a new folder. The name of this folder will be the name of your custom launcher
- Create a new file named `launcher.json`




<h2 id="launcher">launcher.json</h2>

<h3 id="basic-format">Basic Format</h3>

```json
{
    "version": "1.0.0",
    "window": {},
    "widgets": []
}
```



<details>
<summary><strong>version</strong></summary>

A string value used to determine if your launcher is compatible with the current version of Kliko's modloader
```json
"version": "1.0.0"
```
</details>


<details>
<summary><strong>window</strong></summary>

(**Optional**) Default window configuration
```json
"window": {
    "title": "{app.name} | Custom Launcher",
    "icon": "{RESOURCES}/favicon.ico",
    "size": [500, 300],
    ...
}
```

`title`: (**Optional**) Window title
> - Default: `Kliko's modloader`
> - Value must be a string value
> - `{app.name}` will automatically be replaced with `Kliko's modloader`
```json
"title": "{app.name} | Custom Launcher"
```

<br>

`icon`: (**Optional**) Window icon
> - Default: The default app icon
> - Value must be a string value
> - Filepaths starting with `{RESOURCES}` will point to the launcher's base directory:
> - `{RESOURCES}/favicon.ico` -> `%LOCALAPPDATA%/Kliko's modloader/Launchers/my_custom_launcher/favicon.ico`
```json
"icon": "{RESOURCES}/favicon.ico"
```

<br>

`size`: (**Optional**) Window size
> - Default: Scaled to fit content
> - Value must be a list of 2 integer values
```json
"size": [500, 300]
```

<br>

`resizable`: (**Optional**) Make the window resizable or not
> - Default: true
> - Value must be a boolean or a list of 2 boolean values
```json
"resizable": false,
"resizable": [false, true],
```

<br>

`fullscreen`: (**Optional**) Make the window fullscreen
> - Default: false
> - Value must be a boolean value
```json
"fullscreen": true
```

<br>

`appearance_mode`: (**Optional**) Window appearance mode
> - Default: Loaded from user settings
> - Value must be one of `"light"`, `"dark"`, `"system"`
```json
"appearance_mode": "system",
```

<br>

`alpha`: (**Optional**) Add transparency to the window
> - Default: 1
> - Value must be a float between 0 (transparent) and 1 (opaque)
> - Warning: Setting the value to 0 will make the window invisible!
```json
"alpha": 0.5
```

<br>

`fg_color`: (**Optional**) Window background color
> - Default: Loaded from theme file
> - Value must be a string or a list of 2 string values
> - Value must be a valid hex color or one of `"{accent_normal}"`, `"{accent_light_1}"`, `"{accent_light_2}"`, `"{accent_light_3}"`, `"{accent_dark_1}"`, `"{accent_dark_2}"`, `"{accent_dark_3}"`
```json
"fg_color": "#CC0037",
"fg_color": ["#F3F3F3", "#202020"]
```

<br>

`theme`: (**Optional**) Upload a theme file for default widget configuration
> - Default: CustomTkinter default theme
> - See [theme.json](#theme) for more information
> - Value must be a string value
> - Filepaths starting with `{RESOURCES}` will point to the launcher's base directory:
> - `{RESOURCES}/theme.json` -> `%LOCALAPPDATA%/Kliko's modloader/Launchers/my_custom_launcher/theme.json`
```json
"theme": "{RESOURCES}/theme.json"
```

<br>

`grid_columnconfigure`: (**Optional**) Configure columns in the GRID geometry manager
> - Default: not configured
> - Value must be an object with the right format: `{"index": {"weight": int, "minsize": int, "pad": int, "group": str}}`
```json
"grid_columnconfigure": {
    "0": {"weight": 2},
    "1": {"weight": 1, "minsize": 260, "uniform": "group"},
    "1": {"weight": 1, "uniform": "group"}
}
```

<br>

`grid_rowconfigure`: (**Optional**) Configure rows in the GRID geometry manager
> - See `grid_columnconfigure` for more information
```json
"grid_rowconfigure": {
    "1": {"weight": 1}
}
```
</details>


<details>
<summary><strong>widgets</strong></summary>

(**Optional**) A list of widgets that should be placed in the launcher window
> - Each widget must be a valid widget object
> - See [Widget Types](#widget-types) for more information
```json
"widgets": [
    {...},
    {...}
]
```
</details>




<h3 id="widget-types">Widget Types</h3>


<details>
<summary><strong>frame</strong></summary>

Frames are containers for other widgets, similar to HTML `<div>` objects
```json
{
    "type": "frame",
    "kwargs": {},
    "widgets": [],
    ...
}
```

`type`: Widget type
> - Value must be one of the available widget types
```json
"type": "frame"
```

<br>

`kwargs`: (**Optional**) Widget configuration
> - Default: Loaded from theme file or CustomTkinter default values
> - See [Kwargs](#kwargs) for all whitelisted arguments
```json
"kwargs": {...}
```

<br>

`placement_mode`: Widget placement mode
> - Value must be one of `"grid"`, `"pack"`, `"place"`
```json
"placement_mode": "grid"
```

<br>

`placement_kwargs`: (**Optional**) Placement mode configuration
> - Default: not configured
> - See [Placement Kwargs](#placement-kwargs) for all whitelisted arguments
```json
"placement_kwargs": {...}
```

<br>

`grid_columnconfigure`: (**Optional**) Configure columns in the GRID geometry manager
> - Default: not configured
> - See [Basic Format](#basic-format) > window > grid_columnconfigure for more information

<br>

`grid_rowconfigure`: (**Optional**) Configure rows in the GRID geometry manager
> - Default: not configured
> - See [Basic Format](#basic-format) > window > grid_rowconfigure for more information

<br>

`widgets`: (**Optional**) A list of widgets that should be placed in the launcher window
> - See [Basic Format](#basic-format) > widgets for more information
</details>


<details>
<summary><strong>button</strong></summary>

Buttons can be clicked to perform specific actions
```json
{
    "type": "button",
    "kwargs": {},
    "action": ""
    ...
}
```

`type`: Widget type
> - Value must be one of the available widget types
```json
"type": "button"
```

<br>

`kwargs`: (**Optional**) Widget configuration
> - Default: Loaded from theme file or CustomTkinter default values
> - See [Kwargs](#kwargs) for all whitelisted arguments
```json
"kwargs": {...}
```

<br>

`localized_string`: (**Optional**) Display a localized string instead of hardcoded text
> - This replaces the CTkButton with a custom LocalizedCTkButton
> - Not recommended unless you know what you're doing
```json
"localized_string": "launcher.button.cancel"
```

<br>

`localized_string_modification`: (**Optional**) Modify elements of the localized string
> - `"{app.name}"` and `"{app.version}"` are included by default
> - Value must be an object with the correct format: `{"old": "new"}`
>  - If `"new"` is another localized string, it should be prefixed with `key;` (example: `"key;roblox.player"`)
> - Not recommended unless you know what you're doing
```json
"localized_string_modifications": {"Cancel": "I'm so cool", "{roblox.player}": "key;roblox.player"}
```

<br>

`action`: (**Optional**) What should happen when the user presses the button
> - Right now, `"cancel"` is the only available action, which cancels the launcher process
```json
"action": "cancel"
```

<br>

`placement_mode`: Widget placement mode
> - Value must be one of `"grid"`, `"pack"`, `"place"`
```json
"placement_mode": "grid"
```

<br>

`placement_kwargs`: (**Optional**) Placement mode configuration
> - Default: not configured
> - See [Placement Kwargs](#placement-kwargs) for all whitelisted arguments
```json
"placement_kwargs": {...}
```
</details>


<details>
<summary><strong>progress_bar</strong></summary>

Displays the current progress
```json
{
    "type": "progress_bar",
    "kwargs": {},
    ...
}
```

`type`: Widget type
> - Value must be one of the available widget types
```json
"type": "progress_bar"
```

<br>

`kwargs`: (**Optional**) Widget configuration
> - Default: Loaded from theme file or CustomTkinter default values
> - See [Kwargs](#kwargs) for all whitelisted arguments
```json
"kwargs": {...}
```

<br>

`placement_mode`: Widget placement mode
> - Value must be one of `"grid"`, `"pack"`, `"place"`
```json
"placement_mode": "grid"
```

<br>

`placement_kwargs`: (**Optional**) Placement mode configuration
> - Default: not configured
> - See [Placement Kwargs](#placement-kwargs) for all whitelisted arguments
```json
"placement_kwargs": {...}
```
</details>


<details>
<summary><strong>label</strong></summary>

used to display text or an image
```json
{
    "type": "label",
    "kwargs": {},
    ...
}
```

`type`: Widget type
> - Value must be one of the available widget types
```json
"type": "label"
```

<br>

`kwargs`: (**Optional**) Widget configuration
> - Default: Loaded from theme file or CustomTkinter default values
> - See [Kwargs](#kwargs) for all whitelisted arguments
```json
"kwargs": {...}
```

<br>

`localized_string`: (**Optional**) Display a localized string instead of hardcoded text
> - See [Widget Types](#widget-types) > button > localized_string

<br>

`localized_string_modification`: (**Optional**) Modify elements of the localized string
> - See [Widget Types](#widget-types) > button > localized_string_modification

<br>

`placement_mode`: Widget placement mode
> - Value must be one of `"grid"`, `"pack"`, `"place"`
```json
"placement_mode": "grid"
```

<br>

`placement_kwargs`: (**Optional**) Placement mode configuration
> - Default: not configured
> - See [Placement Kwargs](#placement-kwargs) for all whitelisted arguments
```json
"placement_kwargs": {...}
```
</details>


<details>
<summary><strong>status_label</strong></summary>

Localized label that displays the current status ("Updating Roblox...", "Deploying mods...", ...)
```json
{
    "type": "status_label",
    "kwargs": {},
    ...
}
```

`type`: Widget type
> - Value must be one of the available widget types
```json
"type": "status_label"
```

<br>

`kwargs`: (**Optional**) Widget configuration
> - Default: Loaded from theme file or CustomTkinter default values
> - See [Kwargs](#kwargs) for all whitelisted arguments
```json
"kwargs": {...}
```

<br>

`placement_mode`: Widget placement mode
> - Value must be one of `"grid"`, `"pack"`, `"place"`
```json
"placement_mode": "grid"
```

<br>

`placement_kwargs`: (**Optional**) Placement mode configuration
> - Default: not configured
> - See [Placement Kwargs](#placement-kwargs) for all whitelisted arguments
```json
"placement_kwargs": {...}
```
</details>


<details>
<summary><strong>channel_label</strong></summary>

Localized label that displays the users deployment channel, only visible if the setting for it is turned on
```json
{
    "type": "channel_label",
    "kwargs": {},
    ...
}
```

`type`: Widget type
> - Value must be one of the available widget types
```json
"type": "channel_label"
```

<br>

`kwargs`: (**Optional**) Widget configuration
> - Default: Loaded from theme file or CustomTkinter default values
> - See [Kwargs](#kwargs) for all whitelisted arguments
```json
"kwargs": {...}
```

<br>

`placement_mode`: Widget placement mode
> - Value must be one of `"grid"`, `"pack"`, `"place"`
```json
"placement_mode": "grid"
```

<br>

`placement_kwargs`: (**Optional**) Placement mode configuration
> - Default: not configured
> - See [Placement Kwargs](#placement-kwargs) for all whitelisted arguments
```json
"placement_kwargs": {...}
```
</details>


<details>
<summary><strong>version_label</strong></summary>

Localized label that displays the current version GUID, only visible if the setting for it is turned on
```json
{
    "type": "version_label",
    "kwargs": {},
    ...
}
```

`type`: Widget type
> - Value must be one of the available widget types
```json
"type": "version_label"
```

<br>

`kwargs`: (**Optional**) Widget configuration
> - Default: Loaded from theme file or CustomTkinter default values
> - See [Kwargs](#kwargs) for all whitelisted arguments
```json
"kwargs": {...}
```

<br>

`placement_mode`: Widget placement mode
> - Value must be one of `"grid"`, `"pack"`, `"place"`
```json
"placement_mode": "grid"
```

<br>

`placement_kwargs`: (**Optional**) Placement mode configuration
> - Default: not configured
> - See [Placement Kwargs](#placement-kwargs) for all whitelisted arguments
```json
"placement_kwargs": {...}
```
</details>


<details>
<summary><strong>file_version_label</strong></summary>

Localized label that displays the current file version, only visible if the setting for it is turned on
```json
{
    "type": "file_version_label",
    "kwargs": {},
    ...
}
```

`type`: Widget type
> - Value must be one of the available widget types
```json
"type": "file_version_label"
```

<br>

`kwargs`: (**Optional**) Widget configuration
> - Default: Loaded from theme file or CustomTkinter default values
> - See [Kwargs](#kwargs) for all whitelisted arguments
```json
"kwargs": {...}
```

<br>

`placement_mode`: Widget placement mode
> - Value must be one of `"grid"`, `"pack"`, `"place"`
```json
"placement_mode": "grid"
```

<br>

`placement_kwargs`: (**Optional**) Placement mode configuration
> - Default: not configured
> - See [Placement Kwargs](#placement-kwargs) for all whitelisted arguments
```json
"placement_kwargs": {...}
```
</details>



<h3 id="kwargs">Kwargs</h3>


<details>
<summary><strong>frame</strong></summary>

```json
"kwargs": {
    "width": 0,
    "height": 28,
    "corner_radius": 4,
    "border_width": 1,
    "fg_color": "#F00",
    "border_color": "#00F"
}
```

`width`: (**Optional**) Frame width
> - Default: CustomTkinter default values
> - Value must be a positive integer value
```json
"width": 100
```

<br>

`height`: (**Optional**) Frame height
> - Default: CustomTkinter default values
> - Value must be a positive integer value
```json
"height": 28
```

<br>

`corner_radius`: (**Optional**) Frame corner radius
> - Default: Loaded from theme file
> - Value must be a positive integer value
```json
"corner_radius": 4
```

<br>

`border_width`: (**Optional**) Frame border width
> - Default: Loaded from theme file
> - Value must be a positive integer value
```json
"border_width": 1
```

<br>

`fg_color`: (**Optional**) Foreground color
> - Default: Loaded from theme file
> - Value must be a string or a list of 2 string values
> - Value must be a valid hex color, `"transparent"` or one of `"{accent_normal}"`, `"{accent_light_1}"`, `"{accent_light_2}"`, `"{accent_light_3}"`, `"{accent_dark_1}"`, `"{accent_dark_2}"`, `"{accent_dark_3}"`
```json
"fg_color": "#CC0037",
"fg_color": ["#F3F3F3", "#202020"]
```

<br>

`border_color`: (**Optional**) Border color
> - Default: Loaded from theme file
> - Value must be a string or a list of 2 string values
> - Value must be a valid hex color or one of `"{accent_normal}"`, `"{accent_light_1}"`, `"{accent_light_2}"`, `"{accent_light_3}"`, `"{accent_dark_1}"`, `"{accent_dark_2}"`, `"{accent_dark_3}"`
```json
"border_color": "#CC0037",
"border_color": ["#F3F3F3", "#202020"]
```

</details>


<details>
<summary><strong>button</strong></summary>

```json
"kwargs": {
    "width": 0,
    "height": 28,
    "corner_radius": 4,
    "border_width": 1,
    "border_spacing": 2,
    "fg_color": "#F00",
    "hover_color": "#0F0",
    "border_color": "#00F",
    "text_color": "#000",
    "text": "My Button",
    "compound": "left",
    "anchor": "",
    "cursor": "hand2",
    "hover": true,
    "font": {...},
    "image": {...}
}
```

`width`: (**Optional**) Button width
> - Default: CustomTkinter default values
> - Value must be a positive integer value
```json
"width": 100
```

<br>

`height`: (**Optional**) Button height
> - Default: CustomTkinter default values
> - Value must be a positive integer value
```json
"height": 28
```

<br>

`corner_radius`: (**Optional**) Button corner radius
> - Default: Loaded from theme file
> - Value must be a positive integer value
```json
"corner_radius": 4
```

<br>

`border_width`: (**Optional**) Button border width
> - Default: Loaded from theme file
> - Value must be a positive integer value
```json
"border_width": 1
```

<br>

`border_spacing`: (**Optional**) Spacing between text and image and border
> - Default: 2px
> - Value must be a positive integer value
```json
"border_spacing": 2
```

<br>

`fg_color`: (**Optional**) Foreground color
> - Default: Loaded from theme file
> - Value must be a string or a list of 2 string values
> - Value must be a valid hex color, `"transparent"` or one of `"{accent_normal}"`, `"{accent_light_1}"`, `"{accent_light_2}"`, `"{accent_light_3}"`, `"{accent_dark_1}"`, `"{accent_dark_2}"`, `"{accent_dark_3}"`
```json
"fg_color": "#CC0037",
"fg_color": ["#F3F3F3", "#202020"]
```

<br>

`hover_color`: (**Optional**) Hover color
> - Default: Loaded from theme file
> - Value must be a string or a list of 2 string values
> - Value must be a valid hex color, `"transparent"` or one of `"{accent_normal}"`, `"{accent_light_1}"`, `"{accent_light_2}"`, `"{accent_light_3}"`, `"{accent_dark_1}"`, `"{accent_dark_2}"`, `"{accent_dark_3}"`
```json
"hover_color": "#CC0037",
"hover_color": ["#F3F3F3", "#202020"]
```

<br>

`border_color`: (**Optional**) Border color
> - Default: Loaded from theme file
> - Value must be a string or a list of 2 string values
> - Value must be a valid hex color or one of `"{accent_normal}"`, `"{accent_light_1}"`, `"{accent_light_2}"`, `"{accent_light_3}"`, `"{accent_dark_1}"`, `"{accent_dark_2}"`, `"{accent_dark_3}"`
```json
"border_color": "#CC0037",
"border_color": ["#F3F3F3", "#202020"]
```

<br>

`text_color`: (**Optional**) Text color
> - Default: Loaded from theme file
> - Value must be a string or a list of 2 string values
> - Value must be a valid hex color or one of `"{accent_normal}"`, `"{accent_light_1}"`, `"{accent_light_2}"`, `"{accent_light_3}"`, `"{accent_dark_1}"`, `"{accent_dark_2}"`, `"{accent_dark_3}"`
```json
"text_color": "#CC0037",
"text_color": ["#F3F3F3", "#202020"]
```

<br>

`text`: (**Optional**) Button text
> - Default: no text
> - Value must be a string value
> - If localized_string is specified, this value is ignored
```json
"text": "My button"
```

<br>

`compound`: (**Optional**) Image position relative to text
> - Default: center
> - Value must be one of `"left"`, `"right"`, `"top"`, `"bottom"`
```json
"compound": "left"
```

<br>

`anchor`: (**Optional**) Text and image anchor point within the button
> - Default: unconfigured
> - Value must be `"center"` or a combination of `"n"`, `"s"`, `"e"`, `"w"`
```json
"anchor": "center"
```

<br>

`cursor`: (**Optional**) Button hover cursor
> - Default: Default cursor
> - Value must be a [valid Tkinter cursor](https://www.pythontutorial.net/tkinter/tkinter-cursors/)
```json
"cursor": "hand2"
```

<br>

`hover`: (**Optional**) Enable/disable hover effect
> - Default: true
> - Value must be a boolean value
```json
"hover": true
```

<br>

`font`: (**Optional**) Text font
> - Default: CustomTkinter default values
> - Value must be a valid font object (See [Kwargs](#kwargs) > font)
```json
"font": {
    "family": "Roboto",
    "size": 12
}
```

<br>

`image`: (**Optional**) Display an image next to your text
> - Default: no image
> - Value must be a valid image object (See [Kwargs](#kwargs) > image)
```json
"image": {
    "light": "{RESOURCES}/image.png",
    "size": 24
}
```

</details>


<details>
<summary><strong>progress_bar</strong></summary>

```json
"kwargs": {
    "width": 0,
    "height": 28,
    "border_width": 0,
    "corner_radius": 0,
    "mode": "indeterminate",
    "orientation": "horizontal",
    "fg_color": "transparent",
    "progress_color": "#F00",
    "border_color": "#0F0",
    "indeterminate_speed": 1,
}
```

`width`: (**Optional**) Progress bar width
> - Default: CustomTkinter default values
> - Value must be a positive integer value
```json
"width": 100
```

<br>

`height`: (**Optional**) Progress bar height
> - Default: CustomTkinter default values
> - Value must be a positive integer value
```json
"height": 10
```

<br>

`border_width`: (**Optional**) Progress bar border width
> - Default: Loaded from theme file
> - Value must be a positive integer value
```json
"border_width": 10
```

<br>

`corner_radius`: (**Optional**) Progress bar corner radius
> - Default: Loaded from theme file
> - Value must be a positive integer value
```json
"corner_radius": 10
```

<br>

`mode`: (**Optional**) Progress bar mode
> - Default: determinate
> - Value must be one of `"determinate"`, `"indeterminate"`
```json
"mode": "determinate"
```

<br>

`orientation`: (**Optional**) Progress bar orientation
> - Default: horizontal
> - Value must be one of `"horizontal"`, `"vertical"`
```json
"orientation": "horizontal"
```

<br>

`fg_color`: (**Optional**) Foreground color
> - Default: Loaded from theme file
> - Value must be a string or a list of 2 string values
> - Value must be a valid hex color or one of `"{accent_normal}"`, `"{accent_light_1}"`, `"{accent_light_2}"`, `"{accent_light_3}"`, `"{accent_dark_1}"`, `"{accent_dark_2}"`, `"{accent_dark_3}"`
```json
"fg_color": "#CC0037",
"fg_color": ["#F3F3F3", "#202020"]
```

<br>

`progress_color`: (**Optional**) Progress color
> - Default: Loaded from theme file
> - Value must be a string or a list of 2 string values
> - Value must be a valid hex color or one of `"{accent_normal}"`, `"{accent_light_1}"`, `"{accent_light_2}"`, `"{accent_light_3}"`, `"{accent_dark_1}"`, `"{accent_dark_2}"`, `"{accent_dark_3}"`
```json
"progress_color": "#CC0037",
"progress_color": ["#F3F3F3", "#202020"]
```

<br>

`border_color`: (**Optional**) Slider border color
> - Default: Loaded from theme file
> - Value must be a string or a list of 2 string values
> - Value must be a valid hex color or one of `"{accent_normal}"`, `"{accent_light_1}"`, `"{accent_light_2}"`, `"{accent_light_3}"`, `"{accent_dark_1}"`, `"{accent_dark_2}"`, `"{accent_dark_3}"`
```json
"border_color": "#CC0037",
"border_color": ["#F3F3F3", "#202020"]
```

<br>

`fg_color`: (**Optional**) Progress bar background color
> - Default: Loaded from theme file
> - Value must be a string or a list of 2 string values
> - Value must be a valid hex color or one of `"{accent_normal}"`, `"{accent_light_1}"`, `"{accent_light_2}"`, `"{accent_light_3}"`, `"{accent_dark_1}"`, `"{accent_dark_2}"`, `"{accent_dark_3}"`
```json
"fg_color": "#CC0037",
"fg_color": ["#F3F3F3", "#202020"]
```

<br>

`indeterminate_speed`: (**Optional**) Progress bar speed (in indeterminate mode)
> - Default: 1
> - Value must be a float value between 0 and 1
```json
"indeterminate_speed": 1
```

</details>


<details>
<summary><strong>label</strong></summary>

This includes `status_label`, `channel_label`, `version_label` and `file_version_label`
```json
"kwargs": {
    "width": 0,
    "height": 28,
    "corner_radius": 0,
    "padx": 0,
    "pady": 0,
    "wraplength": 0,
    "text": "My Label",
    "compound": "left",
    "anchor": "center",
    "justify": "left",
    "fg_color": "transparent",
    "text_color": "#F00",
    "font": {...},
    "image": {...},
    "gif": {...},
}
```

`width`: (**Optional**) Label width
> - Default: CustomTkinter default values
> - Value must be a positive integer value
```json
"width": 0
```

<br>

`height`: (**Optional**) Label height
> - Default: CustomTkinter default values
> - Value must be a positive integer value
```json
"height": 0
```

<br>

`corner_radius`: (**Optional**) Label corner radius
> - Default: Loaded from theme file or CustomTkinter default values
> - Value must be a positive integer value
```json
"corner_radius": 0
```

<br>

`padx`: (**Optional**) Label additional padding
> - Default: 0
> - Value must be a positive integer value
```json
"padx": 0
```

<br>

`pady`: (**Optional**) Label additional padding
> - Default: 0
> - Value must be a positive integer value
```json
"pady": 0
```

<br>

`wraplength`: (**Optional**) Label text wraplength
> - Default: 0 (doesn't wrap)
> - Value must be a positive integer value
```json
"wraplength": 0
```

<br>

`text`: (**Optional**) Label text
> - Default: no text
> - If the label is one of `status_label`, `channel_label`, `version_label` or `file_version_label`, this value is ignored
> - If localized_string is specified, this value is ignored
```json
"text": "My label"
```

<br>

`compound`: (**Optional**) Image position relative to text
> - Default: center
> - Value must be one of `"left"`, `"right"`, `"center"`, `"top"`, `"bottom"`
```json
"compound": "center"
```

<br>

`anchor`: (**Optional**) Text anchor point within the label
> - Default: unconfigured
> - Value must be `"center"` or a combination of `"n"`, `"s"`, `"e"`, `"w"`
```json
"anchor": "center"
```

<br>

`justify`: (**Optional**) Text alignment
> - Default: center
> - Value must be one of `"left"`, `"right"`, `"center"`
```json
"justify": "center"
```

<br>

`fg_color`: (**Optional**) Widget background color
> - Default: Loaded from theme file or transparent
> - Value must be a string or a list of 2 string values
> - Value must be a valid hex color, `"transparent"`, or one of `"{accent_normal}"`, `"{accent_light_1}"`, `"{accent_light_2}"`, `"{accent_light_3}"`, `"{accent_dark_1}"`, `"{accent_dark_2}"`, `"{accent_dark_3}"`
```json
"fg_color": "#CC0037",
"fg_color": ["#F3F3F3", "#202020"]
```

<br>

`text_color`: (**Optional**) Text color
> - Default: Loaded from theme file
> - Value must be a string or a list of 2 string values
> - Value must be a valid hex color or one of `"{accent_normal}"`, `"{accent_light_1}"`, `"{accent_light_2}"`, `"{accent_light_3}"`, `"{accent_dark_1}"`, `"{accent_dark_2}"`, `"{accent_dark_3}"`
```json
"text_color": "#CC0037",
"text_color": ["#F3F3F3", "#202020"]
```

<br>

`font`: (**Optional**) Text font
> - Default: CustomTkinter default values
> - Value must be a valid font object (See [Kwargs](#kwargs) > font)
```json
"font": {
    "family": "Roboto",
    "size": 12
}
```

<br>

`image`: (**Optional**) Display an image next to your text
> - Default: no image
> - Value must be a valid image object (See [Kwargs](#kwargs) > image)
```json
"image": {
    "light": "{RESOURCES}/image.png",
    "size": 64
}
```

<br>

`gif`: (**Optional**) Display a gif next to your text
> - Default: no gif
> - Value must be a valid gif object (See [Kwargs](#kwargs) > gif)
> - This option is unavailable for `status_label`, `channel_label`, `version_label`, `file_version_label` and other localized labels
```json
"gif": {
    "path": "{RESOURCES}/my_awesome_gif.gif",
    "size": 128,
    "loop": 1
}
```
</details>


<details>
<summary><strong>font</strong></summary>

Configure your font
```json
"font": {
    "family": "Roboto",
    "size": 13,
    "weight": "normal",
    "slant": "roman",
    "underline": false,
    "overstrike": false
}
```

`family`: (**Optional**) Font family
> - Default: Loaded from theme or CustomTkinter default values
> - Value must be a the name of your font (the font must be installed on your system)
```json
"family": "Roboto"
```

<br>

`size`: (**Optional**) Font size
> - Default: Loaded from theme or CustomTkinter default values
> - Value must be a positive integer value
```json
"size": 13
```

<br>

`weight`: (**Optional**) Font weight
> - Default: Loaded from theme or CustomTkinter default values
> - Value must be one of `"normal"`, `"bold"`
```json
"weight": "normal"
```

<br>

`slant`: (**Optional**) Font slant
> - Default: roman
> - Value must be one of `"roman"`, `"italic"`
```json
"slant": "roman"
```

<br>

`underline`: (**Optional**) Specify whether to font should be <u>underlined</u>
> - Default: false
> - Value must be a boolean value
```json
"underline": false
```

<br>

`overstrike`: (**Optional**) Specify whether to font should be ~~strikethrough~~
> - Default: false
> - Value must be a boolean value
```json
"overstrike": false
```

</details>


<details>
<summary><strong>image</strong></summary>

Configure your image. (if only one of "light" and "dark" is specified, the same image will be used for both appearance modes)
```json
"image": {
    "light": "{RESOURCES}/image_light.png",
    "dark": "{RESOURCES}/image_dark.png",
    "size": [200, 300],
}
```

`light`: (**Optional**) Light image path
> - Default: none (uses dark image instead)
> - Value must be a string value
> - Filepaths starting with `{RESOURCES}` will point to the launcher's base directory:
> - `{RESOURCES}/image.png` -> `%LOCALAPPDATA%/Kliko's modloader/Launchers/my_custom_launcher/image.png`
```json
"light": "{RESOURCES}/image.png"
```

<br>

`dark`: (**Optional**) Dark image path
> - Default: none (uses light image instead)
> - Value must be a string value
> - Filepaths starting with `{RESOURCES}` will point to the launcher's base directory:
> - `{RESOURCES}/image.png` -> `%LOCALAPPDATA%/Kliko's modloader/Launchers/my_custom_launcher/image.png`
```json
"dark": "{RESOURCES}/image.png"
```

<br>

`size`: (**Optional**) Image size
> - Default: unconfigured (if no size is specified, the image won't be visible)
> - Value must be an integer or a list of 2 integers
```json
"size": 256
```

</details>


<details>
<summary><strong>gif</strong></summary>

Display a gif instead of an image. Added in custom launcher version 1.0.1
```json
"gif": {
    "path": "{RESOURCES}/my_awesome_gif.gif",
    "size": 128,
    "loop": 1
}
```

`path`: Gif path
> - Value must be a string value
> - Filepaths starting with `{RESOURCES}` will point to the launcher's base directory:
> - `{RESOURCES}/image.png` -> `%LOCALAPPDATA%/Kliko's modloader/Launchers/my_custom_launcher/image.png`
```json
"path": "{RESOURCES}/my_awesome_gif.gif"
```

<br>

`size`: Gif size
> - Value must be an integer or a list of 2 integers
```json
"size": 128
```

<br>

`loop`: (**Optional**) Gif looping
> - Default: Attempt to read from gif file metadata, otherwise 0
> - Value must be 0 or a positive integer
> - 0 means the gif loops infinitely
```json
"loop": 0
```

</details>



<h3 id="placement-kwargs">Placement Kwargs</h3>


<details>
<summary><strong>grid</strong></summary>

Used in the GRID geometry manager
> - More information can be found here: https://www.pythontutorial.net/tkinter/tkinter-grid/
```json
"placement_kwargs": {
    "column": 0,
    "row": 0,
    "columnspan": 1,
    "rowspan": 1,
    "ipadx": 8,
    "ipady": 8,
    "padx": [8, 12],
    "pady": [8, 12],
    "sticky": "nsew"
}
```

`column`: (**Optional**) Widget column
> - Default: managed by tkinter
> - Value must be a positive integer value
```json
"column": 0
```

<br>

`row`: (**Optional**) Widget row
> - Default: managed by tkinter
> - Value must be a positive integer value
```json
"row": 0
```

<br>

`columnspan`: (**Optional**) The number of columns that the widget will take up
> - Default: 1
> - Value must be a positive integer value
```json
"columnspan": 1
```

<br>

`rowspan`: (**Optional**) The number of rows that the widget will take up
> - Default: 1
> - Value must be a positive integer value
```json
"rowspan": 1
```

<br>

`ipadx`: (**Optional**) Internal horizontal widget padding
> - Default: 0
> - Value must be a positive integer value
```json
"ipadx": 0
```

<br>

`ipady`: (**Optional**) Internal vertical widget padding
> - Default: 0
> - Value must be a positive integer value
```json
"ipady": 0
```

<br>

`padx`: (**Optional**) External horizontal widget padding
> - Default: 0
> - Value must be a positive integer value or a list of 2 positive integer values
```json
"padx": [8, 12]
```

<br>

`pady`: (**Optional**) External vertical widget padding
> - Default: 0
> - Value must be a positive integer value or a list of 2 positive integer values
```json
"pady": [8, 12]
```

<br>

`sticky`: (**Optional**) Specify what should happen if the widget is smaller than its column/row
> - Default: unconfigured
> - Value must be a combination of `"n"`, `"s"`, `"e"`, `"w"`
```json
"sticky": "nsew"
```
</details>


<details>
<summary><strong>pack</strong></summary>

Used in the PACK geometry manager
> - More information can be found here: https://www.pythontutorial.net/tkinter/tkinter-pack/
```json
"placement_kwargs": {
    "width": 200,
    "height": 200,
    "ipadx": 8,
    "ipady": 8,
    "padx": 0,
    "pady": 0,
    "side": "top",
    "fill": "none",
    "anchor": "center",
    "expand": false
}
```

`width`: (**Optional**) Widget width
> - Default: managed by tkinter
> - Value must be a positive integer value
```json
"width": 0
```

<br>

`height`: (**Optional**) Widget height
> - Default: managed by tkinter
> - Value must be a positive integer value
```json
"height": 0
```

<br>

`ipadx`: (**Optional**) Internal horizontal widget padding
> - Default: 0
> - Value must be a positive integer value
```json
"ipadx": 0
```

<br>

`ipady`: (**Optional**) Internal vertical widget padding
> - Default: 0
> - Value must be a positive integer value
```json
"ipady": 0
```

<br>

`padx`: (**Optional**) External horizontal widget padding
> - Default: 0
> - Value must be a positive integer value or a list of 2 positive integer values
```json
"padx": [8, 12]
```

<br>

`pady`: (**Optional**) External vertical widget padding
> - Default: 0
> - Value must be a positive integer value or a list of 2 positive integer values
```json
"pady": [8, 12]
```

<br>

`side`: (**Optional**) Specify the direction of your widget layout
> - Default: top
> - Value must be one of `"top"`, `"bottom"`, `"left"`, `"right"`
```json
"side": "top"
```

<br>

`fill`: (**Optional**) Specify how the widget should expand if there is more space than needed
> - Default: none
> - Value must be one of `"none"`, `"x"`, `"y"`, `"both"`
```json
"fill": "none"
```

<br>

`expand`: (**Optional**) Specify if the widget should expand if there is more space than needed
> - Default: false
> - Value must be a boolean value
```json
"expand": false
```

<br>

`anchor`: (**Optional**) Specify the anchor point of the widget
> - Default: unconfigured
> - Value must be `"center"` or a combination of `"n"`, `"s"`, `"e"`, `"w"`
```json
"anchor": "center"
```
</details>


<details>
<summary><strong>place</strong></summary>

Used in the PLACE geometry manager
> - More information can be found here: https://www.pythontutorial.net/tkinter/tkinter-place/
```json
"placement_kwargs": {
    "width": 200,
    "relwidth": 0,
    "height": 200,
    "relheight": 0,
    "x": 0,
    "relx": 0,
    "y": 0,
    "rely": 0,
    "anchor": "center"
}
```

`width`: (**Optional**) Widget width
> - Default: managed by tkinter
> - Value must be a positive integer value
```json
"width": 0
```

<br>

`relwidth`: (**Optional**) Widget relative width
> - Default: managed by tkinter
> - Value must be a float value between 0 and 1
```json
"relwidth": 0
```

<br>

`height`: (**Optional**) Widget height
> - Default: managed by tkinter
> - Value must be a positive integer value
```json
"height": 0
```

<br>

`relheight`: (**Optional**) Widget relative height
> - Default: managed by tkinter
> - Value must be a float value between 0 and 1
```json
"relheight": 0
```

<br>

`x`: (**Optional**) Widget x position
> - Default: managed by tkinter
> - Value must be a positive integer value
```json
"x": 0
```

<br>

`relx`: (**Optional**) Widget relative x position
> - Default: managed by tkinter
> - Value must be a float value between 0 and 1
```json
"relx": 0
```

<br>

`y`: (**Optional**) Widget y position
> - Default: managed by tkinter
> - Value must be a positive integer value
```json
"y": 0
```

<br>

`rely`: (**Optional**) Widget relative y position
> - Default: managed by tkinter
> - Value must be a float value between 0 and 1
```json
"rely": 0
```

<br>

`anchor`: (**Optional**) Specify the anchor point of the widget
> - Default: unconfigured
> - Value must be `"center"` or a combination of `"n"`, `"s"`, `"e"`, `"w"`
```json
"anchor": "center"
```
</details>



<h2 id="theme">theme.json</h2>

Theme files are similar to stylesheets, it allows you to set default values for different widgets. To get started, copy the CustomTkinter default theme and change the values: https://github.com/TomSchimansky/CustomTkinter/blob/master/customtkinter/assets/themes/dark-blue.json



<h2 id="example">Example</h2>

<details>
<summary><strong>launcher.json</strong></summary>

```json
{
    "version": "1.0.0",

    "window": {
        "resizable": false,
        "grid_columnconfigure": {
            "0": {"weight": 1}
        },
        "grid_rowconfigure": {
            "1": {"weight": 1}
        },
        "theme": "{RESOURCES}/theme.json"
    },

    "widgets": [
        {
            "type": "frame",
            "kwargs": {
                "height": 32
            },
            "placement_mode": "grid",
            "placement_kwargs": {
                "column": 0,
                "row": 0,
                "sticky": "nsew",
                "padx": 8,
                "pady": 4
            },
            "grid_columnconfigure": {
                "1": {"weight": 1}
            },
            "widgets": [
                {
                    "type": "file_version_label",
                    "kwargs": {
                        "text_color": ["#5C5C5C", "#CCCCCC"],
                        "font": {"size": 12}
                    },
                    "placement_mode": "grid",
                    "placement_kwargs": {
                        "column": 0,
                        "row": 0,
                        "sticky": "w"
                    }
                },
                {
                    "type": "version_label",
                    "kwargs": {
                        "text_color": ["#5C5C5C", "#CCCCCC"],
                        "font": {"size": 12}
                    },
                    "placement_mode": "grid",
                    "placement_kwargs": {
                        "column": 1,
                        "row": 0
                    }
                },
                {
                    "type": "channel_label",
                    "kwargs": {
                        "text_color": ["#5C5C5C", "#CCCCCC"],
                        "font": {"size": 12}
                    },
                    "placement_mode": "grid",
                    "placement_kwargs": {
                        "column": 2,
                        "row": 0,
                        "sticky": "e"
                    }
                }
            ]
        },
        {
            "type": "frame",
            "placement_mode": "grid",
            "placement_kwargs": {
                "column": 0,
                "row": 1,
                "sticky": "nsew",
                "padx": 32,
                "pady": 16
            },
            "grid_columnconfigure": {
                "0": {"weight": 1}
            },
            "widgets": [
                {
                    "type": "label",
                    "kwargs": {
                        "image": {
                            "light": "{RESOURCES}/logo.png",
                            "size": 128
                        }
                    },
                    "placement_mode": "grid",
                    "placement_kwargs": {
                        "column": 0,
                        "row": 0
                    }
                },
                {
                    "type": "status_label",
                    "kwargs": {
                        "font": {"size": 16}
                    },
                    "placement_mode": "grid",
                    "placement_kwargs": {
                        "column": 0,
                        "row": 1,
                        "pady": [12, 0],
                        "sticky": "ew"
                    }
                },
                {
                    "type": "progress_bar",
                    "kwargs": {
                        "width": 456,
                        "height": 8,
                        "mode": "indeterminate"
                    },
                    "placement_mode": "grid",
                    "placement_kwargs": {
                        "column": 0,
                        "row": 2,
                        "pady": [12, 0],
                        "sticky": "ew"
                    }
                },
                {
                    "type": "button",
                    "localized_string": "launcher.button.cancel",
                    "placement_mode": "grid",
                    "placement_kwargs": {
                        "column": 0,
                        "row": 3,
                        "pady": [12, 0]
                    },
                    "action": "cancel"
                }
            ]
        }
    ]
}
```

</details>

<details>
<summary><strong>theme.json</strong></summary>

```json
{
    "CTk": {
        "fg_color": ["#F3F3F3", "#202020"]
    },
    "CTkFrame": {
        "corner_radius": 0,
        "border_width": 0,
        "fg_color": "transparent",
        "border_color": ["#000", "#000"]
    },
    "CTkButton": {
        "corner_radius": 4,
        "border_width": 0,
        "fg_color": ["#F20041", "#CC0037"],
        "hover_color": ["#CC0037", "#F20041"],
        "border_color": ["#000", "#000"],
        "text_color": ["#1A1A1A", "#FFFFFF"],
        "text_color_disabled": ["#1A1A1A", "#FFFFFF"]
    },
    "CTkLabel": {
        "corner_radius": 0,
        "fg_color": "transparent",
        "text_color": ["#1A1A1A", "#FFFFFF"]
    },
    "CTkProgressBar": {
        "corner_radius": 1000,
        "border_width": 0,
        "fg_color": ["#E6E6E6", "#353535"],
        "progress_color": ["#F20041", "#CC0037"],
        "border_color": ["#000", "#000"]
    },
    "CTkFont": {
        "family": "Segoe UI",
        "size": 14,
        "weight": "normal"
    }
}
```

</details>