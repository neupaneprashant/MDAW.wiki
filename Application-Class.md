# Application Class Documentation

The `Application` class serves as the central orchestrator for the MULO digital audio workstation (DAW) application. It manages the user interface, interacts with the audio engine, handles user input, and maintains the application's state, including undo/redo functionality.

---

## 1. Core Functionality

### `Application()` Constructor

Initializes the application. This involves:

* Creating a new "untitled" composition in the `Engine`.
* Adding a default "Master" track to the `Engine`.
* Loading necessary UI resources (e.g., fonts).
* Constructing the various persistent UI elements like the top bar, file browser, timeline, mixer, and FX rack.
* Setting up the `UILO` (User Interface Layout Object) with two main pages: "timeline" (default view) and "mixer".
* Loading a default "empty_project.mpf" composition.
* Initializes the undo stack with the current engine state.

### `~Application()` Destructor

Cleans up resources by deleting the `UILO` instance.

### `void update()`

This method is called repeatedly to update the application's state. It performs the following actions:

* Checks if the UI window is still running.
* **Handles UI Button Clicks:**
    * **"select_directory"**: Opens a directory chooser to allow the user to select a new directory for the file browser.
    * **"mixer"**: Toggles between the "timeline" and "mixer" UI pages.
    * **"new_track"**: Initiates the process of adding a new track (prompts for an audio file).
    * **"save"**: Saves the current composition state to a `.mpf` file in a selected directory.
    * **"load"**: Loads a composition from a selected `.mpf` file.
    * **"play"**: Toggles audio playback (starts playing if paused, pauses and resets position if playing).
* **Handles Track-Specific Events:** Calls `handleTrackEvents()` to manage individual track mute states and volume adjustments via UI sliders.
* **Undo/Redo Logic:**
    * If the `Engine`'s state has changed since the last update, the current state is pushed onto the `undoStack`.
    * Detects `Ctrl+Z` (undo) and `Ctrl+Y` (redo) key presses and calls the respective `undo()` and `redo()` methods.
* Updates the `UILO` to refresh the UI.

### `void render()`

This method is responsible for drawing the user interface to the screen. It simply calls the `render()` method of the `UILO` instance.

### `bool isRunning() const`

Returns a boolean indicating whether the application's UI window is currently open and running.

---

## 2. UI Structure and Components

The `Application` class uses the `UILO` library to construct and manage its graphical user interface. The UI is composed of various nested `Row` and `Column` elements, along with interactive components like `Button`s, `Slider`s, and `Text` labels.

The application primarily uses two UI "pages": "timeline" and "mixer", which can be switched between.

### Private UI Element Pointers

These pointers hold references to the root `UILO` elements for different parts of the application's interface, allowing them to be dynamically updated.

* `topRowElement`: The top bar containing global controls (load, save, play, mixer toggle, new track).
* `fileBrowserElement`: The left-hand panel for directory and file selection.
* `masterTrackElement`: The UI representation of the Master track in the timeline view.
* `timelineElement`: The main area displaying individual tracks and their clips.
* `mixerElement`: The main area displaying mixer controls for all tracks.
* `masterMixerTrackElement`: The UI representation of the Master track in the mixer view.
* `browserAndTimelineElement`: Combines the file browser and timeline views.
* `browserAndMixerElement`: Combines the file browser and mixer views.
* `fxRackElement`: An empty placeholder for future FX rack functionality.

### Private UI Component Definitions (Methods returning UI elements)

These methods encapsulate the creation of specific reusable UI sections.

* `Row* topRow()`: Defines the layout and content of the application's top control bar.
* `Row* browserAndTimeline()`: Defines the layout for the file browser alongside the timeline view.
* `Row* browserAndMixer()`: Defines the layout for the file browser alongside the mixer view.
* `Row* masterTrack()`: Creates the UI element for the master track in the timeline view, including mute button and volume slider.
* `Column* fileBrowser()`: Defines the file browser panel with a "Select Directory" button.
* `Column* timeline()`: Represents the main timeline area where individual track elements are added.
* `Row* fxRack()`: Placeholder for the FX rack UI.
* `Row* track(const std::string& trackName, Align alignment, float volume, float pan)`: Generates a UI element for an individual audio track, including its name, mute button, and volume slider.
* `Row* mixer()`: Represents the main mixer area where individual mixer track elements are added.
* `Column* mixerTrack(const std::string& trackName, Align alignment, float volume, float pan)`: Generates a UI element for an individual track's mixer strip, including its name and a vertical volume slider.

---

## 3. UI Helpers

These private methods assist in managing UI-related tasks and interactions with the underlying `Engine`.

### `std::string selectDirectory()`

Opens a platform-native directory chooser dialog and returns the selected directory path as a string.

### `std::string selectFile(std::initializer_list<std::string> filters)`

