# KBShortcuts Component

The `KBShortcuts` class is a non-visual, or "headless," component that runs in the background. Its sole purpose is to listen for global keyboard shortcuts and trigger corresponding actions in the main `Application`, such as controlling playback or toggling fullscreen mode.

## Responsibilities

* Listen for global keyboard events on every frame.
* Implement keyboard shortcuts for common application-wide actions.
* Operate without having any visible UI elements.

---

## Core Implementation

### `bool handleEvents() override`

This is the central and only active method in the class. It is called on every frame by the main application loop to check for keyboard input.

* **Implementation Details**: The method uses `static` boolean flags to detect single key-press events (i.e., the moment a key transitions from not pressed to pressed). This common technique prevents an action from firing repeatedly while a key is held down, ensuring that pressing the spacebar once only toggles playback once.

### `init()`, `update()`, and `getLayout()`

These standard `MULOComponent` methods are implemented minimally:

* **`init()`** simply marks the component as initialized.
* **`update()`** is empty, as no continuous logic is needed.
* **`getLayout()`** returns `nullptr`, as this component has no visual layout.

---

## Implemented Shortcuts

* **`Spacebar`**: Toggles the play/pause state of the audio engine.
* **`F11`**: Requests that the application toggle between windowed and fullscreen mode.

---

## Plugin Integration

`KBShortcuts` is implemented as a standard MULO plugin, using the `GET_INTERFACE` and `DECLARE_PLUGIN` macros. This allows it to be loaded dynamically by the `Application` to provide its background event-handling functionality.