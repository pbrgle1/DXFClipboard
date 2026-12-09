# DXFClipboard - Rhino Plugin

## Project Overview
Plug-in for Rhino 8 and Rhino 9 (one build serves both) that copies selected curves and points as DXF text to the Windows clipboard. Published to the Rhino Package Manager as `DXFclipboard`.

**Commands:**
- `CopyAsDXF` — select curves/points, copies DXF to clipboard
- `CopyAsDXFSettings` — configure DXF export options (persists across sessions)

## Project Structure
```
DXFClipboard/
├── DXFClipboard.sln              # VS 2022 solution
├── DXFClipboard/
│   ├── DXFClipboard.csproj       # .NET 7.0-windows, NuGet RhinoCommon 8.0, outputs .rhp
│   ├── DXFClipboardPlugin.cs     # Plugin entry point (assembly GUID), holds ExportSettings
│   ├── DxfExportSettings.cs      # Settings class: load/save/defaults/BuildWriteOptions
│   ├── CopyAsDXFCommand.cs       # Main command: CopyAsDXF
│   └── CopyAsDXFSettingsCommand.cs # Settings command: CopyAsDXFSettings
├── dist/
│   ├── manifest.yml              # Yak package manifest
│   ├── icon.png                  # Package icon
│   ├── DXFClipboard.rhp          # Built plugin (copied here before packaging)
│   └── *.yak                     # Built yak packages
├── README.md
└── LICENSE                       # MIT
```

## Architecture
- `DxfExportSettings` owns all 24 DXF export properties with defaults, persistence via `PersistentSettings` (int storage for enums), and `BuildWriteOptions()` to create `FileDwgWriteOptions`
- `DXFClipboardPlugin.ExportSettings` is the singleton settings instance, loaded lazily on first access
- `CopyAsDXFCommand` calls `ExportSettings.BuildWriteOptions()` — no hardcoded values
- `CopyAsDXFSettingsCommand` uses `GetOption` with sub-menus (General/Curves/Reset), saves on Enter, cancels on Escape
- Settings stored as int (enums), bool, double via `PersistentSettings.SetInteger`/`SetBool`/`SetDouble`

## Build
```bash
dotnet build DXFClipboard/DXFClipboard.csproj -c Release
```
RhinoCommon comes from NuGet (8.0.23304.9001), so no Rhino path is needed. Output goes to `DXFClipboard/bin/Release/net7.0-windows/DXFClipboard.rhp`.

## Package & Publish to Rhino Package Manager
1. Bump the version in **both** `DXFClipboard/DXFClipboard.csproj` (`<Version>`) and `dist/manifest.yml`
2. Build, then copy the built `.rhp` to `dist/`:
   ```bash
   cp DXFClipboard/bin/Release/net7.0-windows/DXFClipboard.rhp dist/
   ```
3. Build yak package from `dist/`:
   ```bash
   cd dist && "C:/Program Files/Rhino 8/System/Yak.exe" build --platform win
   ```
   The file must come out as `dxfclipboard-<version>-rh8_0-win.yak`. Any other tag than `rh8_0` means the RhinoCommon reference changed.
4. Test that exact package in Rhino 8 and Rhino 9 before pushing. Yak installs from a local folder:
   ```bash
   "C:/Program Files/Rhino 9/System/Yak.exe" install --source "<full path to dist>" DXFclipboard <version>
   "C:/Program Files/Rhino 8/System/Yak.exe" install --source "<full path to dist>" DXFclipboard <version>
   ```
5. Push:
   ```bash
   "C:/Program Files/Rhino 8/System/Yak.exe" push dxfclipboard-<version>-rh8_0-win.yak
   ```
   Requires being logged in (`yak login`).

## Key Details
- **Package name on yak**: `DXFclipboard` (note casing)
- **Target framework**: net7.0-windows. Don't raise it: Rhino 8 (.NET 7/8/10) and Rhino 9 (.NET 10) both load a net7.0 build
- **Rhino references**: NuGet `RhinoCommon` 8.0.23304.9001 with `ExcludeAssets="runtime"`. Don't reference a local RhinoCommon.dll (1.0.6 did, which tagged the package `rh8_28`) and don't raise it to 9.x (Rhino 9 only)
- **Assembly GUID**: `AAECB5DE-8E94-431B-BA63-4E873BBB8028` in `DXFClipboardPlugin.cs`. Never change it. Versions up to 1.0.6 had none: the plug-in ID was all zeros and `PlugIn.Settings` was null, so Rhino 9 refused to load it ("application initialization failed") and Rhino 8 never saved its settings
- **Command visibility**: Do NOT use `[CommandStyle(Style.Hidden)]` — it prevents commands from appearing in Rhino's autocomplete
- **Temp directory**: `C:\ProgramData\RhinoDXFTemp` (avoids path issues with user profiles)
- **Clipboard**: Uses STA thread for clipboard access
