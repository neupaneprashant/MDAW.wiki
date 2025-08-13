# Settings Component

The `SettingsComponent` is a self-contained module that provides a pop-up modal window for configuring global application settings. It operates in its own independent window, allowing users to change core audio and user interface settings that affect the entire application.

## Responsibilities

* Provide a settings window that appears over the main application interface.
* Allow the user to change the audio engine's sample rate.
* Allow the user to select a new UI theme from a list of available presets.
* Provide a button to save the current layout of all UI components to a configuration file.
* Apply selected changes, which may trigger significant application-wide updates like reconfiguring the audio device or forcing a full UI rebuild.

---

## Window & UI Lifecycle

### `void show() override`

This method creates and displays the settings window. It is designed to act as a **modal dialog**:

* It creates its own borderless `sf::RenderWindow`.
* It centers itself over the main application window.
* It blocks user input to the main application's UI while it is open, ensuring the user interacts only with the settings panel.

### `void hide() override`

This method closes the settings window and restores user input to the main application.

### `void update() override`

This method is called every frame and is responsible for managing the window's visibility by checking the `app->uiState.settingsShown` flag. If the flag is true and the window isn't open, it calls `show()`. If the flag is false and the window is open, it calls `hide()`.

---

## Settings Implementation

### `Container* buildLayout()`

This function constructs the entire UI for the settings panel when the window is first opened. It uses UILO elements to create:

* A **Sample Rate** dropdown menu, populated with standard audio sample rates (e.g., 44100, 48000).
* A **UI Theme** dropdown menu, populated with the names of all available themes.
* A **Save UI Layout** button.
* **Close** and **Apply** buttons in the footer.

### `void applySettings()`

This is the core logic function called when the user clicks the "Apply" button. It reads the selected values from the UI controls and enacts the changes.

* **Implementation Details**:
    * **Sample Rate**: If the selected sample rate is different from the current one, it calls `app->setSampleRate()`, which reconfigures the audio engine and device.
    * **UI Theme**: If the selected theme is different, it updates the theme name in the application's `UIState` and then calls `app->requestUIRebuild()`. This triggers a complete reload of the entire application's UI to apply the new color scheme.
    * **Save UI Layout**: The "Save" button in the layout directly calls `app->saveLayoutConfig()` to immediately save the current positions of all UI components.

---

## Plugin Integration

The `GET_INTERFACE` and `DECLARE_PLUGIN` macros identify this component as a standard MULO plugin, allowing it to be loaded dynamically by the main application at runtime.