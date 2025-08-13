# Composition Struct

The `Composition` struct serves as the top-level container for an entire musical project or song. It holds all the essential project-wide settings, such as tempo and time signature, and is responsible for owning and managing all the individual **`Track`** objects that make up the project.

## Responsibilities

* Stores the project's name.
* Defines global musical parameters like Beats Per Minute (BPM) and time signature.
* Acts as the owner and container for all **`Track`** objects within the project.
* Ensures proper memory management for its tracks through the use of smart pointers.

---

## Public Members

### `std::string name`

* The name of the composition. It defaults to `"untitled"`.

### `double bpm`

* The tempo of the composition, measured in Beats Per Minute (BPM). It defaults to `120.0`.

### `int timeSigNumerator`

* The upper number of the time signature, representing the number of beats in a measure (e.g., the **4** in 4/4 time). It defaults to `4`.

### `int timeSigDenominator`

* The lower number of the time signature, representing the note value that constitutes one beat (e.g., the 4 in 4/**4** time). It defaults to `4`.

### `std::vector<std::unique_ptr<Track>> tracks;`

* The container that holds all the individual **`Track`** objects in the composition.
* **Implementation Details:**
    * The use of `std::unique_ptr<Track>` is a key feature. It signifies that the `Composition` has **exclusive ownership** of its tracks. When a `Composition` object is destroyed, this vector automatically ensures that the destructors for all contained `Track` objects are called, preventing memory leaks.

---

## Constructors & Destructor

### `Composition()`

* The default constructor. It initializes a new `Composition` with default settings (120 BPM, 4/4 time, and the name "untitled").

### `Composition(const std::string& compositionPath)`

* A constructor intended for loading a composition's data from a file path.
* **Note:** This constructor is currently a placeholder and does not contain an implementation.

### `~Composition()`

* The destructor. It is empty because the `std::vector` of `std::unique_ptr` automatically handles the deallocation of all `Track` objects, ensuring clean and safe memory management.