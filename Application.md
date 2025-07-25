# Application Class Documentation
The `Application` class serves as the central orchestrator for the MULO digital audio workstation (DAW) application. It manages the user interface, interacts with the audio engine, handles user input, and maintains the application's state, including undo/redo functionality and persistent configuration.

---

## 1. Core Functionality

### `Application()` Constructor
Initializes the application. This involves:
* Initializing the SFML window and view via `initWindow()`.
* Loading necessary UI resources (e.g., fonts) via `initUIResources()`.
* **[New]** Loading persistent configuration (theme, sample rate, auto-save interval, last project path) from `config.json` via `loadConfig()`.
* **[New]** Constructing the complete UI, including new elements like the settings page, context menus, and tooltips, via `initUI()`.
* Creating a new "untitled" composition in the `Engine`.
* Adding a default "Master" track to the `Engine`.
* **[Changed]** If a `lastSavePath` is found in the configuration, the most recent project is reloaded. Otherwise, a default `empty_project.mpf` composition is loaded.
* Initializes the undo stack with the current engine state.
* **[New]** Starts the auto-save timer.

### `~Application()` Destructor
Cleans up resources.
* **[New]** Saves the current configuration (theme, sample rate, project name, BPM, auto-save interval) to `config.json` via `saveConfig()`.
* Deletes the `UILO` instance.

### `void update()`
This method is called repeatedly in the main application loop. Its responsibilities have been refactored into specialized handler methods for clarity.
* Checks if the UI window is still running.
* **[New]** Checks if an auto-save is due via `checkAutoSave()`.
* **[New]** Manages text input if an input field is active, capturing keyboard events.
* **[New]** Delegates all other input handling to a series of dedicated methods (see **Input Handling** section below).
* **[New]** Calls `updateTimeline()` to manage playhead position and dynamic drawing of clips and measures.
* **Undo/Redo Logic:**
    * If the `Engine`'s state has changed and no text input is active, the current state is pushed onto the `undoStack`.
    * Detects `Ctrl+Z` (undo) and `Ctrl+Y` (redo) key presses.
* Updates the `UILO` to refresh the UI.
* **[New]** If a composition load is pending (via `loadComposition`), it is finalized at the end of the update loop.

### `void render()`
This method is responsible for drawing the user interface to the screen.
* **[New]** It first clears the main `sf::RenderWindow`.
* Then, it calls the `render()` method of the `UILO` instance to draw all UI elements.
* Finally, it displays the rendered frame on the window.

### `bool isRunning() const`
Returns a boolean indicating whether the application's UI window is currently open and running.

### `void rebuildUI()`
Reconstructs major parts of the UI based on the current state. This is more comprehensive than the private `rebuildUIFromEngine`.
* Calls `rebuildUIFromEngine()` to rebuild all track-related elements in the timeline and mixer.
* Calls `buildFileTreeUI()` to reconstruct the file browser view.

---

## 2. UI Structure and Components
The UI is built with the `UILO` library and rendered into an `sf::RenderWindow`. The application now uses three primary pages: **"timeline"** (default), **"mixer"**, and **"settings"**.

### Private UI Element Pointers
These pointers are updated with more specific types and include new elements for advanced functionality.
* `topRowElement`: The top bar containing global controls.
* `fileBrowserElement`: A `ScrollableColumn` that holds the dynamic file tree.
* `masterTrackElement`: The UI for the Master track's controls in the timeline view.
* `timelineElement`: A `ScrollableColumn` for the main track timeline area.
* `mixerElement`: A `ScrollableRow` for the horizontal mixer view.
* `masterMixerTrackElement`: The UI for the Master track in the mixer view.
* `browserAndTimelineElement` / `browserAndMixerElement`: Root elements combining the file browser with the timeline or mixer.
* `fxRackElement`: Placeholder for future FX rack functionality.
* **[New]** `settingsColumnElement`: A `ScrollableColumn` containing all the elements for the settings page.
* **[New]** `contextMenu`: A `FreeColumn` that appears on right-click.
* **[New]** `toolTip`: A `FreeColumn` used to display hover-activated tooltips.
* **[New]** `dropdownMenu`, `sampleRateDropdownMenu`: `FreeColumn` elements used to display dropdown options.

### Private UI Component Definitions (Methods)
These methods build the various sections of the UI.
* `topRow()`: Defines the application's top control bar.
* `fileBrowser()`: **[Changed]** Now defines a `ScrollableColumn` that is dynamically populated with a file and directory tree using `buildFileTreeUI()`.
* `track()`: **[Changed]** Creates the left-hand control panel for a track (name, mute/solo, volume). The timeline portion with clips is now drawn dynamically in `update()`.
* `mixerTrack()`: Generates the UI for a single vertical mixer channel.
* **[New]** `masterMixerTrack()`: Creates the specific UI element for the Master track in the mixer view.
* **[New]** `settingsColumn()`: Defines the layout for the settings page, including text input fields and buttons for dropdowns.
* **[New]** `generateDropdown()`: A helper that creates a `FreeColumn` populated with selectable items.

