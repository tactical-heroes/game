# Tactical Heroes

Tactical Heroes is a Unity 7 cross-platform turn-based strategy game with
multiplayer, inspired by classic Heroes of Might and Magic V-style gameplay.

The project targets Windows, Linux, macOS, Android, and iOS. It is built as one
Unity application composed from feature-first local packages.

## Status

The game is in active development. Architecture, package layout, UI rules, and
technology choices are documented in the `docs/` folder.

## Technology Stack

Core technologies:

* Unity 7
* C# 14 and .NET 10
* UI Toolkit
* MVVM
* VContainer
* MessagePipe
* Addressables
* UniTask
* R3
* PrimeTween
* NuGetForUnity
* SQLite via gilzoide sqlite-net

See `docs/technology-stack.md` for the approved stack and detailed links.

## Requirements

Recommended editor version:

```text
Unity 7000.0.0a22
```

Windows builds use CoreCLR by default. Android builds use IL2CPP and require
Android 8.0 (API level 26) or later.

Repository setup expects:

* Git LFS for binary assets.
* Unity Package Manager to restore Unity packages.
* NuGetForUnity to restore NuGet packages from `Assets/packages.config`.

## Getting Started

1. Clone the repository.
2. Make sure Git LFS files are pulled.
3. Open the project folder in the Unity Editor version listed above.
4. Let Unity restore packages and import assets.
5. Open the bootstrap scene or the relevant development scene.

## Documentation

Start with:

| Topic             | Document                              |
| ----------------- | ------------------------------------- |
| Technology stack  | docs/technology-stack.md              |
| Dependency rules  | docs/architecture/dependency-rules.md |
| Project structure | docs/conventions/project-structure.md |
| UI Toolkit        | docs/unity/ui-toolkit.md              |
| Storage           | docs/unity/storage.md                 |

## License

This project is licensed under the Apache License 2.0. See `LICENSE`.
