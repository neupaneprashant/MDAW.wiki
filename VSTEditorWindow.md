## `VSTEditorWindow` Class

The `VSTEditorWindow` is a specialized `juce::DocumentWindow` designed to host and display the graphical user interface (GUI) of an audio plugin, such as a VST, Audio Unit, or AAX. It acts as a top-level window that provides standard window controls (like close and minimize buttons) for the plugin's editor component.

### Responsibilities

* Manages the lifecycle and display of a plugin's GUI.
* Acts as a container for the `juce::AudioProcessorEditor` component.
* Provides a way to handle the window's close event, which can be customized with a callback function.
* Offers a method to manually force a repaint of the editor content.

***

### Public Methods

#### `VSTEditorWindow(const juce::String& name, juce::AudioProcessor* processor, std::function<void()> onClose = nullptr);`
* **Constructor:** Creates a new `VSTEditorWindow`.
    * `name`: The title to be displayed in the window's title bar.
    * `processor`: A pointer to the `juce::AudioProcessor` whose editor will be hosted. The constructor automatically creates and sets the processor's editor as the window's content component.
    * `onClose`: An optional `std::function` callback that will be executed when the window's close button is pressed. This is useful for notifying the parent application that the window is being closed.

#### `~VSTEditorWindow() override;`
* **Destructor:** Ensures that the plugin's editor component is properly destroyed and removed when the window is closed.

#### `void closeButtonPressed() override;`
* **Overrides** `juce::DocumentWindow::closeButtonPressed`. This method is called when the user clicks the close button on the window's title bar. It first calls the `closeCallback` if one was provided during construction and then deletes the window.

#### `void forceRefresh();`
* A utility method to manually trigger a repaint of both the `VSTEditorWindow` and its hosted plugin editor component. This can be useful for resolving visual artifacts or ensuring the GUI updates correctly after certain state changes.

***

### Private Members

#### `juce::AudioProcessor* vstProcessor;`
* A raw pointer to the `juce::AudioProcessor` instance whose GUI is being displayed. This is not a managed pointer; the `VSTEditorWindow` does not own the processor.

#### `std::function<void()> closeCallback;`
* The callback function to be executed when the window's close button is pressed. It provides a way for external code to react to the window being closed.