# newgame

A Unity game. The Unity project lives at the root of this repository.

## First-time setup

The repository has no Unity project in it yet. To add one:

1. Install [Git LFS](https://git-lfs.com) and run `git lfs install` once on your computer. Art, audio and models are stored with it.
2. Clone this repository.
3. In Unity Hub, create a new project **in a different folder**, with the Unity version and template you want. Close Unity when it has opened.
4. Copy from the new project into this repository:
   - the whole `Packages` folder
   - the whole `ProjectSettings` folder
   - everything **inside** `Assets`, into this repository's `Assets` folder (don't replace the folder itself)
5. In Unity Hub, choose to add a project from disk and pick this repository's folder. Open it once so that Unity creates its `.meta` files.
6. Commit everything and push. You can then delete the project from step 3.

Delete this section once that is done.

## Layout

| Folder | What goes in it |
| --- | --- |
| `Assets/_Project/` | Everything made for this game |
| `Assets/_Project/Art` | Sprites, textures, models, animations |
| `Assets/_Project/Audio` | Music and sound effects |
| `Assets/_Project/Materials` | Materials and shaders |
| `Assets/_Project/Prefabs` | Prefabs |
| `Assets/_Project/Scenes` | Scenes |
| `Assets/_Project/Scripts` | C# code |
| `Assets/_Project/Settings` | Input actions, ScriptableObjects, other settings assets |
| `Assets/_Project/UI` | Menus and HUD |
| `Packages/` | Unity package list (added in setup) |
| `ProjectSettings/` | Unity project settings, including the Unity version (added in setup) |

Third-party assets go directly under `Assets/`, outside `_Project`, so they stay separate from the game's own files.

## Working in the repository

- Commit each asset together with its `.meta` file. Unity loses references without it.
- Move and rename assets inside Unity, not in the file explorer, so the `.meta` file moves too.
- Don't commit `Library`, `Temp`, `Logs` or builds. `.gitignore` already leaves them out.
