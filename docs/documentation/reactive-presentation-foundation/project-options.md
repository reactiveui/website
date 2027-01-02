---
Order: 11
description: "Look up the settings that the RPF SDK reads from your project file."
---
# Project options

The RPF SDK reads its settings from your project file. Put a property in a `PropertyGroup`, or pass it on the command
line with `-p:Name=Value`.

Most apps need only these four:

```xml
<PropertyGroup>
  <OutputType>WinExe</OutputType>
  <TargetFramework>net11.0</TargetFramework>
  <UseWPF>true</UseWPF>
  <ImplicitUsings>enable</ImplicitUsings>
</PropertyGroup>
```

| Property | What it does |
| --- | --- |
| `OutputType` | `WinExe` or `Exe` makes an app. `Library` makes a control library. |
| `TargetFramework` | Picks the .NET version: `net10.0` or `net11.0`, with `-windows` or `-macos` if you need it. |
| `UseWPF` | Turns on XAML and adds the UI packages. |
| `ImplicitUsings` | Adds common `using` lines. Every portable app needs it. |

## Choose the backend and features

| Property | Default | What it does |
| --- | --- | --- |
| `RPFBackend` | Chosen by the SDK | `Portable` or `WindowsWpf`. See [Choose a backend](backends.md). |
| `RPFEnableMedia` | `true` | Audio and video in a portable app. |
| `RPFEnableViewport3D` | `true` | 3D drawing in a portable app. |
| `RPFEnableWebBrowser` | `true` | The `WebBrowser` control in a portable app. You supply the engine. |
| `RPFEnableLinuxDbus` | Off | Messages between programs on Linux, over D-Bus. |
| `RPFEnableLinuxAtSpi` | Off | Screen reader support on Linux. Your code must also start it. |
| `ApplicationIcon` | The RPF icon | The `.ico` file for your program. |
| `RPFVersion` | The SDK's version | The version of the packages the SDK adds. Leave it alone to keep versions matched. |

The two Linux options need the portable backend.

## Add items for one backend

| Item | What it does |
| --- | --- |
| `RPFPortablePackageReference` | Adds a package to portable builds only. |
| `RPFWindowsPackageReference` | Adds a package to `WindowsWpf` builds only. |
| `Page` | Adds a XAML file from outside the project folder. Give it a `Link`. |
| `SplashScreen` | Shows a picture while the app starts. |

If you already have a plain `PackageReference` to the same package, remove it. The two RPF items add a package. They do
not replace one.

## Set environment variables

These change how a portable app runs, without a new build.

| Variable | What it does |
| --- | --- |
| `RPF_RENDERER` | `cpu` skips the graphics card. `gpu` also accepts a software graphics driver. |
| `RPF_FONT_PATH` | Names the font file for regular text. |
| `RPF_DESKTOP_FILE_ID` | Names your app's `.desktop` file on Linux, for taskbar progress. |
| `RPF_SERVO_ENGINE_PATH` | Gives the full path of the web engine library. |
| `CUPS_SERVER` | Picks the print server on Linux and macOS. |

RPF's [full list of options](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/getting-started/project-options.md)
adds the less common properties, native file settings and run-time switches.
