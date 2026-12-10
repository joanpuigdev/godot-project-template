# Godot Project Template

A personal, minimal starting point for Godot 4.x projects. Files are grouped by functionality: each feature can keep its scenes, scripts, and resources together. Add folders as the project grows.

## Start

1. Open `project.godot` in Godot 4.x.
2. Press **F5** to run the sample project in `core/`.
3. Rename the project in Project Settings and replace the sample scene when you're ready.

Git and text formatting are configured in `.gitignore`, `.gitattributes`, and `.editorconfig`.

## Structure

- `core/` — project entry point and shared foundation.
- `assets/` — shared resources grouped by type, such as audio, fonts, materials, models, textures, and UI.
- `features/` — game features grouped by function. Each feature can contain its own scenes, scripts, and resources.

Feature folders start empty. Create a folder when that feature is introduced; for example, `features/player/` can contain the player scene and its script together.

## License

This template is available under the [MIT License](LICENSE).
