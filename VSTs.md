# VSTPluginManager Class

The `VSTPluginManager` is a header-only, singleton utility class designed to handle the platform-specific logic of finding and validating VST plugin files. It abstracts away the differences between Windows, macOS, and Linux, providing a consistent interface for discovering where plugins are located on a user's system. It finds plugins but does not load them.

## Responsibilities

* Provides a single, global access point for its utilities (Singleton pattern).
* Identifies a list of standard, default VST search paths for the current operating system.
* Scans specified directories to find all valid plugin files within them.
* Validates individual file paths based on platform-specific extensions (e.g., `.dll`, `.vst3`, `.so`) and file types (e.g., file-based vs. bundle-based plugins).

---

## Singleton Access

### `static VSTPluginManager& getInstance()`

* This is the static method used to get the single, shared instance of the manager, allowing any part of the application to access its utilities.

---

## Core Methods

### `std::vector<std::string> getDefaultVSTSearchPaths() const`

* Returns a list of common, hardcoded VST search paths that are standard for the current operating system.
* **Implementation Details:**
    * On **Windows**, it includes paths like `C:\Program Files\Common Files\VST3`.
    * On **macOS**, it includes paths like `/Library/Audio/Plug-Ins/VST3`.
    * On **Linux**, it includes paths like `/usr/lib/vst3` and `~/.vst3`.
* **Returns:** A `std::vector<std::string>` containing the absolute paths to default plugin locations that exist on the user's system.

### `bool isValidVSTFile(const std::string& filepath) const`

* Checks if a given file path points to what is likely a valid plugin file.
* **Implementation Details:**
    * This function checks the file's extension against a list of valid extensions for the current OS (e.g., `.vst3` and `.dll` on Windows).
    * It also correctly identifies directory-based formats, such as `.vst` and `.vst3` bundles on macOS, as valid.
* **Returns:** `true` if the file path is a valid plugin format, `false` otherwise.

### `std::vector<VSTInfo> scanDirectory(...) const`

* Scans a given directory, recursively by default, and finds all valid VST plugins within it.
* **Parameters:**
    * `directory`: The absolute path to the directory to scan.
    * `recursive`: If `true`, it will scan all subdirectories as well.
* **Returns:** A `std::vector` of `VSTInfo` structs, where each struct contains the path and name of a discovered plugin.

---
---

# VSTEditorWindow Class

The `VSTEditorWindow` is a specialized window class that inherits from `juce::DocumentWindow`. Its sole purpose is to act as a top-level container that hosts the graphical user interface (GUI) of a loaded audio plugin.

## Responsibilities

* Provides a native OS window frame (with title bar, close/minimize buttons, etc.) for a plugin's editor.
* Manages the lifecycle of the plugin's editor component.
* Implements custom behavior for the close button, allowing the window to be hidden rather than destroyed.

---

## Key Methods

### `VSTEditorWindow(...)` (Constructor)

* This constructor creates the window that will host the plugin's editor.
* **Parameters:**
    * `name`: The title to be displayed in the window's title bar.
    * `processor`: A pointer to the `juce::AudioProcessor` (the plugin) whose editor will be displayed.
    * `onClose`: An optional C++ `std::function` that will be executed when the user clicks the window's close button.

### `void closeButtonPressed() override`

* This is an overridden method from the `juce::DocumentWindow` base class that is called automatically when the user clicks the close button.
* **Implementation Details:**
    * Instead of destroying the window (which is the default behavior), this implementation calls the `closeCallback` function that was passed into the constructor.
    * This pattern is used to simply **hide** the window (`setVisible(false)`), allowing it to be quickly and efficiently re-shown later without the overhead of recreating the entire plugin editor.

### `void forceRefresh()`

* A utility method to manually trigger a repaint of the window and its contents. This can be useful for forcing an update on plugin editors that do not automatically redraw themselves when their parameters change.