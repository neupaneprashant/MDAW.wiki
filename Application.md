# Application Class

The `Application` class serves as the main entry point and central controller for the entire digital audio workstation. It inherits from `juce::JUCEApplication` to integrate with the JUCE framework's lifecycle but manages its own main loop, windowing (via SFML), UI (via UILO), and event handling. It is responsible for orchestrating interactions between the user interface and the backend `Engine`.

## Responsibilities

* Manages the main application lifecycle (`initialise`, `shutdown`).
* Creates and manages the application window and its properties using SFML.
* Initializes and runs the primary UI loop via the **`UILO`** library.
* Handles all user input, including mouse, keyboard, and component drag-and-drop.
* Provides a bridge for the UI to safely interact with the `Engine`.
* Manages a dynamic plugin system for loading and unloading custom UI components (**`MULOComponent`**).
* Handles the saving and loading of the UI layout configuration.
* Processes deferred, thread-sensitive operations (like loading VST plugins) in the main update loop.

---

## JUCE Application Interface

These methods are overrides from the `juce::JUCEApplication` base class, forming the integration point with the JUCE framework.

### `const juce::String getApplicationName() override`

* Provides the official name of the application.
* **Returns:** The string "MDAW".

### `const juce::String getApplicationVersion() override`

* Provides the current version of the application.
* **Returns:** The version string "1.0.0".

### `bool moreThanOneInstanceAllowed() override`

* Determines if multiple instances of the application can run simultaneously.
* **Returns:** `true`, allowing for multiple instances.

### `void initialise(const juce::String& commandLine) override`

* This is the primary setup function called once at application startup.
* **Parameters:**
    * `commandLine`: A `juce::String` containing any command-line arguments passed to the application.
* **Implementation Details:**
    * Determines and stores the executable's directory path.
    * Loads the user's configuration (`uiState`) from a settings file.
    * Configures the `Engine` with paths and the saved sample rate.
    * Calls `createWindow()` to set up the main SFML window.
    * Applies the user-selected theme and initializes UI resources (e.g., fonts).
    * Initializes the base UI layout (`initUI`).
    * Creates a default "untitled" composition in the `Engine`.
    * Dynamically loads all UI components, including external plugins (`loadComponents`).
    * Restores the saved UI component layout from `layout.json` (`loadLayoutConfig`).

### `void shutdown() override`

* This method is called just before the application exits.
* **Implementation Details:**
    * Calls `unloadAllPlugins()` to ensure all dynamically loaded libraries are properly closed and their resources are released.
    * Pauses briefly to allow for any asynchronous cleanup to complete.

---

## Constructors & Destructor

### `Application::Application()`

* The default constructor for the `Application` class. It performs no significant operations.

### `Application::~Application()`

* The destructor for the `Application` class. It performs no significant operations, as resource cleanup is handled in `shutdown()` and by smart pointers.

---

## Core Application Loop

These methods constitute the main run loop of the application, which is executed continuously.

### `void update()`

* The main logic update function, called once per frame.
* **Implementation Details:**
    * Checks if the UI is still running; if not, it returns.
    * Calls `handleEvents()` to process all pending user inputs and queued operations.
    * Checks for specific key combinations, like `Ctrl+Shift+R` to trigger a UI rebuild.
    * Updates all active `MULOComponent` instances.
    * Forces the `UILO` system to update its state.

### `void render()`

* Handles all drawing operations for the application.
* **Implementation Details:**
    * Checks `ui->windowShouldUpdate()` to see if a redraw is necessary, conserving resources.
    * Clears the window to a black background.
    * Instructs the `UILO` instance to render the entire UI hierarchy.
    * Draws the `dragOverlay` on top if a component drag is in progress.
    * Displays the final rendered frame to the window.

### `inline bool isRunning() const`

* Checks whether the main application loop should continue running.
* **Returns:** `true` if the application is running, `false` otherwise.

---

## Component & UI Management

Functions for managing UI components, layout, and appearance.

### `inline MULOComponent* getComponent(const std::string& componentName)`

* Retrieves a pointer to a specific `MULOComponent` by its registered name.
* **Parameters:**
    * `componentName`: The name of the component to retrieve.
