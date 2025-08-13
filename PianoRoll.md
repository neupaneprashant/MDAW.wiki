# Piano Roll Component

The `PianoRoll` is a sophisticated UI component that provides a classic piano roll interface for MIDI note viewing and editing. It displays a grid with musical notes arranged vertically like a piano keyboard and time progressing horizontally, which is fundamental for composing melodies and harmonies.

## Responsibilities

* Displays a vertical stack of 120 note lanes, corresponding to the full range of MIDI notes.
* Provides a horizontally scrollable grid for each note, representing the project timeline.
* Keeps the horizontal scroll position of all individual note lanes perfectly synchronized.
* Dynamically draws and caches measure and beat grid lines that adjust to the project's tempo and the user's zoom level.
* Manages its own visibility and coordinates with other major UI panels (like the Mixer and Timeline) to prevent visual overlap.

---

## UI Structure and Interaction

* **Main View**: The component consists of a main, vertically scrollable column that contains all 120 note lanes.
* **Note Lane**: Each lane is a horizontal row composed of two parts:
    * A grid area on the left where MIDI note blocks would be placed.
    * A piano key representation on the right, colored black or white to mimic a real keyboard layout.
* **Scrolling**: The user can scroll vertically with the mouse wheel to navigate through the octaves and can click and drag horizontally within any note lane to move forward or backward in time.

---

## Core Implementation

### `void init() override`

This method builds the entire piano roll UI upon initialization. It programmatically creates a `noteRow` for each of the 120 MIDI notes (from C0 to B9) and adds them to the main `ScrollableColumn`, effectively constructing the entire keyboard and grid structure.

### `void update() override`

This method is called every frame and is responsible for managing the component's state and visual updates.

1.  **Visibility Management**: It enforces a "one major panel at a time" UI policy. When the Piano Roll is shown, it automatically hides the `MixerComponent` and `TimelineComponent`.
2.  **Dynamic UI Updates**: It continuously calls two helper methods:
    * **`handleScrollSynchronization()`**: This crucial method ensures that when a user scrolls one note lane horizontally, all other note lanes scroll by the exact same amount, maintaining the integrity and alignment of the time grid.
    * **`handleMeasureLines()`**: This method handles the drawing of the vertical grid lines for measures and beats. To optimize performance, it uses a caching system (`getCachedMeasureLines`). The lines are only recalculated and redrawn if the user's zoom level or scroll position has changed; otherwise, a cached version is used.

### `handleEvents() override`

This function is part of the component's interface, but in its current form, it is empty. The class defines a map (`noteKeys`) for translating computer keyboard presses to musical notes (e.g., the 'A' key to 'C4'), suggesting a "virtual MIDI keyboard" feature, but the logic to handle these events is not yet implemented.

---

## Plugin Integration

The `GET_INTERFACE` and `DECLARE_PLUGIN` macros identify the `PianoRoll` class as a standard MULO plugin, allowing it to be discovered and loaded dynamically by the main application at runtime.