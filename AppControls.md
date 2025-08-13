# AppControls Component

The `AppControls` class is a core UI component that renders the main application control bar, typically displayed at the top of the window. It provides essential, top-level buttons for project management, playback control, and toggling the visibility of other major UI panels. This component acts as a plugin, dynamically loaded by the `Application`.

## Responsibilities

* Displays a horizontal bar of primary control buttons.
* Provides buttons for loading, saving, and exporting projects.
* Offers a dynamic play/pause button that reflects the current playback state.
* Includes toggle buttons for the metronome, Mixer, Piano Roll, and Settings panels.
* Delegates all actions to the main `Application` instance, acting as a pure UI and event-handling layer.

---

## Component Lifecycle

### `void init() override`

This method builds the entire UI for the control bar when the component is first initialized.

* **Implementation Details:**
    1.  A main `row` container is created to serve as the horizontal layout for the bar.
    2.  Individual `Button` objects are instantiated for each function (Load, Save, Play, Mixer, etc.).
    3.  Each button is configured with a lambda function for its `onLClick` event. These lambdas call the appropriate methods on the main `app` object (e.g., `app->selectFile()`, `app->play()`, `app->setMetronomeEnabled()`).
    4.  The buttons and several `spacer` elements are added to the `row` to create the final, organized layout.

### `bool handleEvents() override`

This method is called on every frame and is responsible for handling state changes that need to be visually reflected in the UI.

* **Implementation Details:**
    * It continuously checks if the engine's playback state (`app->isPlaying()`) has changed since the last frame.
    * If the state has changed, the method updates the text of the `playButton` to either "play" or "pause" to accurately reflect the current transport state, then requests a UI update.

### `void update() override`

This method is implemented but remains empty, as this component's logic is fully handled by the `init` and `handleEvents` methods and does not require other continuous, per-frame updates.

---

## Key Controls

* **Load/Save/Export**: Provide standard file I/O. `Save` prompts the user to select a directory and saves the project as a `.mpf` file. `Export` renders the master track to a `.wav` file.
* **Play/Pause**: A single button that toggles the engine's playback state and updates its own label accordingly.
* **Metronome (mn)**: Toggles the engine's built-in metronome.
* **Piano Roll (|||), Mixer, Settings, Store**: These buttons toggle the visibility of their corresponding UI components by finding them via `app->getComponent()` and calling their `show()` or `hide()` methods.

---

## Plugin Integration

This component is compiled as a standard MULO plugin, evidenced by the `GET_INTERFACE` and `DECLARE_PLUGIN(AppControls)` macros. This design allows it to be loaded dynamically by the main application at runtime.