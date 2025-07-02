---

# Composition Class

The `Composition` class defines a musical project or song. It encapsulates the core properties of a musical piece, including its metadata and a collection of associated tracks.

---

## Public Members

* `std::string name = "untitled";`
    * This member stores the name of the composition. It defaults to "untitled."
* `double bpm = 120;`
    * This member represents the beats per minute (BPM) for the composition, defaulting to 120.
* `int timeSigNumerator = 4;`
    * This member holds the numerator of the time signature (e.g., `4` in a 4/4 time signature). It defaults to 4.
* `int timeSigDenominator = 4;`
    * This member holds the denominator of the time signature (e.g., `4` in a 4/4 time signature). It defaults to 4.
* `std::vector<Track*> tracks;`
    * This member is a collection of pointers to the `Track` objects that belong to this composition.

---

## Constructors & Destructor

### `Composition::Composition()`

This constructor initializes a new, empty `Composition` object.

* **Implementation Details:**
    * The default constructor initializes member variables to their default values (e.g., name to "untitled", BPM to 120, time signature to 4/4).

### `Composition::Composition(const std::string& compositionPath);`

This constructor is intended to create a `Composition` object by loading its data from a specified file path.

* **Parameters:**
    * `compositionPath`: The file path from which the composition data should be loaded.
* **Note:** This constructor is currently a placeholder and does not yet include an active implementation for file loading.

### `Composition::~Composition()`

This destructor is called when a `Composition` object is destroyed.

* **Implementation Details:**
    * It iterates through the `tracks` vector. For each `Track` pointer in the vector, it explicitly **`delete`s** the `Track` object. This is crucial for preventing memory leaks, as `Track` objects are dynamically allocated when added to the composition (e.g., by `Engine::addTrack()`).

---