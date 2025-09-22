## `MIDITrack` Class

The `MIDITrack` is a specialized type of `Track` that is designed exclusively to manage and process MIDI data. It extends the base `Track` class but overrides its audio-related methods to handle MIDI clips and events, providing a dedicated pathway for MIDI-specific operations within a project.

### Responsibilities

* Inherits from and fulfills the interface of the base `Track` class.
* Manages a collection of **`MIDIClip`** objects.
* Processes MIDI events and sends them to the appropriate destination (e.g., a software synthesizer or external hardware).
* Handles MIDI-specific operations like adding, removing, and retrieving MIDI clips.
* Provides methods to send general MIDI control messages.

***

### Public Methods

#### `TrackType getType() const override;`
* Returns the type of the track, which is always `TrackType::MIDI` for this class.

#### `void process(double playheadSeconds, juce::AudioBuffer<float>& outputBuffer, int numSamples, double sampleRate) override;`
* **Overrides** the base `Track::process` method. Instead of processing audio, this method identifies and prepares MIDI messages from the `midiClips` that should be played at the given `playheadSeconds` and dispatches them. It also handles the application of MIDI effects and processing.

#### `void prepareToPlay(double sampleRate, int bufferSize) override;`
* **Overrides** the base `Track::prepareToPlay` method. This method prepares the track for playback, performing any necessary setup for MIDI processing.

#### MIDI Clip Management

* `void clearMIDIClips();`
    * Removes all `MIDIClip` objects from the track.
* `const std::vector<MIDIClip>& getMIDIClips() const;`
    * Returns a constant reference to the internal vector of `MIDIClip`s.
* `void addMIDIClip(const MIDIClip& clip);`
    * Adds a new `MIDIClip` to the track's collection.
* `void removeMIDIClip(size_t index);`
    * Removes the `MIDIClip` at the specified index.
* `MIDIClip* getMIDIClip(size_t index);`
    * Returns a pointer to the `MIDIClip` at the specified index.
* `size_t getMIDIClipCount() const;`
    * Returns the total number of `MIDIClip`s on the track.

#### MIDI Control Methods

* `void sendAllNotesOff();`
    * Sends a MIDI "All Notes Off" message to all channels, silencing any sustained notes.
* `void sendMIDIMessage(const juce::MidiMessage& message);`
    * Sends a single MIDI message immediately, bypassing the timeline and clip processing.

***

### Private Members

#### `std::vector<MIDIClip> midiClips;`
* The internal container that holds all of the `MIDIClip` objects belonging to this track.

#### `std::vector<AudioClip> emptyClips;`
* A placeholder member used to satisfy the `Track` class's pure virtual methods related to `AudioClip`s. This vector is always empty, as `MIDITrack` does not handle audio clips.

***

### Compatibility Layer

The `MIDITrack` class includes overridden methods for `AudioClip` management (`clearClips`, `getClips`, etc.). These methods are implemented to fulfill the requirements of the base `Track` class but do not perform any meaningful operations on audio clips, as their purpose is to manage MIDI data. This design allows `MIDITrack` to be used polymorphically wherever a generic `Track` is expected, while still providing its specialized MIDI functionality.