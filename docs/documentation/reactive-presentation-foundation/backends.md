---
Order: 4
description: "Build one project on Microsoft's WPF or on RPF's own runtime."
---
# Choose a backend

A **backend** is the implementation that runs and draws your app. RPF has two. Your XAML and C# stay the same for both,
and one property, `RPFBackend`, chooses between them.

| | `WindowsWpf` | `Portable` |
| --- | --- | --- |
| Runs on | Windows | Windows, Linux and macOS |
| Libraries your code compiles against | Microsoft's WPF | RPF's own, with the same names and the same API |
| XAML compiler | Microsoft's | RPF's, which accepts [a set list of elements](xaml.md) |
| Methods such as `ObserveText()` | Yes | Yes |
| `RPF_PORTABLE` symbol for `#if` | Not defined | Defined |

Pick `Portable` for a new app. For an existing WPF app that runs only on Windows, stay on `WindowsWpf` until you have
tested it on `Portable`.

## See what the SDK picks

When you do not set `RPFBackend`, the SDK decides from your target framework. A **runtime identifier** (RID) is a short
name for a system and processor, such as `linux-x64`.

| Your build | Backend |
| --- | --- |
| A plain target, such as `net11.0` | `Portable` |
| A `-windows` target, built on Windows with no RID | `WindowsWpf` |
| A `-windows` target with a `win-` RID | `WindowsWpf` |
| A `-windows` target with a Linux or macOS RID | `Portable` |
| A `-windows` target, built on Linux or macOS with no RID | `Portable` |

Ask the build which one it used:

```bash
dotnet msbuild -getProperty:RPFEffectiveBackend
```

## Switch for one build

Pass the property on the command line. It reaches every project your app references.

```bash
dotnet run -p:RPFBackend=Portable
dotnet run -p:RPFBackend=WindowsWpf
```

`dotnet build`, `dotnet test` and `dotnet publish` accept it too.

## Build one project both ways

`WindowsWpf` needs a target framework that ends in `-windows`, and `Portable` does not. Let the target framework follow
the backend:

```xml
<Project Sdk="ReactiveUI.RPF.Sdk/VERSION">
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net11.0</TargetFramework>
    <TargetFramework Condition="'$(RPFBackend)' == 'WindowsWpf'">net11.0-windows</TargetFramework>
    <UseWPF>true</UseWPF>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>
</Project>
```

A plain `dotnet run` now builds `Portable`. Add `-p:RPFBackend=WindowsWpf` for Microsoft's WPF.

A project that already targets `net11.0-windows` needs no condition. `Portable` removes the `-windows` ending for you.

## Fix the choice for every project

Set the backend in a `Directory.Build.props` file in the folder above your projects. Every project under it reads that
file.

```xml
<Project>
  <PropertyGroup>
    <RPFBackend>Portable</RPFBackend>
  </PropertyGroup>
</Project>
```

!!! warning

    A value in one project file stays in that project. The libraries it references still choose for themselves. Use the
    command line or `Directory.Build.props`, so every project gets the same backend.

## Switch your libraries too

A control library is compiled against one set of WPF libraries, so it must match the app. Build it with
`ReactiveUI.RPF.Sdk`, set `UseWPF`, and give it the same target framework condition as the app.

| The app is | The library is | What happens |
| --- | --- | --- |
| `Portable` | `Portable` | It works. |
| `WindowsWpf` | `WindowsWpf` | It works. |
| `Portable` | Built for Microsoft's WPF | It can load in some cases. See [third-party controls](migrate-from-wpf.md#use-third-party-controls). |
| `WindowsWpf` | `Portable` | The build stops with `RPF0011`. |

## Keep code for one backend apart

Most of your code is shared. For the rest, test the `RPF_PORTABLE` symbol:

```csharp
public static string BackendName =>
#if RPF_PORTABLE
    "RPF portable runtime";
#else
    "Microsoft WPF";
#endif
```

!!! warning

    `RPF_PORTABLE` does not mean "not Windows". A portable build can run on Windows. To test the system while the app
    runs, call `OperatingSystem.IsWindows()`, `IsLinux()` or `IsMacOS()`.

To leave a whole file out of one build, put a condition on it. To add a package to one build only, use the two SDK items:

```xml
<ItemGroup>
  <Compile Remove="Interop/WindowsOnly.cs" Condition="'$(RPFEffectiveBackend)' == 'Portable'" />
  <Page Remove="Views/ChartView.xaml" Condition="'$(RPFEffectiveBackend)' == 'Portable'" />
</ItemGroup>

<ItemGroup>
  <RPFWindowsPackageReference Include="Contoso.WpfOnly" Version="1.0.0" />
  <RPFPortablePackageReference Include="Contoso.CrossPlatform" Version="1.0.0" />
</ItemGroup>
```

The `Contoso` names stand for your own packages. Read `RPFEffectiveBackend` only in an `ItemGroup` or a target. A
`PropertyGroup` in your project file runs before the SDK sets it, so test `RPFBackend` there.

## Fix switching problems

| Message | Cause | Fix |
| --- | --- | --- |
| `RPF0003` | `RPFBackend` has an unknown value. | Use `Portable` or `WindowsWpf`. |
| `NETSDK1136` or `RPF0006` | `WindowsWpf` with a target that does not end in `-windows`. | Add the target framework condition above. If the project file sets `RPFBackend`, put it above the `TargetFramework` lines. |
| `RPF0007` or `RPF0010` | A Linux option is on in a `WindowsWpf` build. | Turn the option on for portable builds only. |
| `RPF0011` | A `WindowsWpf` build references a portable library. | Switch every project together. |
| `RPF1001` | The portable compiler does not accept an element or attribute. | [Create it in C#](xaml.md#create-the-other-elements-in-c). |
