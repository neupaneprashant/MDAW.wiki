# Mixer Component

The `MixerComponent` provides a classic mixing console interface within the application. It features a dedicated channel strip for the **Master** track and a horizontally scrollable view of channel strips for every other track in the current project, allowing for comprehensive control over the mix.

## Responsibilities

* Displays a channel strip for each track, showing its name, volume fader, pan control, and mute/solo buttons.
* Provides a dedicated, always-visible channel strip for the Master track.
* Allows for real-time, interactive control of each track's volume, pan, mute, and solo status.
* Automatically adds or removes channel strips as tracks are created or deleted in the project.
* Ensures its controls are always synchronized with the state of the audio `Engine`, reflecting any changes made elsewhere in the application.

---

## UI and Interaction

* **Layout**: The mixer consists of a fixed Master channel strip on one side and a horizontally scrollable area containing the channel strips for all other tracks.
* **Channel Strip Controls**: Each track is represented by a vertical channel strip containing:
    * **Volume Fader**: A vertical slider that controls the track's volume level.
    * **Pan Control**: A horizontal slider that adjusts the track's stereo position from left to right.
    * **Solo/Mute Buttons**: Toggle buttons that change color to indicate their active state.

---

## Core Implementation and Synchronization

The `MixerComponent` uses a two-way data binding approach to keep its UI perfectly in sync with the audio `Engine`.

### `void init() override`

This method builds the initial mixer layout when the component is first loaded. It creates the master track's channel strip and the main scrollable container, then calls `rebuildUIFromEngine()` to populate the channel strips for all existing tracks.

### `update()` and `handleEvents()`

These methods work together to manage the component's state and user interactions.

* **`update()`**: This function runs every frame and checks if the number of tracks in the engine has changed. If so, it flags the UI for a rebuild. It also contains logic to automatically hide other major UI panels (like the Timeline) when the mixer is shown, preventing visual overlap.
* **`handleEvents()` (UI to Engine)**: This method handles user input. When a user moves a slider or clicks a mute/solo button, this function communicates that change back to the corresponding `Track` object in the audio `Engine`, updating the project's state.

### `void syncSlidersToEngine()` (Engine to UI)

This function handles the reverse data flow. It updates the visual position of all sliders and the color of all buttons on the screen to match the current values stored in the `Engine`. This is crucial for ensuring the mixer accurately reflects the project's state when it is first opened or after a new project is loaded.

### `void rebuildUIFromEngine()`

This is the main dynamic UI construction function. Whenever tracks are added or removed, this function is called to clear the existing channel strips and rebuild them from scratch by iterating through the `Engine`'s current track list. This ensures the mixer view is always an accurate representation of the project.

---

## Plugin Integration

The `GET_INTERFACE` and `DECLARE_PLUGIN` macros identify this component as a standard MULO plugin, allowing it to be discovered and loaded dynamically by the main application at runtime.