Opens a platform-native file chooser dialog. It accepts an initializer list of file filters (e.g., `{"*.wav", "*.mp3"}`) to limit the selectable file types. Returns the path of the selected file.

### `void newTrack()`

Adds a new track to the composition.

* Prompts the user to select an audio file (WAV, MP3, FLAC).
* If a file is selected, a new track is added to the `Engine` with the file's name and an `AudioClip` is added to it. The clip's length is accurately determined using `juce::AudioFormatReader`.
* If no file is selected, a new empty track is added with a default name (e.g., "Track_1").
* Updates the `uiState.trackCount`.
* Dynamically adds the new track's UI elements to both the `timelineElement` and `mixerElement`.

### `void loadComposition(const std::string& path)`

Loads a saved composition from a specified `.mpf` file.

* Resets the `uiState`.
* Clears existing track UI elements from the `timelineElement` and `mixerElement`.
* Loads the composition into the `Engine`.
* Re-adds the Master track UI elements.
* Iterates through all tracks loaded into the `Engine`:
    * Updates the `uiState` with track properties (name, volume, pan, clips).
    * Dynamically creates and adds UI elements for each track to the `timelineElement` and `mixerElement`.
    * Synchronizes slider values with the loaded track volumes.
* Pushes the new engine state onto the `undoStack`.

### `void initUIResources()`

Loads necessary UI resources, specifically the font file (`DejaVuSans.ttf`). It first tries to locate the font in the current working directory, then relative to the executable.

### `void rebuildUIFromEngine()`

Reconstructs the UI based on the current state of the `Engine`. This is crucial for undo/redo operations or when the engine's state changes independently of direct UI interaction. It clears existing track UI, re-adds the master track, and then adds UI elements for all other tracks currently in the engine, synchronizing their volume sliders.

### `void handleTrackEvents()`

Monitors and responds to user interactions with individual track controls.

* **Master Track:**
    * Checks if the "mute_Master" button is clicked and toggles the master track's mute state in the `Engine`, updating the button's color accordingly.
    * Checks if the "Master_volume_slider" or "Master_mixer_volume_slider" has changed and updates the master track's volume in the `Engine`, synchronizing both sliders.
* **Individual Tracks:**
    * Iterates through all tracks in the `Engine`.
    * For each track, it checks for clicks on its mute button (`"mute_" + track->getName()`) and toggles its mute state, updating the button's color.
    * Checks if the track's timeline volume slider (`track->getName() + "_volume_slider"`) or mixer volume slider (`track->getName() + "_mixer_volume_slider"`) has changed and updates the track's volume in the `Engine`, synchronizing both sliders.

---

## 4. Undo/Redo System

The `Application` class implements a basic undo/redo system using two `std::stack` containers. This allows users to revert or re-apply changes to the composition.

* `std::stack<std::string> undoStack`: Stores previous states of the `Engine` as serialized strings.
* `std::stack<std::string> redoStack`: Stores states that have been undone, allowing them to be re-applied.

### `void undo()`

Reverts the application to a previous state.

* If there's more than one state in the `undoStack` (meaning there's a previous state to revert to):
    * The current state is moved from `undoStack` to `redoStack`.
    * The previous state is retrieved from `undoStack`.
    * The `Engine` is loaded with this previous state.
    * The UI is rebuilt to reflect the old state using `rebuildUIFromEngine()`.
* If nothing to undo, a message is printed to the console.

### `void redo()`

Re-applies a previously undone state.

* If the `redoStack` is not empty:
    * The state to re-apply is retrieved from `redoStack`.
    * The `Engine` is loaded with this state.
    * The UI is rebuilt using `rebuildUIFromEngine()`.
    * The re-applied state is pushed back onto the `undoStack`.
* If nothing to redo, a message is printed to the console.

---

## 5. Relationships to Other Classes

* **`Engine`**: The `Application` class holds an instance of the `Engine` and is responsible for calling its methods (e.g., `newComposition`, `addTrack`, `play`, `pause`, `saveState`, `loadState`, `getStateString`, `getAllTracks`, `getMasterTrack`, `getTrack`). The `Application` acts as the bridge between the user interface and the core audio processing logic.
* **`UILO`**: The `Application` manages the `UILO` instance, which is the framework for building and rendering the graphical user interface. It creates and updates UI elements using `UILO`'s API.
* **`UIData`**: Although not directly instantiated in `Application.cpp`, the `UIData.hpp` header suggests that `UIState` and `UIResources` (used within `Application`) are defined there. These structures likely hold data relevant to the UI's current state (e.g., file browser directory, track counts) and shared resources (e.g., font paths). `Application` populates and uses this data to drive the UI.
* **JUCE Library**: The `Application` utilizes JUCE's `juce::FileChooser` for file and directory selection, demonstrating integration with external libraries for system-level dialogs.