* **Returns:** A raw pointer to the `MULOComponent`, or `nullptr` if not found.

### `void saveLayoutConfig()`

* Saves the current layout of all `MULOComponent` instances to a file.
* **Implementation Details:**
    * Serializes the parent container, alignment, and relative positioning of each component into a JSON object.
    * Writes the JSON data to `layout.json` in the application's executable directory.

### `inline void requestUIRebuild()`

* Flags the application to perform a full UI rebuild on the next update cycle. This is a non-blocking request.

### `inline void requestFullscreenToggle()`

* Flags the application to toggle fullscreen mode on the next update cycle.

---

## File & Window Operations

Functions for interacting with the file system and managing the application window.

### `std::string selectDirectory()`

* Opens a native OS dialog for the user to select a directory.
* **Implementation Details:**
    * Uses the `tinyfiledialogs` library to display the folder selection dialog.
* **Returns:** The full path of the selected directory as a `std::string`, or an empty string if canceled.

### `std::string selectFile(std::initializer_list<std::string> filters)`

* Opens a native OS dialog for the user to select a file.
* **Parameters:**
    * `filters`: An initializer list of strings representing file patterns (e.g., `{"*.wav", "*.mp3"}`).
* **Implementation Details:**
    * Uses the `tinyfiledialogs` library to display the file opening dialog.
* **Returns:** The full path of the selected file as a `std::string`, or an empty string if canceled.

### `inline const sf::RenderWindow& getWindow() const`

* Provides read-only access to the main application window.
* **Returns:** A constant reference to the underlying `sf::RenderWindow` object.

---

## Engine Interface

This collection of inline functions provides a clean and direct API for the UI and other components to interact with the `Engine`. They are primarily passthrough calls to the corresponding `Engine` methods.

### Track Management

* `inline Track* getMasterTrack()`
* `inline Track* getTrack(const std::string& name)`
* `inline std::vector<std::unique_ptr<Track>>& getAllTracks()`
* `inline void addTrack(const std::string& name, const std::string& samplePath)`
* `inline void removeTrack(const std::string& name)`
* `inline void setMetronomeEnabled(bool enabled)`
* `inline bool isMetronomeEnabled() const`

### VST Effect Management

### `inline void addEffect(const std::string& filePath)`

* Queues a VST plugin to be loaded and added to the currently selected track. The operation is deferred to the main `update` loop to ensure thread safety.

### `inline void requestOpenEffectWindow(size_t effectIndex)`

* Queues a request to open the editor window of an effect on the selected track. The operation is deferred to the main loop.

### `inline void deferEffectLoading(...)`

* Adds a VST effect to a deferred loading queue, typically used when restoring a project from a save file. This allows the application to load effects incrementally without freezing the UI.

### Playback & Transport Control

* `inline void play()`
* `inline void pause()`
* `inline void setPosition(double seconds)`
* `inline bool isPlaying() const`
* `inline void setBpm(float bpm)`
* `inline float getBpm() const`
* `inline double getPosition() const`
* `inline std::pair<int, int> getTimeSignature()`

### Composition Management

* `inline void loadComposition(const std::string& path)`
* `inline std::string getCurrentCompositionName() const`
* `inline void saveState()`
* `inline void saveToFile(const std::string& path) const`

---

## Private Methods

These are the internal helper functions that implement the core logic of the `Application` class.

### `void handleEvents()`

* The central event processing hub, called every frame from `update()`.
* **Implementation Details:**
    * Iterates through all `MULOComponent` instances, allowing each to handle events first.
    * Checks for pending actions like UI rebuilds or fullscreen toggles and executes them.
    * Processes queued VST operations (adding an effect, opening an effect window) in a thread-safe manner.
    * Processes one `DeferredEffect` from the queue per frame, gradually loading plugins from a saved project.
    * Handles pending track removals.
    * Calls `handleDragAndDrop()` to manage UI component rearrangement.

### `void handleDragAndDrop()`

