# Engine Class

The `Engine` class is the central component of the audio application, responsible for managing audio input/output, orchestrating playback, and overseeing the musical composition. It interfaces directly with the host's audio hardware via the JUCE framework and serves as the bridge between the user interface and low-level audio operations.

## Responsibilities

* Manages audio device input/output and configuration.
* Controls playback transport (play, pause, stop).
* Owns and manages the currently loaded `Composition` (the project/song).
* Processes and mixes audio from multiple tracks in real-time during playback.
* Handles the serialization of the entire project state to and from a JSON format for saving and loading.
* Provides utilities for audio export, metronome generation, and waveform analysis.
* Manages a dedicated **`masterTrack`** for final output processing and a **`metronomeTrack`** for timing.

---

## Constructors & Destructor

### `Engine::Engine()`

This constructor initializes the `Engine` instance.

* Registers basic audio formats (e.g., WAV, MP3) with the internal `formatManager`.
* Initializes the `deviceManager` and adds the `Engine` as an audio callback listener.
* Initializes the **`masterTrack`** for global audio processing.
* Locates the necessary sound files for the metronome.

### `Engine::~Engine()`

This destructor is invoked upon the destruction of an `Engine` object.

* Removes the `Engine` as an audio callback listener from the `deviceManager`.
* Closes the audio device to release hardware resources.

---

## Playback & Transport

These functions provide control over the audio playback of the current composition.

### `void play()`

* Initiates audio playback from the current position. If a metronome is enabled, it first regenerates the metronome track to match the current project settings.

### `void pause()`

* Pauses audio playback at the current position.

### `void stop()`

* Halts audio playback and resets the playback position to the beginning of the composition.

### `void setPosition(double seconds)`

* Sets the current playback position.
* **Parameters:**
    * `seconds`: The desired playback position in seconds. This value is constrained to be non-negative.

### `double getPosition() const`

* Retrieves the current playback position in seconds.
* **Returns:** The current position of the playhead.

### `bool isPlaying() const`

* Determines if the audio engine is currently engaged in playback.
* **Returns:** `true` if audio is playing, `false` otherwise.

### `void playSound(const juce::File& file, float volume)`

* Plays a one-shot sound for previewing purposes (e.g., in a file browser). This sound is mixed on top of the main composition playback and does not interfere with the project's transport state.

---

## State Serialization (Saving & Loading)

These functions manage the saving and loading of the entire project.

### `void saveState()`

* Serializes the entire current state of the engine—including the composition, all tracks, clips, effects, and their parameters—into a JSON-formatted string, which is stored internally. This method should be called before `save()`.

### `void save(const std::string& path) const`

* Writes the internally stored JSON state string to a specified file path.
* **Parameters:**
    * `path`: The file path where the project should be saved.

### `void loadState(const std::string& state)`

* Parses a JSON-formatted string to reconstruct the entire engine state, including the `Composition`, all `Track` objects, `AudioClip` data, and effects.
* **Implementation Details (Deferred Loading):**
    * This function does **not** load VST plugins directly, as that can be a slow operation that would freeze the application. Instead, it identifies which plugins need to be loaded and adds them to an internal list of `PendingEffect` objects. The `Application` layer is then responsible for retrieving this list and loading the plugins incrementally in a way that does not block the UI.

### `const std::vector<PendingEffect>& getPendingEffects() const`

* Provides the `Application` with the list of VST plugins that were identified during `loadState` and need to be loaded.

### `void clearPendingEffects()`

* Clears the internal list of pending effects, typically called by the `Application` after it has finished loading them.

---

## Track Management

These functions enable the addition, removal, and access of individual tracks.

### `void addTrack(const std::string& name = "", const std::string& samplePath = "")`

* Adds a new, empty **`Track`** to the current composition.
* **Parameters:**
    * `name`: An optional name for the new track. If the name already exists, it will be made unique by appending a number.
    * `samplePath`: An optional path to an audio file to be used as the track's reference clip.

### `void removeTrackByName(const std::string& name)`

* Removes a **`Track`** from the current composition by its name.

### `Track* getTrackByName(const std::string& name)`

* Retrieves a pointer to a specific **`Track`** by its unique name.
* **Returns:** A pointer to the `Track` object or `nullptr` if not found.

### `Track* getMasterTrack()`

* Retrieves a pointer to the **Master Track** object, which processes the combined audio of all other tracks.

### Track Selection

* `void setSelectedTrack(const std::string& trackName)`: Sets the currently selected track.
* `Track* getSelectedTrackPtr()`: Gets a pointer to the currently selected track object.

---

## Audio Callback & Processing (Real-Time)

These methods are overrides from `juce::AudioIODeviceCallback` and form the core of the real-time audio engine.

### `void audioDeviceIOCallbackWithContext(...) override`

* This is the main processing loop, called repeatedly by the audio hardware to generate audio.
* **Implementation Details:**
    1.  The output buffer is cleared.
    2.  If `playing` is true, it iterates through all non-muted (or soloed) tracks, processing their audio clips and effects and mixing them into a temporary buffer (`tempMixBuffer`).
    3.  If the metronome is enabled, its dedicated track is also processed and mixed in.
    4.  The playhead position (`positionSeconds`) is advanced.
    5.  Any active one-shot preview sounds are mixed in.
    6.  Finally, the `masterTrack` processes the fully mixed audio from `tempMixBuffer` (for master effects, volume, and panning), and the result is copied to the hardware output buffer.

### `void audioDeviceAboutToStart(juce::AudioIODevice* device) override`

* Called just before the audio device starts. It retrieves the final sample rate and buffer size, resizes internal buffers, and calls `prepareToPlay` on all tracks.

### `void audioDeviceStopped() override``

* Called when the audio device stops. It releases memory used by internal buffers.

---

## Utilities

### `void exportMaster(const std::string& filePath)`

* Renders the entire composition to a single WAV audio file in an "offline" process (not in real-time). It calculates the total length of the project, then processes the audio in blocks and writes the result to the specified file.

### `void setMetronomeEnabled(bool enabled)`

* Enables or disables the metronome. When enabled, a dedicated `metronomeTrack` is generated with clips corresponding to the project's BPM and time signature.

### `juce::File findSampleFile(const std::string& sampleName) const`

* A helper function to locate a sample file by its name, searching first in the user-configured sample directory and then in the application's default assets folder.

### `std::vector<float> generateWaveformPeaks(...)`

* Analyzes an audio file and generates a simplified set of peak amplitude values. This data is used by the UI to draw a visual representation of the waveform without loading the entire file into memory.