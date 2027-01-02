---
Order: 2
description: "Install .NET, get the RPF packages and name the SDK in your project."
---
# Installation

An RPF project names a different SDK on its first line. That SDK compiles your XAML and adds the packages your app
needs. To get there you install .NET, tell NuGet where the RPF packages are, then name the SDK.

## Install .NET

| Install | Why you need it |
| --- | --- |
| .NET 11 SDK | It builds and runs your project. |
| .NET 10 runtime | RPF's XAML compiler runs on .NET 10. A newer runtime does not replace it. |

Check what you have:

```bash
dotnet --version
dotnet --list-runtimes
```

The list must include a line that starts with `Microsoft.NETCore.App 10.`.

Linux and macOS need a little more. Follow [Run on Linux](platforms.md#run-on-linux) or
[Run on macOS](platforms.md#run-on-macos) as well.

## Get the packages

!!! warning

    You cannot install RPF from nuget.org yet. Version 1.0.0 is only partly published there. It has no SDK package, and
    some of its packages depend on others that are missing. Build the packages from source until a complete release is
    available.

/// steps
1. **Clone the repository.** Take the full history, because the build reads it.

    ```bash
    git clone https://github.com/reactiveui/ReactivePresentationFoundation.git
    cd ReactivePresentationFoundation
    ```

2. **Build the packages.** This can take a long time. The packages appear in `artifacts/packages`.

    ```bash
    dotnet run tools/Build.cs -- pack
    ```

3. **Note the version.** It is the part of each file name after the package name. For example,
    `ReactiveUI.RPF.Sdk.0.1.0-preview.0.2202.nupkg` has the version `0.1.0-preview.0.2202`.

4. **Point NuGet at the folder.** Add a `NuGet.Config` file next to your own project. Change the `rpf` value to the full
    path of your `artifacts/packages` folder. Keep `nuget.org`, because RPF uses other packages from there.

    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <configuration>
      <packageSources>
        <add key="rpf" value="/home/you/ReactivePresentationFoundation/artifacts/packages" />
        <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
      </packageSources>
    </configuration>
    ```
///

!!! warning

    NuGet keeps a copy of each package version it has seen. If you build the packages again with the same version, NuGet
    can reuse the old copies. Set the `NUGET_PACKAGES` environment variable to an empty folder to avoid that.

## Name the SDK in your project

An ordinary project says `Microsoft.NET.Sdk` on its first line. An RPF project says `ReactiveUI.RPF.Sdk` and a version.
Replace `VERSION` with the version you noted.

```xml
<Project Sdk="ReactiveUI.RPF.Sdk/VERSION">
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net11.0</TargetFramework>
    <UseWPF>true</UseWPF>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
</Project>
```

- `UseWPF` turns on XAML and the UI packages.
- `ImplicitUsings` must be on in every portable app. The startup code that the SDK adds does not build without it.
- You do not add a `PackageReference` for the SDK.

Now build [your first window](index.md#your-first-window).

## Set the version once for several projects

Put the version in a `global.json` file in your solution folder:

```json
{
  "msbuild-sdks": {
    "ReactiveUI.RPF.Sdk": "VERSION"
  }
}
```

Each project then leaves it out:

```xml
<Project Sdk="ReactiveUI.RPF.Sdk">
```

## Add the optional packages

The SDK adds the packages that most apps need, at its own version. Add these yourself when you want them, and give each
one the same version as the SDK.

| Package | Add it for |
| --- | --- |
| `RPF.Ribbon` | The Ribbon control, a tabbed toolbar. |
| `RPF.Reactive.Ribbon` | Streams for the Ribbon's properties and events. |
| `RPF.Reactive.Themes.Aero`, `.Aero2`, `.AeroLite`, `.Classic`, `.Luna`, `.Royale` | Streams for the drawing types inside one of those themes. Most apps never need them. |

```xml
<ItemGroup>
  <PackageReference Include="RPF.Ribbon" Version="VERSION" />
</ItemGroup>
```

If you keep versions in a `Directory.Packages.props` file, the SDK uses your `PackageVersion` for any RPF package listed
there. Keep it equal to the SDK's version.

## Set up your editor

You can use Visual Studio, Rider or VS Code. Build once before you expect code completion, because the build creates the
fields for each `x:Name`.

!!! warning

    Build a portable app with `dotnet build` in a terminal. A build inside Visual Studio stops with `RPF0011`.
    For a project that targets Windows, the Visual Studio designer always shows Microsoft's WPF, even when your app uses
    the portable backend.

RPF has preview plugins for Rider and VS Code. They draw your XAML with RPF's own renderer on Windows, Linux and macOS.
The [editor guide](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/getting-started/editors-and-designers.md)
explains how to install them and what they cannot show.
