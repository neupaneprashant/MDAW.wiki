---

# AudioClip Class

The `AudioClip` struct represents a single instance of an audio segment placed on a `Track` within a musical `Composition`. It defines the source audio file and its specific properties related to playback timing and volume.

---

## Public Members

* `juce::File sourceFile;`
    * This member specifies the path to the original audio file (e.g., WAV, MP3, FLAC) from which the clip's audio data is sourced.
* `double startTime;`
    * This member indicates the exact time (in seconds) within the global `Composition` timeline where this audio clip begins playback.
* `double offset;`
    * This member defines the starting point (in seconds) *within the `sourceFile` itself* from which the audio data for this clip should begin reading. This allows using only a portion of the original audio file.
* `double duration;`
    * This member specifies the total playback length (in seconds) of this `AudioClip` as it appears on the track.
* `float volume;`
    * This member represents the volume of this specific clip, expressed as a percentage (a float value between 0.0 and 1.0) relative to its parent `Track`'s volume.

---

## Constructors

### `AudioClip::AudioClip()`

This default constructor initializes an empty `AudioClip` object.

* **Implementation Details:**
    * `startTime`, `offset`, and `duration` are initialized to `0.0`.
    * `volume` is initialized to `1.0f` (100% of the track's volume).
    * The `sourceFile` remains uninitialized, indicating no audio file is assigned.

### `AudioClip::AudioClip(const juce::File& sourceFile, double startTime, double offset, double duration, float volume = 1.f);`

This constructor creates an `AudioClip` with all its essential properties defined.

* **Parameters:**
    * `sourceFile`: The `juce::File` object pointing to the audio source.
    * `startTime`: The start time of the clip within the composition's timeline (in seconds).
    * `offset`: The starting offset into the source audio file (in seconds).
    * `duration`: The playback duration of the clip (in seconds).
    * `volume`: The relative volume of the clip (0.0 to 1.0), defaulting to `1.0f` (100%) if not provided.
* **Implementation Details:**
    * All member variables (`sourceFile`, `startTime`, `offset`, `duration`, `volume`) are directly initialized using a member initializer list with the provided arguments.

---