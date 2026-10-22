
The accessible Project Settings window allows you to configure essential Unity project settings using your keyboard and NVDA.

This version provides access to Player Settings, Tags, Sorting Layers and Layers.

## Opening Project Settings

Open the Project Settings window in Unity Access.

Two categories are available:

- **Player**
- **Tags and Layers**

Use the arrow keys to navigate the category list and press **Enter** to open a category.

## Player Settings

Player Settings control how your game is identified, displayed and launched.

This version focuses on Windows standalone development.

### General Settings

You can edit the following properties:

- **Company Name:** The name of the company or developer responsible for the game.
- **Product Name:** The name of your game.
- **Version:** The version number of your application.
- **Default Icon:** The icon associated with your game.

### Changing the Default Icon

1. Navigate to **Default Icon**.
2. Open the accessible Object Selector.
3. Select a compatible icon asset from your project.
4. Apply the selection.

## Windows Player Settings

The Windows settings section controls how your game behaves when launched.

### Resolution and Presentation

The following settings are available:

**Run In Background**

Controls whether the game continues running when its window is not in focus.

**Fullscreen Mode**

Controls how your game is displayed, such as fullscreen or windowed mode.

**Default Is Native Resolution**

Allows the game to use the display's native resolution where supported.

**Default Screen Width**

Sets the initial width of the game window in pixels when applicable.

**Default Screen Height**

Sets the initial height of the game window in pixels when applicable.

**Resizable Window**

Controls whether the player can resize the game window.

### Changing Display Settings

1. Open **Player**.
2. Navigate to the Windows settings section.
3. Locate **Resolution and Presentation**.
4. Change the required settings.

Some options depend on the selected Fullscreen Mode.

For example, Default Screen Width and Default Screen Height are relevant when the game is running in Windowed mode.

Unity Access updates the available controls when Fullscreen Mode changes.

## Tags and Layers

The Tags and Layers category allows you to manage the tags, sorting layers and layers used throughout your Unity project.

### Tags

Tags are used to identify GameObjects.

For example, you might create tags named `Player`, `Enemy` or `Collectible`.

The Tags section displays all existing tags.

You can:

- View existing tags.
- Add new tags.
- Remove custom tags.

#### Adding a Tag

1. Open **Tags and Layers**.
2. Select **Tags**.
3. Choose the option to add a tag.
4. Enter the tag name.

#### Removing a Tag

1. Select the custom tag you want to remove.
2. Choose the remove option.
3. Confirm the deletion.

Existing tags cannot be renamed.

To assign a tag to an individual GameObject, use the Unity Access Inspector.

### Sorting Layers

Sorting Layers control the order in which supported objects, such as 2D sprites, are rendered.

For example, a game might contain:

- Background
- Characters
- Foreground

The Sorting Layers section allows you to:

- View existing Sorting Layers.
- Add a Sorting Layer.
- Rename a Sorting Layer where permitted.
- Remove a Sorting Layer where permitted.
- Move a Sorting Layer up.
- Move a Sorting Layer down.

### Layers

Layers are used to organise GameObjects and can affect systems such as rendering and physics.

Unity provides 32 layer slots, including built-in and user-defined layers.

The Layers section allows you to:

- View all available layers.
- Name available user layer slots.
- Edit permitted user layer names.

Unity's protected built-in layers cannot be renamed.

To assign a layer to a particular GameObject, use the Unity Access Inspector.

## Changing Settings

When you change a setting, Unity Access validates the entered value.

If the value is valid, the setting is updated.

If Unity rejects the value, Unity Access reports an error and preserves the previous valid value.

## Current Limitations

This version provides essential project configuration for Windows development.

The following settings are not currently available:

- Audio
- Graphics
- Physics and Physics 2D
- Input Manager
- Quality
- Time
- Advanced Player Settings
- Non-Windows Player Settings

Other categories may be added in future updates.