---
Order: 25
description: "Build a desktop app with the WPF API, and run it on Windows, Linux and macOS."
---
# Reactive Presentation Foundation

Windows Presentation Foundation (WPF) is Microsoft's desktop framework, and it runs on Windows only. Reactive
Presentation Foundation (RPF) gives you the same API on Windows, Linux and macOS. Your XAML, your C# and namespaces
such as `System.Windows.Controls` stay the same.

RPF also adds something WPF does not have. Every public property and event of a control has a method that returns an
**observable**, which is a stream of values that arrive over time. You can react to typing or clicks without wiring up
and removing event handlers.

!!! warning

    RPF is a development preview. The WPF API is present, but some features are not finished. The
    [limits](why-rpf.md#what-rpf-does-not-do-yet) say what to check before you choose it.

## Your first window

This app greets you as you type. You need the .NET 11 SDK, the .NET 10 runtime and the RPF packages.
[Installation](installation.md) sets up all three.

!!! note

    This project runs on Windows and Linux. A Mac needs a `-macos` target framework.
    [Platforms](platforms.md#run-on-macos) shows the change.

/// steps
1. **Create the project file.** Make a folder named `HelloRpf` and add `HelloRpf.csproj`. Replace `VERSION` with the
    version of your RPF packages. `UseWPF` turns on XAML and the controls.

    ```xml
    <Project Sdk="ReactiveUI.RPF.Sdk/VERSION">
      <PropertyGroup>
        <OutputType>WinExe</OutputType>
        <TargetFramework>net11.0</TargetFramework>
        <UseWPF>true</UseWPF>
        <Nullable>enable</Nullable>
        <ImplicitUsings>enable</ImplicitUsings>
      </PropertyGroup>
    </Project>
    ```

2. **Add the application.** `App.xaml` names the window to open first. The build writes the `Main` method for you.

    ```xml
    <Application x:Class="HelloRpf.App"
                 xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                 xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                 StartupUri="MainWindow.xaml" />
    ```

    `App.xaml.cs` holds the C# half of the class.

    ```csharp
    using System.Windows;

    namespace HelloRpf;

    public partial class App : Application;
    ```

3. **Lay out the window.** In `MainWindow.xaml`, each tag creates an object. `x:Name` gives an object a name that your
    C# can use.

    ```xml
    <Window x:Class="HelloRpf.MainWindow"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            Title="Hello RPF" Width="360" Height="180">
      <StackPanel Margin="20">
        <TextBlock Text="What is your name?" />
        <TextBox x:Name="NameBox" Margin="0,8,0,8" />
        <TextBlock x:Name="Greeting" FontSize="20" />
      </StackPanel>
    </Window>
    ```

4. **React to typing.** `ObserveText()` sends the current text first, then each change. `Subscribe` runs your code for
    each value and returns an `IDisposable`. Dispose it when the window closes, so the updates stop.
    This is `MainWindow.xaml.cs`.

    ```csharp
    using System.Windows;
    using System.Windows.Controls;
    using ReactiveUI.Primitives;

    namespace HelloRpf;

    public partial class MainWindow : Window
    {
        private readonly IDisposable _greeting;

        public MainWindow()
        {
            InitializeComponent();
            _greeting = NameBox.ObserveText()
                .Subscribe(name => Greeting.Text = name.Length == 0 ? "Hello!" : $"Hello, {name}!");
        }

        protected override void OnClosed(EventArgs e)
        {
            _greeting.Dispose();
            base.OnClosed(e);
        }
    }
    ```

5. **Run it.** The build prints a notice, `RPF0004`, to remind you that RPF is a preview. It is not an error.

    ```bash
    dotnet run
    ```
///

Type in the box and the greeting follows each letter.

## Find a topic

| Page | What you can do |
| --- | --- |
| [Why use RPF?](why-rpf.md) | Compare RPF with WPF, and check the limits before you choose it. |
| [Installation](installation.md) | Install .NET, get the RPF packages and name the SDK in your project. |
| [Migrate a WPF app](migrate-from-wpf.md) | Move an existing WPF project, its libraries and its third-party controls. |
| [Choose a backend](backends.md) | Build one project on Microsoft's WPF or on RPF's own runtime. |
| [Platforms](platforms.md) | Set up Windows, Linux and macOS, and install the system libraries your app needs. |
| [XAML](xaml.md) | See which elements the portable compiler accepts and how to create the others. |
| [Bindings and commands](bindings.md) | Connect a screen to your data, with bindings that the build checks. |
| [Observe properties and events](reactive/index.md) | Turn typing, clicks and other changes into streams. |
| [Controls](controls.md) | Find the guide for each control, panel and dialog. |
| [Publish an app](publishing.md) | Build a folder you can copy to another computer. |
| [Project options](project-options.md) | Look up a setting in the project file. |
| [Troubleshooting](troubleshooting.md) | Fix an `RPF` error code or a startup problem. |

## See a larger app

The [Operations Dashboard](https://github.com/reactiveui/ReactivePresentationFoundation/tree/main/samples/OperationsDashboard)
is a server monitoring app with working screens for bindings, commands, layout and document editing. The same source
builds on RPF and on Microsoft's WPF. Run it from a checkout of the RPF repository:

```bash
dotnet run tools/Build.cs -- pack
dotnet run --project samples/OperationsDashboard/OperationsDashboard.App -f net10.0 -p:RPFBackend=Portable
```

`pack` replaces the packages in `artifacts/packages` and writes the new version into the sample projects. Use a checkout
with no changes of your own in those files.

The [RPF documentation](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/README.md) in the
repository goes deeper. It covers graphics, documents and printing, and lists every public type.
