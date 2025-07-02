---

# Track Class

The `Track` class represents an individual audio track within a `Composition`. It holds all the audio clips assigned to it, along with its own mixing properties like volume and pan, and handles the logic for playing back its audio.

---

## Key Features

* **Audio Clips Management:** Stores and manages a collection of `AudioClip` objects.
* **Volume Control:** Allows independent volume adjustment for the track (in decibels).
* **Pan Control:** Provides stereo panning control to position the track in the stereo field.
* **Audio Processing:** Contains the logic to mix its active clips into the main audio output.

---

## Constructors & Destructor

### `Track::Track(juce::AudioFormatManager& fm);`

This constructor creates a new `Track` object.

* **Parameters:**
    * `fm`: A **reference** to a `juce::AudioFormatManager`. The track uses this manager to load audio data for its `AudioClip`s.

### `Track::~Track();`

This destructor is called when a `Track` object is destroyed.

* **Implementation Details:**
    * The destructor is empty. Since `AudioClip`s are stored directly within the `Track`'s `clips` vector (by value), their memory is automatically managed when the `Track` is destroyed. The `formatManager` is a reference, not owned by the `Track`, so it doesn't need to be deleted here.

---

## Track Property Functions

These functions allow you to control the track's basic properties like its name, volume, and stereo position.

### `void setName(const std::string& n);`

Sets the name of the track.

* **Parameters:**
    * `n`: The new name for the track.

### `std::string getName() const;`

Retrieves the current name of the track.

* **Returns:** The track's name as a `std::string`.

### `void setVolume(float db);`

Sets the volume level of the track in decibels (dB).

* **Parameters:**
    * `db`: The desired volume level in decibels.

### `float getVolume() const;`

Retrieves the current volume level of the track in decibels (dB).

* **Returns:** The track's volume in decibels.

### `void setPan(float p);`

Sets the stereo pan position of the track.

* **Parameters:**
    * `p`: The desired pan position, ranging from **-1.0** (full left) to **1.0** (full right). Values are clamped to this range.

### `float getPan() const;`

Retrieves the current stereo pan position of the track.

* **Returns:** The track's pan position (between -1.0 and 1.0).

---

## Clip Management Functions

These functions let you add, remove, and access the audio clips associated with this track.

### `void addClip(const AudioClip& c);`

Adds an `AudioClip` to this track.

* **Parameters:**
    * `c`: The `AudioClip` to be added. A copy of the clip is stored.

### `void removeClip(int idx);`

Removes an `AudioClip` from the track at a specific index.

* **Parameters:**
    * `idx`: The zero-based index of the clip to remove.

### `const std::vector<AudioClip>& getClips() const;`

Provides read-only access to all `AudioClip`s on this track.

* **Returns:** A constant reference to the `std::vector` containing all `AudioClip` objects.

---

## Audio Processing

### `void process(double playheadSeconds, juce::AudioBuffer<float>& output, int numSamples, double sampleRate);`

This is the core method for rendering the track's audio. It mixes the active audio clips, applies the track's volume and pan, and adds the result to the provided output buffer.

* **Parameters:**
    * `playheadSeconds`: The current global playback position in seconds (from the start of the `Composition`).
    * `output`: A `juce::AudioBuffer<float>` to which this track's processed audio will be mixed.
    * `numSamples`: The number of audio samples to process for the current block.
    * `sampleRate`: The current audio sample rate (samples per second).
* **Implementation Details:**
    1.  **Finds Active Clip:** It iterates through all `AudioClip`s on the track to determine which, if any, is currently active at the given `playheadSeconds`. An active clip is one whose playback window (`startTime` to `startTime + duration`) overlaps with the current `playheadSeconds`. If no clip is active, the method exits.
    2.  **Creates Audio Reader:** If an active clip is found, it attempts to create a `juce::AudioFormatReader` for the `active->sourceFile` using the `formatManager`. If the file cannot be read (e.g., file not found, unsupported format), the method exits.
    3.  **Calculates File Position:** It calculates the precise start sample within the source audio file from which to begin reading for this audio block. This accounts for the clip's `startTime` within the composition and its `offset` within its own source file.
    4.  **Reads Audio Data:** A temporary `juce::AudioBuffer<float>` (`clipBuf`) is created, and audio data for the current block is read from the `AudioClip`'s `sourceFile` into this buffer.
    5.  **Applies Gain and Pan:**
        * The track's volume (`volumeDb`) is converted from decibels to a linear gain factor, which is then multiplied by the `active->volume` of the clip itself.
        * For each output channel (typically left and right), a specific pan gain is calculated based on the track's `pan` value.
        * Finally, the audio from `clipBuf` is mixed into the `output` buffer, applying the calculated combined gain and pan, ensuring correct channel routing even if the source clip has a different number of channels than the output.

---