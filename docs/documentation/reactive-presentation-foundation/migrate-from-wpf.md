---
Order: 3
description: "Move a WPF project to RPF, then try it on Linux and macOS."
---
# Migrate a WPF app

Moving a WPF project to RPF starts with one line: the SDK. Your XAML, code-behind and namespaces stay as they are. On
Windows, the project keeps running on Microsoft's WPF until you ask for RPF's own runtime, so you can move in small steps.

Move your control libraries first, then the app.

## Change the SDK

A WPF project usually starts like this:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net11.0-windows</TargetFramework>
    <UseWPF>true</UseWPF>
  </PropertyGroup>
</Project>
```

/// steps
1. **Change the first line and turn on `ImplicitUsings`.** Keep `UseWPF` and the `-windows` ending. Replace `VERSION`
    with your RPF version. [Installation](installation.md) explains where it comes from.

    ```xml
    <Project Sdk="ReactiveUI.RPF.Sdk/VERSION">
      <PropertyGroup>
        <OutputType>WinExe</OutputType>
        <TargetFramework>net11.0-windows</TargetFramework>
        <UseWPF>true</UseWPF>
        <ImplicitUsings>enable</ImplicitUsings>
      </PropertyGroup>
    </Project>
    ```

2. **Run it on Microsoft's WPF.** On Windows this is the default for a `-windows` project. The app should behave as
    before.

    ```bash
    dotnet run
    ```

3. **Run it on RPF's runtime.** Fix what the build reports, then try each screen.

    ```bash
    dotnet run -p:RPFBackend=Portable
    ```

4. **Try the other systems.** On Linux, `dotnet run` picks the portable backend by itself. A Mac needs a different
    target framework. See [Platforms](platforms.md).
///

`ImplicitUsings` adds `using` lines such as `System.IO` to every file. If a name such as `Path` becomes ambiguous, write
its full name.

## Fix what the build reports

The portable XAML compiler accepts a set list of elements and attributes, and is stricter in a few places.

| Your project has | What you see | What to do |
| --- | --- | --- |
| An element or attribute the compiler does not accept | `RPF1001`, with the file and line | Create it in C#. See [XAML](xaml.md#create-the-other-elements-in-c). |
| Code-behind with no base class | C# errors about missing members | Write the base class, such as `: Window`. |
| `x:FieldModifier` or `x:ClassModifier` | `RPF1001` | Remove the attribute. |
| `internal partial class` in code-behind | A C# error about access modifiers | Make the class `public`. |
| Your own `Main` method | `CS0017`, more than one entry point | Remove it, or set `StartupObject`. |

## Replace what depends on Windows

Some WPF types wrap something only Windows has. Look for these before you move to Linux or macOS:

| Look for | What to do |
| --- | --- |
| `HwndHost`, `HwndSource`, `WindowInteropHelper` and window messages | Move the code into a Windows-only part of your app. |
| `WindowsFormsHost` and `UseWindowsForms` | Remove them, or keep them in the Windows build. |
| `D3DImage` | Show the image another way in the portable build. |
| `WebBrowser.Document` and `ObjectForScripting` | Keep them out of shared code. |
| `DllImport` or `LibraryImport` calls to Windows libraries | Guard them with `OperatingSystem.IsWindows()`. |
| NuGet packages that need Windows | Find one that works everywhere, or reference it in the Windows build only. |

An interface keeps this tidy. Only one small class then knows about Windows, and your view models stay shared.

```csharp
public interface IWindowFlasher
{
    void Flash(Window window);
}

public sealed class NullWindowFlasher : IWindowFlasher
{
    public void Flash(Window window)
    {
    }
}
```

Put the Windows version in a project that only Windows builds reference. Pass in `NullWindowFlasher` everywhere else.
[Choose a backend](backends.md#keep-code-for-one-backend-apart) shows how to leave a file or package out of one build.

## Move your control libraries

Change the SDK of each library the same way. A library does not need `OutputType` or `ImplicitUsings`.

```xml
<Project Sdk="ReactiveUI.RPF.Sdk/VERSION">
  <PropertyGroup>
    <TargetFramework>net11.0-windows</TargetFramework>
    <UseWPF>true</UseWPF>
  </PropertyGroup>
</Project>
```

A library and the app that uses it must be built for the same backend.
[Switch your libraries too](backends.md#switch-your-libraries-too) shows how to keep them together.

## Use third-party controls

A control library that someone else compiled for WPF might not work in a portable build. Try these in order:

1. If its source is available, build it with the RPF SDK.
2. If you have only the `.dll`, reference it as usual and test each screen that uses it. RPF can load some compiled WPF
   libraries, but this support is partial.
3. If it fails, replace it or keep those screens in the Windows build.

RPF's page on
[precompiled WPF assemblies](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/platform/precompiled-wpf-assemblies.md)
explains what loads and why.

## Before you ship

- Test the screens your users rely on, on each system. The portable backend does not match WPF in every case.
- Turn off trimming, Native AOT, single-file and ReadyToRun publishing. See [Publish an app](publishing.md).
- Add the `RPF.Ribbon` package if you use the Ribbon. The SDK does not add it.
- If only the portable build misbehaves, run the same screen on `WindowsWpf` and
  [report the difference](https://github.com/reactiveui/ReactivePresentationFoundation/issues/new/choose) with a small
  project that shows it.
