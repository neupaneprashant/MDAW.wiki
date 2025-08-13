# FileBrowser Component

The `FileBrowserComponent` is a comprehensive, multi-section panel for Browse and interacting with files on the user's system. It is composed of three distinct sections: a user-curated **Favorites** list, a **User Library** for audio files, and a **VST3 Plugins** browser. This component is designed as a dynamically loaded plugin.

## Responsibilities

* Display a persistent list of user-defined "Favorite" files and folders for quick access.
* Provide a hierarchical file tree for Browse a user-selected audio sample directory.
* Provide a separate, dedicated file tree for Browse a user-selected VST plugin directory.
* Allow users to add items to the project by clicking on them (audio files create new tracks, VSTs are added as effects).
* Enable users to manage their Favorites list by right-clicking on items.
* Persist the Favorites list and selected root directories between application sessions.

---

## UI Structure and Interaction

The component is presented as a single, scrollable column containing three main sections.

### Favorites Section

* A collapsible list of shortcuts to specific audio files or VST plugins.
* **Interaction**:
    * **Left-clicking** an item performs its default action (adds the sample as a new track or adds the VST as an effect to the selected track).
    * **Right-clicking** a favorite item removes it from the list.

### User Library Section

* A full, hierarchical file tree that allows Browse for audio samples.
* **Interaction**:
    * The **`...`** button opens a native dialog to select the root directory for Browse.
    * **Left-clicking** a directory expands or collapses it.
    * **Left-clicking** a recognized audio file (prefixed with `[f]`) instantly creates a new track in the project using that file as a sample.
    * **Right-clicking** any item adds it to the Favorites list.

### VST3 Plugins Section

* A file tree identical in function to the User Library but intended for VST plugins.
* **Interaction**:
    * **Left-clicking** a recognized VST file (prefixed with `[v]`) adds it as an effect to the currently selected track.
    * **Right-clicking** any item adds it to the Favorites list.

---

## Core Implementation

### `void init() override`

* This function is called once when the component is initialized. It sets up the main scrollable layout, loads the persisted `favorites.json` file, sets the root directories for the two `FileTree` objects from the saved application state, and performs the initial call to `buildFileTreeUI()` to construct the view for the first time.

### `bool handleEvents() override`

* This method serves as the component's primary update mechanism. It runs on every frame and checks for boolean flags (e.g., `fileTreeNeedsRebuild`). If any flag is `true`, it means a user has interacted with the UI in a way that requires a visual change (like expanding a folder), so it calls `buildFileTreeUI()` to refresh the entire component's view.

### `void buildFileTreeUI()`

* This is the main UI construction function. Instead of rendering pixels directly, it dynamically builds the entire view by creating and arranging UILO elements (rows, text, buttons, spacers) in a scrollable column. It clears any existing elements and rebuilds the Favorites list and file trees from scratch based on their current state (e.g., which folders are open).

### `void buildFileTreeUIRecursive(...)`

* This private helper function is responsible for generating the indented, tree-like structure of the User Library and VST Plugin sections. It calls itself for each sub-directory, increasing the indentation level to create the visual hierarchy.

---

## Data Persistence

* **Favorites**: The list of favorite item paths is serialized to a local `favorites.json` file using the `nlohmann/json` library. This happens automatically whenever a favorite is added or removed.
* **Directory Paths**: The root paths for the User Library and VST folders are considered global settings and are managed by the main `Application`'s `UIState`. They are persisted in the primary `config.json` file.

---

## Plugin Integration

The inclusion of the `GET_INTERFACE` and `DECLARE_PLUGIN` macros at the end of the file identifies this component as a standard MULO plugin, allowing the main application to load it dynamically at runtime.