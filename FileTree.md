# FileTree Class

The `FileTree` class is a data structure that represents a single node—either a directory or a file—within a file system hierarchy. It is designed for building interactive file browsers, featuring a lazy-loading mechanism that only reads a directory's contents from the disk when it is explicitly expanded by the user.

## Responsibilities

* Represents a file or a directory with its corresponding path and name.
* Manages an "open" or "closed" state for directory nodes.
* Lazily loads the contents (sub-directories and files) of a directory upon first expansion.
* Sorts all child nodes alphabetically for a predictable and user-friendly display.
* Provides utility functions to identify file types, specifically for audio and VST plugins.
* Handles special cases for VST plugins, treating VST bundles (which may be directories on systems like macOS) as single files within the tree.

---

## Constructors

### `FileTree::FileTree(const std::string& rootDirectoryPath)`

* This constructor initializes a `FileTree` object, making it the root node of a new tree structure.
* **Parameters:**
    * `rootDirectoryPath`: The absolute or relative path to the directory that will serve as the root of the file tree.

---

## Tree State & Operations

These functions control the state of a `FileTree` node, such as its expanded state and its contents.

### `bool isOpen() const`

* Checks if the directory node is currently in an "open" (expanded) state.
* **Returns:** `true` if the node is a directory and is expanded, `false` otherwise.

### `void setOpen(bool openState)`

* Sets the "open" (expanded) state of the node.
* **Parameters:**
    * `openState`: The desired state (`true` for open, `false` for closed).
* **Implementation Details:**
    * If the state is set to `true` and the directory's contents have not yet been loaded (`childrenLoaded` is `false`), this function will trigger a call to `loadChildren()` to populate the node.

### `void toggleOpen()`

* Toggles the current "open" state of the node. If it's open, it becomes closed, and vice-versa.

### `void setRootDirectory(const std::string& path)`

* Configures the node to represent a new directory path. This effectively re-initializes the node, clearing its previous state and children.
* **Parameters:**
    * `path`: The file system path for the new root directory.

### `void refresh()`

* Forces a refresh of a directory node's contents.
* **Implementation Details:**
    * Clears the existing lists of sub-directories and files.
    * If the node is currently open, it immediately calls `loadChildren()` to re-scan the directory from the file system.

### `void loadChildren()`

* This private helper function performs the lazy-loading of a directory's contents.
* **Implementation Details:**
    * It returns immediately if the node is a file or if its children have already been loaded.
    * It iterates through the directory on the file system, creating a new `FileTree` child node for each item.
    * It consults the `VSTPluginManager` to correctly identify VST plugins, treating VST bundles (e.g., `.vst3` on macOS) as files even if they are technically directories.
    * After scanning, it sorts the lists of `subDirectories` and `files` alphabetically.
    * Finally, it sets the `childrenLoaded` flag to `true` to prevent redundant loading.

---

## Getters & Type Checking

These functions provide access to the properties of the node and help identify its type.

### `const std::string& getPath() const`

* Retrieves the full, absolute path of the file or directory.
* **Returns:** A constant reference to the path string.

### `const std::string& getName() const`

* Retrieves the name of the file or directory itself, without the rest of the path.
* **Returns:** A constant reference to the name string.

### `bool isDirectory() const`

* Checks if the node represents a directory.
* **Returns:** `true` if the node is a directory, `false` if it is a file.

### `bool isAudioFile() const`

* Determines if the node represents a common audio file type.
* **Returns:** `true` if the node is a file with a recognized audio extension (e.g., `.wav`, `.mp3`).

### `bool isVSTFile() const`

* Determines if the node represents a VST plugin file.
* **Returns:** `true` if the node is a file with a recognized VST extension (e.g., `.vst3`, `.dll`).

---

## Tree Navigation

These functions allow for traversal of the file tree structure.

### `const std::vector<std::shared_ptr<FileTree>>& getSubDirectories() const`

* Provides access to the list of child nodes that are directories.
* **Returns:** A constant reference to a vector of `std::shared_ptr<FileTree>` for all sub-directories.

### `const std::vector<std::shared_ptr<FileTree>>& getFiles() const`

* Provides access to the list of child nodes that are files.
* **Returns:** A constant reference to a vector of `std::shared_ptr<FileTree>` for all files.

### `FileTree* getParent() const`

* Retrieves a pointer to the parent of this node.
* **Returns:** A raw pointer (`FileTree*`) to the parent node. Returns `nullptr` if this is the root node.

---

## Static Utility Functions

These `static` helper functions provide file-type validation logic that can be used without an instance of the class.

### `static bool isValidAudioExtension(const std::string& extension)`

* Checks if a given file extension corresponds to a known audio format.
* **Parameters:**
    * `extension`: The file extension to check (e.g., ".wav").
* **Returns:** `true` if the extension is in the hardcoded list of valid audio extensions.

### `static bool isValidVSTExtension(const std::string& extension)`

* Checks if a given file extension corresponds to a known VST plugin format.
* **Parameters:**
    * `extension`: The file extension to check (e.g., ".vst3").
* **Implementation Details:**
    * This function queries the `VSTPluginManager` singleton to get a list of valid platform-specific extensions.
* **Returns:** `true` if the extension is recognized as a valid VST format.