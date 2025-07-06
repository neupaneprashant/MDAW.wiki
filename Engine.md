# Engine Class

The `Engine` class serves as the central component of our audio application, responsible for managing audio input/output, orchestrating playback, and overseeing the musical composition. It interfaces directly with the host's audio hardware via the JUCE framework.

## Responsibilities

* Manages audio device input/output.
* Controls playback transport (play, pause, stop).
* Manages the currently loaded `Composition` (project/song).
* Processes and mixes audio from multiple tracks in real-time.

---

## Constructors & Destructor

### `Engine::Engine()`

This constructor initializes the `Engine` instance.

* Registers basic audio formats (e.g., WAV, MP3) with the internal `formatManager`.
* Initializes the `deviceManager` for stereo output (two channels) without audio input, enabling callback logging.
* Registers the `Engine` instance as an audio callback listener with the `deviceManager`.
* Initializes a **`masterTrack`** for global audio processing.

### `Engine::~Engine()`

This destructor is invoked upon the destruction of an `Engine` object.

* Removes the `Engine` instance as an audio callback listener from the `deviceManager` to ensure proper shutdown and prevent potential runtime issues.

---

## Public Members

### `juce::AudioFormatManager formatManager;`

* This member manages audio format readers and writers for various file types. It is utilized by other components, such as `Track` objects, to load audio data for clips.

---

## Playback Functions

These functions provide control over the audio playback of the current composition.

### `void play();`

* Initiates audio playback from the current position.

### `void pause();`

* Pauses audio playback at the current position.

### `void stop();`

* Halts audio playback and resets the playback position to the beginning of the composition.

### `void setPosition(double seconds);`

* Sets the current playback position.
* **Parameters:**
    * `seconds`: The desired playback position in seconds. This value is constrained to be non-negative.

### `double getPosition() const;`

* Retrieves the current playback position in seconds.
* **Returns:** The current position of the playhead.

### `bool isPlaying() const;`

* Determines if the audio engine is currently engaged in playback.
* **Returns:** `true` if audio is playing, `false` otherwise.

---

## Composition Management Functions

These functions facilitate the loading, saving, and general management of musical projects.

### `void newComposition(const std::string& name = "untitled");`

* Creates a new, empty composition.
* **Parameters:**
    * `name`: An optional name for the new composition, defaulting to "untitled".

### `void loadComposition(const std::string& path);`

* Loads a composition from a specified file path. This function parses a custom `.mpf` (Music Project File) format.
* **Parameters:**
    * `path`: The file path to the composition to be loaded.
* **Implementation Details:**
    * Opens and reads the `.mpf` file line by line.
    * Parses composition-level metadata such as name, BPM, and time signature.
    * Iterates through track data, including track name, volume, pan, and associated audio clips.
    * Handles the loading of audio clip properties (file path, start time, offset, duration, volume).
    * Manages memory for `Track` objects and assigns them to the `currentComposition`.
    * Specifically handles the loading of the **Master Track**.

### `void saveComposition(const std::string& path);`

* **Note:** This function is currently a placeholder and lacks an active implementation. Use `saveState` for saving.

### `std::string getCurrentCompositionName() const;`

* Retrieves the name of the currently loaded composition.
* **Returns:** A `std::string` containing the composition's name.

### `bool saveState(const std::string& path) const;`

* Saves the current `Engine` state, including the `Composition` and all its tracks and clips, to a specified file path in `.mpf` format.
* **Parameters:**
    * `path`: The file path where the state should be saved.
* **Returns:** `true` if the state was successfully saved, `false` otherwise.
* **Implementation Details:**
    * Serializes the `currentComposition`'s name, BPM, time signature.
    * Serializes all individual `Track` objects, including their name, volume, pan, and a list of their `AudioClip` properties.
    * The **Master Track** is serialized first, followed by all other tracks.
    * Writes the structured data as a JSON-like string to the specified file.

### `std::string getStateString() const;`

* Returns a string representation of the current `Engine` state, including the `Composition` and its tracks and clips, formatted as a JSON-like string.
* **Returns:** A `std::string` containing the serialized state.
* **Implementation Details:**
    * This function is similar to `saveState` but returns the serialized data as a string instead of writing it to a file.

### `void loadState(const std::string& state);`

* Loads the `Engine` state from a provided JSON-like string, typically obtained from `getStateString` or a `.mpf` file.
* **Parameters:**
    * `state`: The string containing the serialized engine state.
* **Implementation Details:**
    * Parses the input string to reconstruct the `Composition` object, including its properties and all associated `Track` and `AudioClip` data.
    * This function mirrors the parsing logic of `loadComposition` but operates on a string input.

---

## Track Management Functions

These functions enable the addition, removal, and access of individual tracks within the current composition.

### `void addTrack(const std::string& name = "");`

* Adds a new, empty **`Track`** to the current composition.
* **Parameters:**
    * `name`: An optional name for the new track.

