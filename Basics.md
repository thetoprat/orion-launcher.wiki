# Creating and Submitting Mods for Orion Launcher

This page outlines the structure required for mods compatible with the Orion Launcher and the process for submitting them to the official mod list.

---

## The `.orionmod` File Format

The Orion Launcher uses a custom file format called `.orionmod`. This is simply a standard ZIP archive renamed to have the `.orionmod` extension. Inside this archive, your mod files must be organized into a specific directory structure.

---

## Directory Explanations

### `mod.json` (Required)

Must be located at the root of the archive.

Contains metadata about your mod (name, version, description, etc.). See details below.

---

### `paks/` (Optional)

Place all your mod's Unreal Engine pakchunk-related files (`.pak`, `.ucas`, `.utoc`, etc.) directly inside this folder.

Do not create subdirectories within `paks/`.

Files in this directory will be copied directly into the game's `TheIsle/Content/Paks` directory during launch if the mod is enabled.

---

### `source/` (Optional)

Place any `.dll` files that need to be injected into the game process here.

Do not create subdirectories within `source/`.

DLLs in this folder will be extracted to a temporary location and injected via Frida (using `LoadLibraryW`) after the game client starts if the mod is enabled.

---

### `assets/` (Optional but Recommended)

Place images related to your mod here, primarily the icon.

The icon file should ideally be square (e.g., `256x256` or `512x512`). Supported formats include `.png`, `.jpg`, `.jpeg`, `.webp`.

Reference the icon's path within this `assets/` folder in your `mod.json` (see `iconUrl` below).

---

## The `mod.json` Manifest File

This JSON file is crucial. It tells the launcher about your mod.

### Example `mod.json`

```json
{
  "modname": "Omniraptor Enhanced Speed",
  "modversion": "1.0.1",
  "gameversion": "Update 7.5",
  "description": "Increases the Omniraptor's sprint speed slightly.",
  "iconUrl": "assets/icon.png"
}
