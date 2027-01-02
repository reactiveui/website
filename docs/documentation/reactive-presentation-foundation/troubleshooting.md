---
Order: 12
description: "Fix an RPF error code, a missing package or a startup problem."
---
# Troubleshooting

Find your error code or symptom below. Each one has a fix.

## The build cannot find RPF

| Message | Fix |
| --- | --- |
| The SDK `ReactiveUI.RPF.Sdk` cannot be resolved | Check the version in the `Sdk` attribute or `global.json`. Check that `NuGet.Config` lists your package folder. See [Get the packages](installation.md#get-the-packages). |
| `NU1101`, such as "Unable to find package RPF.Rendering" | The package is not in any of your sources. nuget.org does not have a complete set of RPF packages, so [build them from source](installation.md#get-the-packages). |
| `dotnet` says you must install or update .NET | Install the .NET 10 runtime beside your .NET 11 SDK. The XAML compiler needs it. |

## The build reports an RPF code

| Code | Problem | Fix |
| --- | --- | --- |
| `RPF0002` | A portable build uses Windows Forms. This is a warning. | Remove `UseWindowsForms`, or keep that code in the Windows build. |
| `RPF0003` | `RPFBackend` has an unknown value. | Use `Portable` or `WindowsWpf`. |
| `RPF0004` | A notice that RPF is a preview. | Do nothing. It appears on every portable build. |
| `RPF0005` | The XAML compiler is missing. | Restore again, and remove any `RPFCompilerPath` setting. |
| `RPF0006` | `WindowsWpf` without a `-windows` target. | Use a target such as `net11.0-windows`, or use `Portable`. |
| `RPF0007`, `RPF0010` | A Linux option is on in a `WindowsWpf` build. | Turn it off there, or use `Portable`. |
| `RPF0011` | A portable publish uses trimming, Native AOT, ReadyToRun or a single file. | [Turn those settings off](publishing.md#turn-off-the-settings-that-fail). |
| `RPF0011` | A portable app is built inside Visual Studio. | Run `dotnet build` in a terminal. |
| `RPF0011`, "Competing provider" | Another package brings a second `System.Windows.Extensions.dll`. | Exclude that copy, as below. |
| `RPF1001` | The XAML compiler cannot compile an element or attribute. | [Create it in C#](xaml.md#create-the-other-elements-in-c). |

For a competing provider, find the package named in the message and leave out its files:

```xml
<PackageReference Include="System.Windows.Extensions" Version="VERSION" ExcludeAssets="compile;runtime" />
```

Codes from `RPF0100` to `RPF0108` are about native engine files that you supply. RPF's
[troubleshooting guide](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/getting-started/troubleshooting.md#look-up-a-native-engine-file-error)
lists each one.

## The editor cannot find a named element

Your editor underlines `NameBox`, but your XAML has `x:Name="NameBox"`. Run `dotnet build` once. The build creates the
fields.

## The app does not start

| What you see | Fix |
| --- | --- |
| `PlatformNotSupportedException` on a Mac | Target `net11.0-macos`. See [Run on macOS](platforms.md#run-on-macos). |
| No window on Linux, or a `SocketException` | Sign in to a Wayland session. See [Run on Linux](platforms.md#run-on-linux). |
| "No requested font variant is installed" | Install the DejaVu or Liberation fonts, or set `RPF_FONT_PATH`. |
| "The portable WPF runtime dependency is missing" | Copy the whole output folder, not only the program file. |

## The app runs, but something is wrong

| What you see | Fix |
| --- | --- |
| Text shows as boxes | No installed font has those characters. Install the Noto fonts, then restart the app. |
| Keys type nothing on Linux | Install `libxkbcommon`. |
| The window has no title bar on GNOME | [Draw your own](platforms.md#give-the-window-a-title-bar-on-gnome). |
| Audio or video does not open | Install FFmpeg 6.1 to 9, and the PulseAudio library on Linux. |
| The web browser control fails to load | Supply the Servo engine and set `RPF_SERVO_ENGINE_PATH`. |
| `MissingMethodException` from `DisposeWith` | [Add the subscription to the group with `Add`](reactive/lifetime-and-threads.md#dispose-subscriptions-together). |
| A control stays blank | Check the name in its `{Binding}`, or [let the build check it](bindings.md#let-the-build-check-a-binding). |
| A button stays disabled | [Tell it when the command's answer changes](bindings.md#run-an-action-with-a-command). |

## Compare with Microsoft's WPF

If a screen looks wrong, run the same project on Microsoft's WPF. This needs Windows and a `-windows` target.

```bash
dotnet run -p:RPFBackend=WindowsWpf
```

If only the portable build is wrong,
[report it](https://github.com/reactiveui/ReactivePresentationFoundation/issues/new/choose) with a small project that
shows the difference. For questions, use
[GitHub Discussions](https://github.com/reactiveui/ReactivePresentationFoundation/discussions).