### `void removeTrack(int index);`

* Removes a **`Track`** from the current composition at the specified index.
* **Parameters:**
    * `index`: The zero-based index of the track to be removed.
* **Note:** This function properly manages the memory associated with the `Track` object.

### `Track* getTrack(int index);`

* Retrieves a pointer to a specific **`Track`** object.
* **Parameters:**
    * `index`: The zero-based index of the track to be retrieved.
* **Returns:** A pointer to the `Track` object. Returns `nullptr` if the index is out of bounds or if no composition is loaded.

### `std::vector<Track*>& getAllTracks();`

* Provides direct access to all tracks within the current composition.
* **Returns:** A reference to a `std::vector` containing pointers to all `Track` objects (excluding the master track).

### `Track* getMasterTrack();`

* Retrieves a pointer to the **Master Track** object. The Master Track is a special track that processes the combined audio of all other tracks, typically used for global effects, volume control, and final output.
* **Returns:** A pointer to the `Track` object representing the master track.

---

## Audio Callback Implementations

These methods are integral to real-time audio processing. They override functions from the `juce::AudioIODeviceCallback` interface and are invoked automatically by JUCE on a high-priority audio thread. It is imperative to ensure that operations within these functions are highly optimized to prevent audio dropouts.

### `void audioDeviceIOCallbackWithContext(...) override;`

* This method represents the primary audio processing loop. It is periodically called by the audio device to supply input audio data and request output audio.
* **Parameters:** (Simplified for brevity)
    * `inputChannelData`: Pointers to arrays containing incoming audio data for each channel.
    * `numInputChannels`: The number of active input channels.
    * `outputChannelData`: Pointers to arrays to be filled with mixed output audio data for each channel.
    * `numOutputChannels`: The number of active output channels.
    * `numSamples`: The number of audio samples (frames) within the current processing block.
    * `context`: Additional contextual information from the audio host.
* **Implementation Details:**
    * The output buffer is cleared to ensure silence when no audio is active.
    * If the engine's `playing` state is `true`, the `processBlock` method is invoked to mix all active tracks into the output buffer.
    * The internal `positionSeconds` counter is incremented by the duration of the processed audio block.

### `void audioDeviceAboutToStart(juce::AudioIODevice* device) override;`

* This function is invoked just prior to the audio device commencing real-time audio callbacks.
* **Parameters:**
    * `device`: A pointer to the active `juce::AudioIODevice`.
* **Implementation Details:**
    * The audio device's current **sample rate** is retrieved and stored.
    * The internal `tempMixBuffer` is resized to match the number of output channels and the current `numSamples`.
    * The `tempMixBuffer` is cleared.
    * The `positionSeconds` is reset to `0.0`.
    * A debug message indicating the sample rate is logged.

### `void audioDeviceStopped() override;`

* This function is called when the audio device ceases its operations.
* **Implementation Details:**
    * The `tempMixBuffer` is resized to zero, thereby releasing its allocated memory.

---

## Private Members

These are internal variables and helper functions employed by the `Engine` class to manage its state and execute its operations.

* `juce::AudioDeviceManager deviceManager;`
    * The JUCE object responsible for all audio device setup and control.
* `std::unique_ptr<Composition> currentComposition;`
    * A smart pointer that manages ownership of the currently loaded **`Composition`** object. `std::unique_ptr` guarantees automatic memory deallocation of the `Composition` when the `Engine` is destroyed or a new composition is loaded.
* `std::unique_ptr<Track> masterTrack;`
    * A smart pointer managing the **Master Track**, which combines and processes audio from all other tracks before final output.
* `bool playing = false;`
    * A boolean flag indicating whether audio playback is currently active.
* `double sampleRate = 44100.0;`
    * Stores the current audio sample rate of the device (e.g., 44100 Hz, 48000 Hz).
* `double positionSeconds = 0.0;`
    * Tracks the current playback position within the composition, measured in seconds.
* `juce::AudioBuffer<float> tempMixBuffer;`
    * A temporary `juce::AudioBuffer` used during the audio processing callback for intermediate mixing operations.

### `void processBlock(juce::AudioBuffer<float>& outputBuffer, int numSamples);`

* This private helper function encapsulates the core audio mixing logic for the entire composition. It is invoked by `audioDeviceIOCallbackWithContext`.
* **Parameters:**
    * `outputBuffer`: The primary audio buffer into which all tracks will render their sound.
    * `numSamples`: The number of samples to process within this block.
* **Implementation Details:**
    * The function returns prematurely if no `currentComposition` is loaded.
    * It iterates through every **`Track`** object within the `currentComposition`.
    * For each track, it calls the **`Track::process()`** method, enabling each track to render its audio clips and mix them into the shared `tempMixBuffer`.
    * After all individual tracks are processed, the **Master Track** processes the combined audio from `tempMixBuffer` before it is copied to the `outputBuffer`.