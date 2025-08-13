# Effect Class

The `Effect` class serves as a high-level wrapper that encapsulates a single audio plugin instance (e.g., a VST, VST3, or AU plugin). It simplifies the entire lifecycle of using a plugin, from loading it from a file to processing real-time audio and managing its graphical editor window.

## Responsibilities

* Loads audio plugins from disk using the JUCE framework.
* Prepares the plugin for real-time audio processing at a given sample rate and buffer size.
* Processes blocks of audio data through the loaded plugin.
* Manages the creation, display, and destruction of the plugin's graphical user interface.
* Provides an interface to get and set the plugin's automatable parameters.
* Allows the effect to be enabled or disabled (bypassed).
* Handles the complex and often error-prone process of plugin destruction.

---

## Core Lifecycle & Processing

These methods manage the fundamental operations of loading and running the plugin.

### `bool loadVST(const std::string& vstPath, double sampleRate)`

* This is the primary method for loading a plugin from a file on disk.
* **Parameters:**
    * `vstPath`: The full file path to the plugin (`.vst3`, `.dll`, etc.).
    * `sampleRate`: The initial sample rate to configure the plugin with.
* **Implementation Details:**
    * It uses JUCE's `AudioPluginFormatManager` to scan the specified file, find a valid plugin description, and create an `AudioPluginInstance`.
    * Upon successful loading, it caches the plugin's name and whether it provides a graphical editor.
    * It includes special handling for DPF (DISTRHO Plugin Framework) plugins.

### `void prepareToPlay(double sampleRate, int bufferSize)`

* Configures the plugin with the audio settings required for playback. This must be called before any audio is processed.
* **Parameters:**
    * `sampleRate`: The audio device's sample rate (e.g., 44100.0).
    * `bufferSize`: The number of samples in each audio block.
* **Implementation Details:**
    * It attempts to configure the plugin's input and output buses to a standard stereo layout, which is the most common configuration for effects.

### `void processAudio(juce::AudioBuffer<float>& buffer)`

* This is the main real-time audio processing function. It should be called from a high-priority audio thread.
* **Parameters:**
    * `buffer`: The `juce::AudioBuffer` containing the audio data to be processed in-place.
* **Implementation Details:**
    * If the `Effect` is enabled, it calls the underlying plugin's `processBlock` method.
    * It contains crucial safety logic to handle channel mismatches. If the input buffer's channel count differs from what the plugin expects, it uses a temporary, correctly-sized buffer to prevent crashes.

---

## Editor Window Management

These functions manage the plugin's graphical user interface.

### `void openWindow()`

* Displays the plugin's graphical editor in a new window.
* **Implementation Details:**
    * It first checks if the plugin has a cached editor.
    * If the window already exists but is hidden, it simply makes it visible and brings it to the front.
    * If no window exists, it creates a new `VSTEditorWindow`.
    * **Thread Safety**: This function is safe to call from any thread. If it's not on the main GUI thread (the "message thread"), it will automatically re-queue itself to run on the correct thread, preventing GUI-related errors and crashes.

### `void closeWindow()`

* Hides the plugin's editor window. The window is not destroyed, allowing it to be reopened quickly.

### `bool hasEditor() const`

* Checks if the loaded plugin provides a graphical editor.
* **Returns:** `true` if an editor is available, `false` otherwise.

---

## Parameter & State Control

These methods allow for interacting with the plugin's internal state.

### `void setParameter(int index, float value)`

* Sets the value of one of the plugin's automatable parameters.
* **Parameters:**
    * `index`: The zero-based index of the parameter.
    * `value`: The new value, typically in a normalized range (e.g., 0.0 to 1.0).

### `float getParameter(int index) const`

* Retrieves the current value of a specific parameter.
* **Returns:** The parameter's current value.

### `int getNumParameters() const`

* Gets the total number of automatable parameters exposed by the plugin.

### `void enable() / void disable() / bool enabled() const`

* A set of functions to control whether the effect is active. When disabled, the `processAudio` method will simply do nothing, effectively bypassing the plugin.

---

## Destructor

### `Effect::~Effect()`

* The destructor for the `Effect` class, responsible for cleaning up the plugin instance.
* **Implementation Details:**
    * It first ensures the editor window is closed and destroyed.
    * It then attempts to gracefully release the plugin's internal resources by calling `releaseResources()`.
* **Note:** The destructor intentionally leaks the memory of the `juce::AudioPluginInstance` by calling `plugin.release()` instead of `plugin.reset()`. This is a deliberate workaround to prevent application crashes. Many audio plugins are not robustly designed and can cause fatal errors when their memory is deallocated, especially during application shutdown. Leaking the memory is a common and pragmatic solution to this industry-wide problem.