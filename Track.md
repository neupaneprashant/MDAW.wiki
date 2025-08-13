# Track Class

The `Track` class is a fundamental building block of a `Composition`, representing a single channel or instrumental lane within the project. Each track holds a collection of `AudioClip`s arranged on a timeline and manages its own chain of `Effect` plugins. Its primary role is to render the audio from its clips and process it through its effects chain.

## Responsibilities

* Maintains core properties like name, volume (in dB), pan, mute, and solo status.
* Manages a collection of `AudioClip` objects that define the audio content on its timeline.
* Owns and manages an ordered chain of `Effect` plugin instances.
* Renders all active audio clips into a single audio buffer during real-time playback.
* Processes its rendered audio through its sequential effects chain.
* Performs on-the-fly sample rate conversion for any audio clips that do not match the project's master sample rate.

---

## Core Audio Processing

These methods form the heart of the track's audio-generating capabilities.

### `void process(double playheadSeconds, ...)`

This is the main audio rendering method for the track, called by the `Engine` during the real-time audio callback. It synthesizes audio from all of the track's clips.

* **Implementation Details:**
    1.  The function iterates through all `AudioClip`s associated with the track.
    2.  For each clip that overlaps with the current playback time, it reads the corresponding audio segment from the clip's source file.
    3.  It performs on-the-fly sample rate conversion using linear interpolation if a clip's source sample rate differs from the engine's, ensuring all audio plays at the correct pitch and speed.
    4.  It applies the individual clip's volume adjustment.
    5.  The final audio for each clip is mixed into the provided output buffer, with the track's overall volume and pan applied.

### `void processEffects(juce::AudioBuffer<float>& buffer)`

This method applies the track's entire effects chain to a buffer of audio. It is typically called by the `Engine` right after the `process()` method has rendered the clip audio.

* **Parameters:**
    * `buffer`: The audio buffer to be processed in-place.
* **Implementation Details:**
    * It passes the `buffer` sequentially through each enabled `Effect` in the `effects` chain, with the output of one effect becoming the input for the next.

### `void prepareToPlay(double sampleRate, int bufferSize)`

This function prepares the track and all its associated effects for playback. It is called by the `Engine` just before the audio device starts.

* **Parameters:**
    * `sampleRate`: The sample rate of the audio device.
    * `bufferSize`: The buffer size (block size) of the audio device.

---

## Clip Management

These functions manage the `AudioClip` objects on the track's timeline.

### `void addClip(const AudioClip& clip)`

* Adds a new `AudioClip` to the track's timeline.

### `void removeClip(int index)`

* Removes an `AudioClip` from the track by its zero-based index.

### `const std::vector<AudioClip>& getClips() const`

* Provides read-only access to the list of all `AudioClip`s on the track.

### `void setReferenceClip(const AudioClip& clip)`

* Sets a special "reference clip" for the track. This is often used for simpler tracks that are based on a single continuous audio file, such as a drum loop or a one-shot sample.

---

## Effect Chain Management

These functions manage the ordered list of `Effect` plugins on the track.

### `Effect* addEffect(const std::string& vstPath)`

* Loads a plugin from a given file path, creates an `Effect` object to wrap it, and adds it to the end of the track's effect chain.
* **Returns:** A raw pointer to the newly created `Effect` object, or `nullptr` if loading failed.

### `bool removeEffect(int index)`

* Removes an effect from the chain by its index. This safely deallocates the `Effect` object and its underlying plugin instance.

### `bool moveEffect(int fromIndex, int toIndex)`

* Reorders an effect within the chain, changing the sequence in which audio is processed.

### `std::vector<std::unique_ptr<Effect>>& getEffects()`

* Provides direct, modifiable access to the vector of `Effect` objects.
* **Note:** The effects are stored as `std::unique_ptr<Effect>`, signifying that the `Track` has exclusive ownership of them. When an effect is removed or the track is destroyed, its memory is automatically and safely deallocated.

---

## Properties and State

These functions control the basic properties and playback state of the track.

### `setVolume(float db)` / `getVolume() const`

* Sets or gets the track's master volume, specified in **decibels (dB)**.

### `setPan(float pan)` / `getPan() const`

* Sets or gets the track's stereo pan position. The value ranges from **-1.0 (full left)** to **1.0 (full right)**, with `0.0` being center.

### `toggleMute()` / `isMuted() const`

* Toggles or checks the track's mute status. A muted track will not be processed by the `Engine`.

### `setSolo(bool solo)` / `isSolo() const`

* Sets or checks the track's solo status. If any track in the composition is soloed, only soloed tracks will be processed by the `Engine`.