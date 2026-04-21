# Topaz IDE

Topaz IDE is a Windows-first Geode-focused IDE scaffold with:

- a native C++20 Win32 host
- a WebView2 workbench
- Monaco editor integration
- Geode/CMake task orchestration
- `mod.json` schema-aware editing

## Build

Prerequisites:

- Visual Studio 2022 Build Tools or Visual Studio 2022
- CMake
- Node.js
- Geode CLI for Geode workflows

Commands:

```powershell
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config RelWithDebInfo
```

The built app is written to:

```text
build/bin/RelWithDebInfo/TopazIDE.exe
```

Installer packaging:

```powershell
cpack -C RelWithDebInfo -G NSIS64 --config build/CPackConfig.cmake
```

Notes:

- `NSIS` must be installed on the build machine for the installer EXE generator.
- If NSIS is unavailable, you can still produce a portable package with `cpack -C RelWithDebInfo -G ZIP --config build/CPackConfig.cmake`.

## Current v1 features

- Open a workspace folder
- Create a new Geode mod scaffold
- Browse and edit files with Monaco
- Save files back to the workspace
- Run `geode build`, `cmake --build`, configure, clean, and custom tasks
- Show logs and parsed build diagnostics
- Validate `mod.json` against a bundled schema
- Check WebView2 runtime readiness and bootstrap it on first launch when missing
- Install/package through CPack for a Windows installer pipeline

## Notes

- The app currently targets Windows only.
- `clangd` is optional and not yet wired as a live language server client.
- Web assets are built from `src/web` and copied beside the native executable.
