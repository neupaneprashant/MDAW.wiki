## `MIDIClip` Struct

The `MIDIClip` is a data structure that represents a segment of MIDI data on a track's timeline. It can either reference an external MIDI file or store its own internal MIDI events, defining the clip's position, duration, and various performance parameters within the project.

### Responsibilities

* Links to an optional source MIDI file on disk.
* Defines the clip's start time and duration on the project timeline.
* Manages an internal buffer of MIDI events (`juce::MidiBuffer`).
* Applies a global velocity multiplier to all events within the clip.
* Allows for transposing all notes by a given number of semitones.
* Filters events by a specific MIDI channel.
* Provides methods for adding, clearing, loading, and saving MIDI events.

***

### Public Members

#### `juce::File sourceFile;`
* The source MIDI file on disk that provides the data for this clip. This is optional; a `MIDIClip` can contain its own data without referencing an external file.

#### `double startTime;`
* The position on the parent **`Track`**'s timeline where this clip begins, measured in seconds from the start of the composition.

#### `double offset;`
* The starting point *within* the `sourceFile` from which to begin playback, measured in seconds. This is only relevant if a `sourceFile` is loaded.

#### `double duration;`
* The total length of the clip, measured in seconds. This determines how much of the MIDI data is played.

#### `float velocity;`
* A global velocity multiplier applied to all MIDI note events within the clip. A value of `1.0f` represents the original velocity, `0.5f` is half velocity, and `0.0f` is silent.

#### `int channel;`
* The MIDI channel to which all events in this clip are assigned. A value of `0` indicates that all channels from the source data are preserved.

#### `int transpose;`
* A value in semitones by which all MIDI note events are transposed. For example, a value of `12` will transpose all notes up one octave.

#### `juce::MidiBuffer midiData;`
* The internal storage for the actual MIDI events (notes, control changes, program changes, etc.) that make up the clip.

***

### Constructors

#### `MIDIClip()`
* The default constructor. It initializes an empty `MIDIClip` with default numerical values (`startTime`, `offset`, and `duration` are `0.0`; `velocity` is `1.0f`; `channel` is `1`; `transpose` is `0`).

#### `MIDIClip(double startTime, double duration, int channel = 1, float velocity = 1.0f)`
* Creates a new `MIDIClip` with a specified start time, duration, and optional channel and velocity settings. This is useful for creating a new, empty clip on the timeline that can be populated with events later.

#### `MIDIClip(const juce::File& sourceFile, double startTime, double offset, double duration, int channel = 1, float velocity = 1.0f, int transpose = 0)`
* Creates a new `MIDIClip` from a specified source file, defining its position, offset, duration, and optional channel, velocity, and transpose values. The constructor will automatically load the data from the `sourceFile` into the `midiData` buffer.

***

### Public Methods

#### `void addNote(int noteNumber, float velocity, double startTime, double duration);`
* Adds a new MIDI note-on/note-off pair to the `midiData` buffer.
    * `noteNumber`: The MIDI note number (0-127).
    * `velocity`: The velocity of the note (0.0-1.0).
    * `startTime`: The time within the clip (in seconds) for the note to start.
    * `duration`: The duration of the note (in seconds).

#### `void addControlChange(int controller, int value, double time);`
* Adds a MIDI control change event to the `midiData` buffer.
    * `controller`: The MIDI controller number (0-127).
    * `value`: The value of the controller (0-127).
    * `time`: The time within the clip (in seconds) for the event to occur.

#### `void addProgramChange(int program, double time);`
* Adds a MIDI program change event to the `midiData` buffer.
    * `program`: The program number (0-127).
    * `time`: The time within the clip (in seconds) for the event to occur.

#### `void clear();`
* Clears all MIDI events from the `midiData` buffer.

#### `void fillMidiBuffer(juce::MidiBuffer& buffer, double clipStartTime, double clipEndTime, double sampleRate, int startSample) const;`
* Fills an external `juce::MidiBuffer` with MIDI events from this clip that fall within a specified time range.
    * `buffer`: The destination buffer to fill.
    * `clipStartTime`: The start time of the range to query (in seconds).
    * `clipEndTime`: The end time of the range to query (in seconds).
    * `sampleRate`: The sample rate of the audio context, used to convert times to samples.
    * `startSample`: The starting sample position within the external buffer.

#### `bool loadFromFile(const juce::File& file);`
* Loads MIDI data from a specified file into the `midiData` buffer. Returns `true` on success, `false` otherwise.

#### `bool saveToFile(const juce::File& file) const;`
* Saves the current `midiData` buffer to a MIDI file on disk. Returns `true` on success, `false` otherwise.

#### `bool isEmpty() const;`
* Returns `true` if the `midiData` buffer contains no events, `false` otherwise.

#### `double getEndTime() const;`
* A utility method that returns the end time of the clip on the timeline (`startTime + duration`).

#### `bool overlapsTime(double time) const;`
* Returns `true` if the clip's timeline range includes the specified `time`, `false` otherwise.

#### `bool overlapsRange(double rangeStart, double rangeEnd) const;`
* Returns `true` if the clip's timeline range overlaps with the specified `rangeStart` to `rangeEnd`, `false` otherwise.