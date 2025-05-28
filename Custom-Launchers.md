> [!IMPORTANT]
> Custom launchers are not yet available in Kliko's modloader.
> the only reason you can see this page is because I don't know how to make it private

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

Frames are containers for other widgets, similar to HTML `<div>` objects.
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
WIP



<h3 id="placement-kwargs">Placement Kwargs</h3>
WIP



<h2 id="theme">theme.json</h2>
WIP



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
                    },
                    "action": "cancel"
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