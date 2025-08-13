# Marketplace Component

The `MarketplaceComponent` is a self-contained module that provides a pop-up window for Browse and downloading additional extensions for the application. It operates in its own independent window and connects to an online Google Firebase Firestore database to fetch a dynamic list of available content.

## Responsibilities

* Creates and manages its own independent, borderless window to act as a marketplace interface.
* Connects to a Google Firebase Firestore database to retrieve a list of available extensions.
* Displays the list of extensions with details such as name, author, and version.
* Provides a "download" button for each extension.
* Handles various states of the network request (loading, success, error) and updates the UI to reflect the current status.
* Acts as a modal window, blocking input to the main application while it is open.

---

## Window & UI Lifecycle

### `void show() override`

This method creates and displays the marketplace's separate `sf::RenderWindow`. It centers the new window over the main application and blocks input to the main UI to ensure it behaves like a modal dialog. Upon showing, it also triggers the initial data fetch from the Firebase backend.

### `void hide() override`

This method closes the marketplace window, cleans up its UI resources, and restores input to the main application.

### `void update() override`

This method is called every frame and has two primary roles:
1.  **Visibility Control**: It checks the global `app->uiState.marketplaceShown` flag to determine whether it should open or close its window by calling `show()` or `hide()`.
2.  **Asynchronous Handling**: It polls the status of the asynchronous Firebase data request. When the request completes, this method processes the result and triggers a UI rebuild.

---

## Backend Integration (Firebase)

The component is tightly integrated with Google's Firebase platform to provide a dynamic catalog of extensions.

### `void initFirebase()`

This private method contains the necessary API keys and project options to initialize a connection to the application's Firebase project and its Firestore database.

### `void fetchExtensions()`

This function initiates an asynchronous network request to retrieve all documents from the "extensions" collection in the Firestore database. It immediately sets the component's internal state to `Loading` and updates the UI to reflect this.

### Asynchronous Data Handling

The component uses a `firebase::Future` to manage the network request non-blockingly. The `update()` method checks the future's status on each frame.

* On **success**, it parses the returned documents into a list of `ExtensionData` structs and sets the internal state to `State::Success`.
* On **failure**, it sets the state to `State::Error`.

In both cases, it flags the UI for a rebuild to display the new information.

---

## UI Construction

### `uilo::Container* buildInitialLayout()`

This function is called once when the window is first shown. It creates the static frame of the marketplace UI, including the header title and the footer bar containing the **Refresh** and **Close** buttons.

### `void rebuildExtensionList()`

This function dynamically populates the central, scrollable list area based on the component's current data-fetching state:

* **`State::Loading`**: Displays a "Loading..." text message.
* **`State::Error`**: Displays a "Failed to load extensions." message and a "Retry" button.
* **`State::Success`**: Iterates through the fetched `extensionList` and creates a UI row for each available extension, displaying its name, author, version, and a "download" button.

---

## Plugin Integration

This component is implemented as a standard MULO plugin, using the `GET_INTERFACE` and `DECLARE_PLUGIN` macros, allowing the main application to load it dynamically at runtime.