---
Order: 10
description: "Build a folder you can copy to another computer, and turn off the settings that fail."
---
# Publish an app

Publishing collects everything your app needs into one folder that you can copy to another computer. You publish once for
each system and processor.

## Publish for one system

Pass a **runtime identifier** (RID), the short name of a system and processor:

```bash
dotnet publish -c Release -r linux-x64 --self-contained true
```

The files appear in `bin/Release/net11.0/linux-x64/publish/`. Copy the whole folder, not only the program file. Then run
`./HelloRpf` on Linux, or `HelloRpf.exe` on Windows.

| Computer | RID |
| --- | --- |
| Windows, Intel or AMD | `win-x64` |
| Windows, Arm | `win-arm64` |
| Linux, Intel or AMD | `linux-x64` |
| Linux, Arm | `linux-arm64` |
| Mac, Apple silicon | `osx-arm64` |
| Mac, Intel | `osx-x64` |

A Mac app also needs a `-macos` target framework. See [Run on macOS](platforms.md#run-on-macos).

## Choose whether to include .NET

| Setting | What the other computer needs | Choose it when |
| --- | --- | --- |
| `--self-contained true` | Nothing extra from .NET. | You do not know what is installed there. |
| `--self-contained false` | The .NET runtime. | You manage the computers and keep .NET updated. |

A self-contained app carries its own copy of .NET. Publish it again to pick up .NET security fixes.

Neither choice includes system libraries or fonts. A Linux computer still needs the items in
[Run on Linux](platforms.md#run-on-linux).

## Turn off the settings that fail

A portable app cannot be published in these four ways yet. The publish stops with `RPF0011` if any of them is on.

| Setting | What it does |
| --- | --- |
| `PublishAot` | Turns the whole app into machine code. |
| `PublishTrimmed` | Leaves out code the app never uses. |
| `PublishSingleFile` | Packs the app into one file. |
| `PublishReadyToRun` | Turns some code into machine code early, so the app starts sooner. |

If you see `RPF0011` without setting any of them, a shared build file may have turned one on. Turn it off in your app
project:

```xml
<PropertyGroup>
  <PublishAot>false</PublishAot>
  <PublishTrimmed>false</PublishTrimmed>
  <PublishSingleFile>false</PublishSingleFile>
  <PublishReadyToRun>false</PublishReadyToRun>
</PropertyGroup>
```

## Publish the portable backend for Windows

A `net11.0-windows` project with a `win-` RID publishes on Microsoft's WPF. To publish RPF's own runtime instead, say so:

```bash
dotnet publish -c Release -r win-x64 -p:RPFBackend=Portable
```

A plain `net11.0` project always publishes the portable backend.

## Test the result

Run the published app on a clean computer of each system you support. Open a file dialog, play a media file and show a
web page if your app does those things. A missing system library shows up only when the app runs.
