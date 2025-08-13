# MULOComponent & Plugin Interface

This header file defines the foundational architecture for creating UI components within the MDAW application. It establishes the **`MULOComponent`** as the abstract base class for all components and specifies the C-level interface (`PluginVTable`) required for the dynamic plugin system, allowing new UI elements to be developed as separate shared libraries and loaded at runtime.

## Responsibilities

* Define a standardized, abstract interface for all UI components.
* Specify the C-ABI (Application Binary Interface) contract for dynamically loaded plugins.
* Provide a wrapper class (`PluginComponentWrapper`) to treat C-style plugins as C++ objects.
* Offer helper macros to simplify the creation of new plugins.

---

## Plugin C Interface

This section defines the low-level, C-compatible interface that allows the main application to communicate with external plugins loaded from shared libraries (`.dll`, `.so`, `.dylib`).

### `PluginVTable`

* This `struct` is the core of the plugin system. It serves as a C-compatible virtual table (vtable) containing a collection of function pointers. A plugin must provide a populated instance of this struct to the host application.
* **Purpose**: It decouples the main application from the internal C++ implementation of a plugin. The application interacts with the plugin solely through these function pointers, ensuring binary compatibility.
* **Key Members:**
    * `void* instance`: An opaque pointer to the plugin's internal class instance.
    * `void (*init)(...)`: A function pointer to initialize the plugin.
    * `void (*update)(...)`: A function pointer called on every frame update.
    * `bool (*handleEvents)(...)`: A function pointer to process user input.
    * `void (*destroy)(...)`: A function pointer to clean up and destroy the plugin instance.
    * `const char* (*getName)(...)`: A function pointer to get the plugin's name.
    * `void* (*getLayout)(...)`: A function pointer to get the plugin's root UI `Container`.

---

## `MULOComponent` Class

This is the abstract base class that all UI components, whether built-in or loaded as plugins, must inherit from. It defines the essential contract for a component's lifecycle and behavior.

### Pure Virtual Functions

These are functions that any concrete component class **must** implement.

#### `virtual void init() = 0;`

* This function is called once to initialize the component, set up its UI layout, and establish initial state.

#### `virtual void update() = 0;`

* This function is called on every frame of the application's main loop, allowing the component to update its logic and visual state.

#### `virtual bool handleEvents() = 0;`

* This function is called during the event handling phase of the main loop, allowing the component to react to mouse and keyboard input.
* **Returns:** `true` if the component handled an event and a UI update should be forced, `false` otherwise.

### Public Virtual Functions

These functions provide default implementations for common behaviors like visibility.

#### `virtual Container* getLayout()`

* Retrieves the root UI layout element for this component.
* **Returns:** A pointer to a `uilo::Container` that holds all other UI elements for this component.

#### Visibility Functions

* `virtual void show()`
* `virtual void hide()`
* `virtual bool isVisible() const`
* `virtual void setVisible(bool visible)`
* `virtual void toggle()`
* These functions control the visibility of the component's layout container.

### Other Key Functions

#### `inline void setAppRef(Application* appRef)`

* Sets a reference to the main `Application` instance. This is a critical step that gives the component access to the audio `Engine` and other global systems.

---

## `PluginComponentWrapper` Class

This class is a vital **adapter** that makes an external, C-style plugin compatible with the application's C++ object-oriented architecture.

* **Purpose**: To wrap a `PluginVTable` and expose it as a standard `MULOComponent`. This allows the `Application` to store and manage external plugins in the same way it manages native, built-in components.
* **Implementation Details**:
    * It inherits from `MULOComponent`.
    * Its constructor takes a `PluginVTable*` provided by a dynamically loaded library.
    * Each of its overridden virtual functions (e.g., `init()`, `update()`, `handleEvents()`) simply calls the corresponding function pointer from the wrapped `plugin` vtable, passing the required `plugin->instance` as the first argument.

---

## Plugin Helper Macros

These C-preprocessor macros are provided to drastically reduce the amount of boilerplate code required to create a valid plugin from a `MULOComponent` subclass.

### `GET_INTERFACE`

* A convenience macro that applies the correct platform-specific keyword (`__declspec(dllexport)` for Windows, `__attribute__((visibility("default"))` for Linux/macOS) to export the main `getPluginInterface` function from the shared library, making it visible to the host application.

### `DECLARE_PLUGIN(ClassName)`

* This is the primary macro used by plugin developers. By adding `DECLARE_PLUGIN(MyComponent)` to a `.cpp` file, it automatically:
    1.  Generates all the C-style wrapper functions (e.g., `plugin_init`, `plugin_update`) that safely cast the `void* instance` and call the corresponding C++ methods on an object of type `ClassName`.
    2.  Generates the required `getPluginInterface()` function, which news an instance of `ClassName`, stores it in a static `PluginVTable`, and returns a pointer to that vtable.