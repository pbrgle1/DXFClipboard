# DXFClipboard — Plug-in for Rhino 8 and Rhino 9

Adds the command **`CopyAsDXF`**, which exports selected curves and points
as DXF text and places it directly on the Windows clipboard, and
**`CopyAsDXFSettings`** to choose the DXF export options.

One build works in both Rhino 8 and Rhino 9 (Windows).

---

## Install

### Package Manager (recommended)
In Rhino 8 or Rhino 9 run `PackageManager`, search for **DXFclipboard**,
install it and restart Rhino.

### Method A — Drag & Drop
Drag `DXFClipboard.rhp` onto an open Rhino viewport.

### Method B — PlugInManager
`Rhino menu → Tools → Plug-in Manager → Install…` → select `DXFClipboard.rhp`.

### Method C — Startup (permanent)
Copy `DXFClipboard.rhp` to a folder and add it in:
`Rhino Options → Plug-ins → Install → always load at startup`.

---

## Usage

1. Select curves and/or points in the Rhino viewport.
2. Run `CopyAsDXF` (type in command line, or bind to **Ctrl+Shift+C**).
3. Paste the DXF text anywhere (UE5 importer, text editor, etc.).

### Keyboard Shortcut
`Rhino Options → Keyboard` → add shortcut:
- Key: `Ctrl+Shift+C`
- Command: `CopyAsDXF`

---

## DXF Export Settings

| Setting | Value | Meaning |
|---------|-------|---------|
| `FileVersion` | AC2013 | AutoCAD 2013 (R19), widely compatible |
| `ExportLinesAs` | 0 | Lines → LINE entities |
| `ExportArcsAs` | 1 | Arcs → ARC entities |
| `ExportSplinesAs` | 4 | Splines → SPLINE entities |
| `ExportPolylinesAs` | 3 | Polylines → LWPOLYLINE |
| `ExportPolycurvesAs` | 4 | Polycurves → SPLINE entities |
| `ExportMeshesAs` | 6 | Meshes as-is |
| `ExportSurfacesAs` | 5 | Surfaces as NURBS |
| `MaxAngle` | 1° | Tessellation quality |
| `FlattenHierarchy` | false | Preserve layer hierarchy |
| `UseFullLayerPath` | true | Full layer path in DXF |

---

## Temp File

The plugin writes a temporary file to:
```
C:\ProgramData\RhinoDXFTemp\rhino_dxf_<guid>.dxf
```
This path is used to avoid issues with spaces or non-ASCII characters in user
profile paths. The file is deleted immediately after the clipboard copy.

---

## Known Pitfalls

| Issue | Cause | Fix applied |
|-------|-------|-------------|
| `RunScript("-_Export …")` fails silently | Rhino command runner restrictions inside plugin commands | Use `FileDwg.WriteFile()` directly |
| `Environment` ambiguity | `Rhino.DocObjects.Environment` vs `System.Environment` | Aliased as `SysEnv` in source |
| `.rhp` locked during build | Rhino holds the file open | Close Rhino before rebuilding |
| "application initialization failed" in Rhino 9 (1.0.6) | The plug-in had no assembly GUID, so Rhino could not give it a settings store | GUID added in 1.0.7 |
| Clipboard STA requirement | COM clipboard needs STA thread | Dedicated STA thread used for clipboard write |

---

## Versions

| Version | Notes |
|---------|-------|
| 1.0.7 | Loads in Rhino 9. Settings from `CopyAsDXFSettings` are now remembered between sessions. Installs on every Rhino 8 (1.0.6 needed 8.28 or later). |
| 1.0.6 | Rhino 8 only. |

---

## Build from source

Needs the .NET SDK (8 or later). RhinoCommon comes from NuGet, so Rhino does
not have to be installed to build.

```bash
dotnet build DXFClipboard/DXFClipboard.csproj -c Release
```

The output is `DXFClipboard\bin\Release\net7.0-windows\DXFClipboard.rhp`.
The project targets `net7.0` and RhinoCommon 8.0 on purpose: that one build
loads in every Rhino 8 and in Rhino 9.

```
DXFClipboard.sln
└─ DXFClipboard/
   ├─ DXFClipboard.csproj            — net7.0-windows, output .rhp
   ├─ DXFClipboardPlugin.cs          — PlugIn entry point
   ├─ DxfExportSettings.cs           — Export options, saved between sessions
   ├─ CopyAsDXFCommand.cs            — CopyAsDXF
   └─ CopyAsDXFSettingsCommand.cs    — CopyAsDXFSettings
```