* Implements the logic for reordering `MULOComponent` instances within the UI.
* **Implementation Details:**
    * Detects when the user is holding the `Alt` key and dragging the mouse.
    * Identifies the component being dragged and the component being dropped on.
    * If the drag-and-drop is valid (within the same parent container), it swaps the elements' positions and alignments in the layout.
    * Draws a visual overlay (`dragOverlay`) to give the user feedback.

### `void scanAndLoadPlugins()`

* Scans the `./extensions` directory for dynamic libraries (`.dll`, `.so`, `.dylib`).
* **Implementation Details:**
    * For each valid library found, it calls `loadPlugin()` to attempt to load it as a `MULOComponent`.

### `bool loadPlugin(const std::string& path)`

* Dynamically loads a shared library from the given path and integrates it as a component.
* **Implementation Details:**
    * Uses platform-specific functions (`LoadLibrary` on Windows, `dlopen` on macOS/Linux) to load the library.
    * Looks for an exported function named `getPluginInterface`.
    * If found, it retrieves the plugin's `PluginVTable` (a struct of function pointers), creates a `PluginComponentWrapper` around it, and adds it to the `muloComponents` map.

### `void unloadAllPlugins()`

* Safely unloads all currently loaded plugins.
* **Implementation Details:**
    * Iterates through all loaded plugins and calls `unloadPlugin()` for each one.
    * Clears all UI element caches to prevent dangling pointers.

### `void rebuildUI()`

* Performs a complete teardown and re-initialization of the user interface.
* **Implementation Details:**
    * Unloads all plugins and clears all component maps.
    * Re-applies the current theme.
    * Calls `cleanup()` to reset UI state.
    * Calls `initUI()` and `loadComponents()` to rebuild the interface from scratch.

#### `template<typename T> void writeConfig(const std::string& key, const T& value);`

* **Description:** Writes a key-value pair to the application's configuration. The value is stored in a JSON object, and the configuration file is immediately saved to disk. This is a templated function, allowing it to handle various data types such as `int`, `double`, `bool`, and `std::string` automatically.
* **Parameters:**
    * `key`: A `std::string` representing the unique key for the configuration setting.
    * `value`: The value of type `T` to be written.

---

#### `template<typename T> T readConfig(const std::string& key, const T& defaultValue = T{}) const;`

* **Description:** Reads a value from the application's configuration based on a given key. The function returns the stored value if the key exists and the value can be successfully cast to the specified type `T`. If the key does not exist or the value cannot be read, it returns a default value. This is a templated function that works with a variety of data types.
* **Parameters:**
    * `key`: A `std::string` representing the unique key for the configuration setting.
    * `defaultValue`: An optional parameter of type `T` to return if the key is not found or the value cannot be read. It defaults to a value-initialized `T` (e.g., `0` for numbers, `false` for booleans, `""` for strings).
* **Returns:** The stored value if found, otherwise `defaultValue`.
* **Exceptions:** Catches any exceptions that occur during type conversion to ensure safe operation.

---

## Private Members

Internal variables used by the `Application` class to maintain its state.

* `Engine engine;`
    * The instance of the audio engine, which handles all audio processing.
* `sf::RenderWindow window;`
    * The main application window, managed by the SFML library.
* `std::unordered_map<std::string, std::unique_ptr<MULOComponent>> muloComponents;`
    * The central container for all active UI components, mapping a unique string name to a component instance.
* `struct LoadedPlugin { ... };`
    * A structure containing information about a dynamically loaded plugin, including its library handle, path, and `PluginVTable`.
* `std::unordered_map<std::string, LoadedPlugin> loadedPlugins;`
    * A map storing the state of all successfully loaded plugins.
* `struct DeferredEffect { ... };`
    * A structure used to queue the loading of VST effects and their parameters, typically when restoring a project.
* `std::vector<DeferredEffect> deferredEffects;`
    * The queue of effects to be loaded incrementally by `handleEvents`.
* `bool running;`
    * A flag that controls the main application loop.
* `bool pendingUIRebuild;`
    * A flag indicating that a full UI rebuild has been requested.
* `sf::RectangleShape dragOverlay;`
    * An SFML shape used to provide visual feedback during drag-and-drop operations.