# AudioClip Struct

The `AudioClip` is a fundamental data structure that represents a single, self-contained piece of audio on a track's timeline. It does not hold the raw audio samples itself; instead, it acts as a reference to a specific segment of an external audio file, defining its position, duration, and volume within the project.

## Responsibilities

* Links to a source audio file on disk.
* Defines the clip's start time on the project timeline.
* Specifies an offset for where playback should begin within the source file.
* Sets the duration for the segment of audio to be played.
* Provides independent volume control for the clip.

---

## Public Members

### `juce::File sourceFile;`

* The source audio file (e.g., `.wav`, `.mp3`) on the disk that provides the audio data for this clip.

### `double startTime;`

* The position on the parent **`Track`**'s timeline where this clip is set to begin playing, measured in seconds from the start of the composition.

### `double offset;`

* The starting point *within* the `sourceFile` from which to begin playback, measured in seconds. For example, an `offset` of `2.0` will cause playback to start 2 seconds into the source audio file.

### `double duration;`

* The total length of the audio segment to be played, measured in seconds. This determines how much of the `sourceFile` is played, starting from the `offset`.

### `float volume;`

* A linear gain multiplier applied specifically to this clip. A value of `1.0f` represents the original volume, `0.5f` is half volume, and `0.0f` is silence.

---

## Constructors

### `AudioClip()`

* The default constructor. It initializes a new, empty `AudioClip` with default numerical values (`startTime`, `offset`, and `duration` are `0.0`; `volume` is `1.0f`).

### `AudioClip(const juce::File& sourceFile, double startTime, double offset, double duration, float volume = 1.f)`

* This constructor creates and initializes a new `AudioClip` with specified values for all its properties.
* **Parameters:**
    * `sourceFile`: The audio file to be used.
    * `startTime`: The clip's start time on the timeline.
    * `offset`: The playback offset within the source file.
    * `duration`: The playback duration of the clip.
    * `volume`: An optional volume multiplier, defaulting to `1.0f`.