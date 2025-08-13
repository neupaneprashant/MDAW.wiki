# FXRack Component

The `FXRack` is a UI component that displays the chain of audio effects for the currently selected track. It provides a visual representation of the effects list in a horizontally scrollable rack, allowing users to see and interact with each effect individually.

## Responsibilities

* Automatically update its view to show the effects of the currently selected track.
* Display each effect as a distinct "card" in a horizontally scrollable list.
* Provide a button on each card to enable or disable (bypass) the corresponding effect.
* Provide a button to remove an effect from the track's chain.
* Allow the user to open an effect's graphical editor window by clicking its card.

---

## UI and Interaction

* **Main View**: The component consists of a horizontally scrollable row that contains a card for each effect on the selected track. If the number of effects exceeds the visible space, the user can scroll to see them all.
* **Effect Card**: Each card provides a summary of an effect and several interaction points:
    * **Enable/Bypass Button**: A colored square that toggles the effect's processing on and off. Its color changes to indicate the current state (e.g., a brighter color for enabled, a muted color for disabled).
    * **Delete Button**: A button that permanently removes the effect from the track.
    * **Open Editor**: Clicking anywhere on the main body of an effect's card will open that plugin's graphical editor window.

---

## Core Implementation

### `void init() override`

* This method sets up the component's main layout upon initialization. It creates a `column` that contains the horizontally `ScrollableRow` where the individual effect cards will be displayed.

### `bool handleEvents() override`

* This is the core logic loop that keeps the UI synchronized with the application's state.
* **Implementation Details**: On every frame, this function checks two conditions:
    1.  Has the selected track changed?
    2.  Has the number of effects on the selected track changed?

    If either of these is true, it means the displayed effect rack is out of date, and it triggers a full UI rebuild by calling the `rebuildUI()` method.

### `void rebuildUI()`

* This function dynamically constructs the visual effect chain. It first clears the scrollable row of all existing effect cards. Then, it iterates through the currently selected track's list of effects and creates a new UI card for each one by calling the `effectRow()` helper function.

### `Row* effectRow(...)`

* This is a private helper function that acts as a factory for creating the UI of a single effect card. It constructs the card's layout, displays the effect's name, and creates the **Enable/Bypass** and **Delete** buttons, wiring up their respective `onLClick` lambda functions to perform the desired actions.

---

## Plugin Integration

The `GET_INTERFACE` and `DECLARE_PLUGIN` macros at the end of the file identify `FXRack` as a standard MULO plugin. This allows it to be discovered and loaded dynamically by the main application at runtime.