---

## 3. Input Handling
Input processing is organized into a series of specialized `handle...()` methods called from `update()`.

### `bool handleUIButtons()`
Manages clicks for global UI buttons, such as "load", "save", "mixer", "settings", and "new\_track".

### `bool handlePlaybackControls()`
Toggles playback when the "play" button is clicked or the **Spacebar** is pressed.

### `bool handleKeyboardShortcuts()`
Handles application-wide keyboard shortcuts like `Ctrl+Z` for undo and `Ctrl+Y` for redo.

### `bool handleTrackEvents()`
Monitors and responds to interactions with individual track controls (mute, solo, volume) in both the timeline and mixer views.

### `bool handleToolTips()`
Implements a hover-based tooltip system. When the mouse hovers over a supported button for 1.5 seconds, a tooltip appears.

### `Text Input Handling`
When an input field is active, the `update()` loop captures keyboard events for alphanumeric characters, backspace, and enter/escape. It includes validation for numerical fields like BPM and the auto-save interval.

---

## 4. Core Operations and Helpers

### `void newTrack(const std::string& samplePath)`
**[Changed]** This method no longer prompts for a file but accepts a file path as an argument.
* It adds a new track to the `Engine` and creates an `AudioClip` from the file.
* It then calls `rebuildUI()` to update the interface.

### `void loadComposition(const std::string& path)`
**[Changed]** Loading is now deferred to prevent UI-related race conditions.
* It sets a `pendingLoadPath` variable. The actual loading happens at the end of the `update()` loop.
* It then calls `rebuildUIFromEngine()` to reconstruct the interface.

### `void rebuildUIFromEngine()`
Reconstructs only the track-related UI elements (timeline and mixer) based on the current state of the `Engine`. This is essential for undo/redo and loading operations.

### Dynamic File Browser System
**[New]** The file browser is a dynamic tree view managed by the `FileTree` class.
* **`buildFileTreeUI()`**: Recursively rebuilds the file browser UI from the `fileTree` object.
* **`buildFileTreeUIRecursive()`**: A helper that adds UI elements for each file and directory, assigning click handlers to toggle directories or add audio files as new tracks.

### Timeline Rendering and Interaction
**[New]** The visual representation of audio clips and timeline measures is generated dynamically every frame in `update()`.
* It generates `sf::RectangleShape` objects for clips and measure lines based on the current BPM, zoom, and scroll offset.
* It handles adding clips (left-click) and removing clips (right-click).
* It calculates the playhead's position and automatically scrolls the timeline to follow playback.

---

## 5. Undo/Redo System
The system uses two `std::stack` containers (`undoStack`, `redoStack`) to manage `Engine` states.
* **[Changed]** A new check prevents creating undo states while a user is typing in a text field (`!textInputActive`).
* `undo()` and `redo()` operations call `rebuildUIFromEngine()` to ensure the interface accurately reflects the restored state.

---

## 6. Configuration & Auto-Save
**[New]** The application supports persistent configuration and auto-saving via a `config.json` file.

### `loadConfig()` / `saveConfig()`
* `loadConfig()` is called on startup to read the user's last-used theme, sample rate, auto-save interval, and the path to the last project.
* `saveConfig()` is called on exit to write the current settings back to `config.json`.

### `checkAutoSave()`
* Called continuously in `update()`, this method uses an `sf::Clock` to track time.
* When the time exceeds the configured `autoSaveIntervalSeconds`, it automatically saves the current project.

### Theme Management
The application supports multiple color themes. `applyThemeByName()` sets the global UI colors based on the theme selected in the settings, which is persisted in `config.json`.

---

## 7. Relationships to Other Classes
* **`Engine`**: `Application` acts as the primary controller for the `Engine`.
* **`UILO`**: `Application` uses `UILO` to build and manage the entire UI, now employing advanced components like `ScrollableColumn` and `FreeColumn`.
* **`UIData`**: Holds UI state and shared resources like fonts.
* **JUCE Library**: Used for native file/directory choosers.
* **[New] `FileTree`**: Manages the state of the directory structure for the file browser.
* **[New] `SFML`**: Used directly for window creation (`sf::RenderWindow`), timing (`sf::Clock`), and views (`sf::View`).
* **[New] `nlohmann/json`**: Used for parsing and serializing the `config.json` file.