# UI Data & Configuration

This header file consolidates several data structures (`structs`) and utility functions that are central to managing the application's user interface. It covers three main areas: persistent user settings (**`UIState`**), shared runtime assets (**`UIResources`**), and visual styling (**`UITheme`**).

---

## `UIState` Struct

The `UIState` struct is responsible for managing all persistent, user-configurable settings. It holds data that needs to be saved between application sessions, such as directory paths, audio settings, and theme preferences. It uses the **nlohmann/json** library for serialization.

### Member Variables

* `std::string fileBrowserDirectory`: The last directory viewed in the file browser.
* `std::vector<std::string> vstDirectories`: A list of directories to scan for VST plugins.
* `std::string selectedTheme`: The name of the currently active theme (e.g., "Dark").
* `double sampleRate`: The sample rate for the audio engine.
* `int autoSaveIntervalSeconds`: The time in seconds between automatic project saves.
* `bool settingsShown`: A flag to control the visibility of the settings panel.

### Member Functions

#### `inline void saveConfig()`

* This function serializes the current state of the `UIState` object into a JSON file.
* **Implementation Details:**
    * Creates a `json` object from the member variables.
    * Writes the formatted JSON data to `config.json` in the application's root directory.

#### `inline void loadConfig()`

* This function loads settings from `config.json` and populates the `UIState` members.
* **Implementation Details:**
    * Reads and parses the `config.json` file.
    * If the file doesn't exist or a key is missing, the default value for the member variable is retained.
    * Safely checks the type of each JSON value before assignment to prevent runtime errors.

---

## `UIResources` Struct

The `UIResources` struct is a simple container for shared, application-wide UI resources that are loaded at runtime. This avoids the need to redundantly load assets for different components.

### Member Variables

* `std::string dejavuSansFont`, `spaceMonoFont`, etc.: These strings hold the file paths to the various font files used throughout the application.
* `UITheme* activeTheme`: A pointer to the `UITheme` object that is currently active, dictating the application's color scheme.

---

## `ComponentLayoutData` Struct

This struct is a data container used to store the layout properties of a single `MULOComponent`. It is primarily used when saving and loading the UI layout to and from a configuration file.

### Member Variables

* `uilo::Container* parent`: A pointer to the component's parent container in the UI hierarchy.
* `uilo::Align alignment`: The alignment of the component within its parent (e.g., `uilo::Align::TOP_LEFT`).
* `std::string relativeTo`: The name of another component that this component may be positioned relative to.

---

## `UITheme` Struct & Themes

The `UITheme` struct defines a complete color palette for the application, allowing for easy and comprehensive visual customization.

### Member Variables

Each member is an `sf::Color` that corresponds to a specific category of UI elements.

* `sf::Color button_color`: The color for standard buttons.
* `sf::Color track_color`: The background color for audio tracks.
* `sf::Color primary_text_color`: The color for primary text elements.
* `sf::Color clip_color`: The color used for audio clips on the timeline.
* `sf::Color wave_form_color`: The color of the audio waveform visualization.

### `Themes` Namespace

This namespace provides several pre-defined, `const` instances of `UITheme` that a user can select from.

* **Pre-defined Themes**: `Dark`, `Light`, `Cyberpunk`, `Forest`, `Ocean`, `Sunset`, `Monochrome`, and `Solarized`.
* **`AllThemeNames`**: An `initializer_list` of strings containing the names of all available themes, useful for populating a theme selection dropdown in a settings menu.

---

## Helper Functions

These are global utility functions for theme and layout management.

### `inline void applyTheme(UIResources& resources, const std::string& themeName)`

* Applies a chosen theme to the application.
* **Parameters:**
    * `resources`: A reference to the application's `UIResources` object.
    * `themeName`: The name of the theme to apply (e.g., "Dark").
* **Implementation Details:**
    * It uses a series of `if-else if` statements to match the `themeName` string to a pre-defined theme in the `Themes` namespace.
    * It then sets the `activeTheme` pointer in the `resources` object to point to the chosen `UITheme` instance.

### `inline std::string getAlignmentString(uilo::Align alignment)`

* Converts a `uilo::Align` enum value into a human-readable string.
* **Parameters:**
    * `alignment`: The `uilo::Align` enum value, which is a bitmask.
* **Returns:** A `std::string` representation of the alignment (e.g., "Top", "Bottom Left"). This is primarily used for debugging or for displaying layout information in the UI.