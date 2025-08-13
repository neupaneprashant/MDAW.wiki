# Timeline Component

The `TimelineComponent` is the primary arrangement and sequencing view of the application, analogous to the main editor window in a traditional DAW. It provides a visual representation of all tracks, the audio clips they contain, and the current playback position, all laid out against a musical time grid.

## Responsibilities

* Displays a dedicated row for each track in the project, plus a distinct master track section.
* Renders all `AudioClip`s on their respective tracks, with their position and length scaled according to the project's tempo, current scroll position, and zoom level.
* Draws cached audio waveforms inside each clip rectangle for visual reference.
* Displays a dynamic time grid with measure and beat lines that adapt to tempo and zoom.
* Shows a playhead that moves in real-time and automatically scrolls the view during playback to stay in frame.
* Provides UI controls on each track's "header" for mute, solo, and volume.
* Handles user interactions for selecting, placing, and removing audio clips on the timeline.

---

## UI Structure

* **Layout**: The component consists of a vertically scrollable column containing all the individual track rows, with a fixed master track row displayed at the bottom.
* **Track Row**: Each track's UI is split into two main parts:
    * **Track Header (Right)**: A fixed-width panel showing the track's name, Mute ('M') and Solo ('S') buttons, a remove track button, and a vertical volume fader. Clicking anywhere in this area selects the track.
    * **Timeline Grid (Left)**: A horizontally scrollable area where the audio clips, waveforms, and time grid are dynamically drawn. This is the main interactive area for arranging clips.

---

## Core Features & Implementation

### Dynamic UI and Custom Drawing

The content of the timeline grid (clips, waveforms, grid lines, and the playhead) is not composed of standard UI widgets. Instead, it is dynamically drawn on every frame using the UILO library's `setCustomGeometry` feature. The `handleCustomUIElements()` method is the main loop that orchestrates this custom drawing for all visible tracks, ensuring a highly responsive and fluid user experience.

### Waveform Caching

To ensure high performance, the component uses a critical waveform caching system. When a waveform needs to be drawn for a clip:

1.  It first checks a global cache to see if the waveform data for that audio file has already been generated.
2.  If the data is not in the cache, it analyzes the audio file **once** to generate a simplified set of peak amplitude values.
3.  This peak data is then stored in the cache.
4.  All subsequent requests to draw the waveform for that clip use the fast, readily available cached data.

This prevents the application from slowly re-reading audio files from the disk on every frame.

### Zoom and Auto-Scroll

* **Zoom**: Users can zoom the horizontal time axis using `Ctrl` + `+/-` or `Ctrl` + `Mouse Wheel`. The zoom is intelligently centered on the mouse cursor's position, allowing for precise navigation.
* **Auto-Scroll**: During playback, the timeline view will automatically pan horizontally to keep the moving playhead centered and visible.

### Clip Interaction

The timeline grid provides several intuitive controls for clip manipulation:

* **Selection**: Left-clicking a clip selects it, highlighting it with an outline. The playhead will snap to the start of the selected clip when playback is stopped.
* **Placement**: Holding `Ctrl` while Left-clicking on an empty area adds the track's "reference clip" to the timeline, automatically snapping it to the nearest grid line.
* **Deletion**: Pressing the `Backspace` key deletes the currently selected clip. Holding `Ctrl` while Right-clicking on a clip will also remove it.

---

## Plugin Integration

The `GET_INTERFACE` and `DECLARE_PLUGIN` macros identify the `TimelineComponent` as a standard MULO plugin, allowing the main application to load it dynamically at runtime.