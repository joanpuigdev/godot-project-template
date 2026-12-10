# Agent guidance

This is a minimal Godot 4.x project. Keep changes focused and preserve its portability.

## Conventions

- Group game content by functionality under `features/`; keep a feature's related scenes, scripts, and resources together.
- Keep project startup and genuinely shared foundation code under `core/`.
- Use `snake_case` for files and GDScript identifiers.
- Use tabs for GDScript indentation.
- Prefer Godot features already included in the engine; avoid adding dependencies without a clear need.
- Do not commit generated `.godot/` data, export builds, credentials, or machine-specific paths.

Before editing, inspect the relevant scene, script, or project setting. After a meaningful change, run the focused Godot check when available and report what was actually checked.
