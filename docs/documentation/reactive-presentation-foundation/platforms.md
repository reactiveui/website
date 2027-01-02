---
Order: 5
description: "Set up Windows, Linux and macOS, and install the system libraries your app needs."
---
# Platforms

One RPF project can run on three systems, but each system needs something different. This page lists what to set up, and
what behaves differently once your app runs there.

| System | Target framework | What it needs |
| --- | --- | --- |
| Windows | `net11.0` or `net11.0-windows` | Nothing extra. |
| Linux | `net11.0` or `net11.0-windows` | A Wayland session, and a few system libraries and fonts. |
| macOS | `net11.0-macos` | The .NET macOS workload, on macOS 12 or later. |

`net10.0` works the same way, for a project that must stay on .NET 10.

Each section below covers the `Portable` backend. [Choose a backend](backends.md) explains what that means.

## Run on Windows

A plain `net11.0` target runs on RPF's own runtime. A `-windows` target runs on Microsoft's WPF unless you set
`RPFBackend` to `Portable`.

Use the portable backend on Windows to check how your app will behave on Linux and macOS. Its code is newer than
Microsoft's WPF, so test on a real Windows computer before you ship with it.

## Run on Linux

RPF opens its windows through **Wayland**, the display system that current Linux desktops use. It does not support X11,
the older one.

/// steps
1. **Check your session.** This prints a name such as `wayland-0`. If it prints nothing, sign out and choose a Wayland
    session on the sign-in screen.

    ```bash
    echo $WAYLAND_DISPLAY
    ```

2. **Install the libraries and fonts.** On Fedora, this covers a typical app. Other systems use different package names
    for the same libraries.

    ```bash
    sudo dnf install libxkbcommon libglvnd-egl libglvnd-gles fontconfig freetype \
      dejavu-sans-fonts dejavu-serif-fonts dejavu-sans-mono-fonts gtk3
    ```

3. **Add fonts for other languages and emoji.** Characters that no installed font has appear as boxes. On Debian and
    Ubuntu, these packages are `fonts-noto-cjk` and `fonts-noto-color-emoji`.

    ```bash
    sudo dnf install google-noto-sans-cjk-fonts google-noto-color-emoji-fonts
    ```

4. **Run the app.**

    ```bash
    dotnet run
    ```
///

Every computer that runs your app needs the same libraries. Publishing does not include them.

### Give the window a title bar on GNOME

On Wayland, the desktop draws the title bar, and GNOME does not offer to. RPF does not draw its own, so your window has
none there. Draw one with `WindowChrome`, which marks part of the window as the area the user can drag.

```csharp
using System.Windows;
using System.Windows.Shell;

namespace HelloRpf;

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
        WindowStyle = WindowStyle.None;
        WindowChrome.SetWindowChrome(this, new WindowChrome
        {
            CaptionHeight = 36,
            ResizeBorderThickness = new Thickness(6),
        });
        WindowChrome.SetIsHitTestVisibleInChrome(CloseButton, true);
    }

    private void OnClose(object sender, RoutedEventArgs e) => Close();
}
```

`CloseButton` is a button in the top 36 units of your window, with `Click="OnClose"`. `SetIsHitTestVisibleInChrome` lets
it receive clicks inside the drag area. Set `WindowStyle` and `WindowChrome` in C#, because the portable XAML compiler
does not accept them.

### Turn on screen reader support

Screen readers on Linux use a service named AT-SPI. Add support for it in your project:

```xml
<PropertyGroup>
  <RPFBackend>Portable</RPFBackend>
  <RPFEnableLinuxAtSpi>true</RPFEnableLinuxAtSpi>
</PropertyGroup>
```

The setting alone starts nothing. Your code must start the watcher, as RPF's
[accessibility guide](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/platform/accessibility.md#turn-on-linux-screen-reader-support)
shows. On Windows and macOS you do nothing extra.

## Run on macOS

Support for macOS is early. Test everything on a Mac before you rely on it.

!!! warning

    A plain `net11.0` app builds on a Mac and then stops at startup with `PlatformNotSupportedException`. Only a
    `-macos` target contains the macOS window code.

/// steps
1. **Install the macOS workload.** A **workload** is an extra set of .NET tools for one kind of app.

    ```bash
    dotnet workload install macos
    ```

2. **Target macOS.** This choice keeps one project working on every system.

    ```xml
    <PropertyGroup>
      <TargetFramework Condition="$([MSBuild]::IsOSPlatform('OSX'))">net11.0-macos</TargetFramework>
      <TargetFramework Condition="!$([MSBuild]::IsOSPlatform('OSX'))">net11.0</TargetFramework>
    </PropertyGroup>
    ```

3. **Build and run it on a Mac.**

    ```bash
    dotnet run
    ```
///

RPF does not yet give you a finished way to build, sign and notarize an `.app` bundle. VoiceOver can read your controls,
but tables have no column or cell details.

## Add what optional features need

Some features use a library that RPF does not include. The build still succeeds without it, and the feature fails when
the app runs.

| Feature | What the computer needs |
| --- | --- |
| `MediaElement` and `MediaPlayer` | FFmpeg 6.1 to 9. Linux also needs the PulseAudio library for sound, which PipeWire provides too. |
| `WebBrowser` | The Servo browser engine. You supply it. See RPF's [engine guide](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/platform/web-browser-engine.md). |
| Open, save and folder dialogs on Linux | GTK 3. |
| Drawing with Vulkan | A Vulkan driver. This is optional, because RPF has other ways to draw. |

On Fedora, this adds FFmpeg and sound:

```bash
sudo dnf install ffmpeg-free pulseaudio-libs
```

`ffmpeg-free` leaves out some formats. If a file does not play, check that your FFmpeg supports it.

If your app does not play media, draw in 3D or show web pages, leave those features out:

```xml
<PropertyGroup>
  <RPFEnableMedia>false</RPFEnableMedia>
  <RPFEnableViewport3D>false</RPFEnableViewport3D>
  <RPFEnableWebBrowser>false</RPFEnableWebBrowser>
</PropertyGroup>
```

Check the license of every library before you ship it with your app.
