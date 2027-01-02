---
Order: 1
---
# Documentation

ReactiveUI is a family of open-source .NET libraries. Each library has its own GitHub repository and its own section
of these docs. Pick a library below, or start with the pages that cover them all.

/// buttons
- [:material-rocket-launch: Getting started](getting-started/index.md)
- [:material-package-variant: Installation](getting-started/installation.md)
///

## Build your app

//// cards | 2
/// card | ReactiveUI
    href: reactiveui/index.md
    image: https://raw.githubusercontent.com/reactiveui/ReactiveUI/main/images/logo.png
    links:
      - [:material-arrow-right: Docs](reactiveui/index.md)
      - [:material-download: Install](reactiveui/getting-started/installation/index.md)
      - [:material-github: GitHub](https://github.com/reactiveui/ReactiveUI)
A model-view-viewmodel (MVVM) framework for WPF, WinForms, WinUI, MAUI, Avalonia, Uno, Blazor and Android.
///

/// card | ReactiveUI.Binding
    href: binding/index.md
    image: https://raw.githubusercontent.com/reactiveui/ReactiveUI.SourceGenerators/main/images/logo.png
    links:
      - [:material-arrow-right: Docs](binding/index.md)
      - [:material-download: Setup](binding/setup.md)
      - [:material-github: GitHub](https://github.com/reactiveui/ReactiveUI.SourceGenerators)
Keeps a view and a view model in step, with bindings written by a source generator. ReactiveUI installs it for you.
///

/// card | ReactiveUI.SourceGenerators
    href: source-generators/index.md
    image: https://raw.githubusercontent.com/reactiveui/styleguide/master/logo/main.png
    links:
      - [:material-arrow-right: Docs](source-generators/index.md)
      - [:material-github: GitHub](https://github.com/reactiveui/ReactiveUI.SourceGenerators)
Writes reactive properties and commands for your view models while your project builds.
///

/// card | ReactiveUI.Validation
    href: validation.md
    image: https://raw.githubusercontent.com/reactiveui/ReactiveUI.Validation/main/media/logo.png
    links:
      - [:material-arrow-right: Docs](validation.md)
      - [:material-github: GitHub](https://github.com/reactiveui/ReactiveUI.Validation)
Adds validation rules to a view model, each with the message to show when it fails.
///

/// card | Sextant
    href: sextant.md
    image: https://raw.githubusercontent.com/reactiveui/styleguide/master/logo_sextant/vertical.png
    links:
      - [:material-arrow-right: Docs](sextant.md)
      - [:material-github: GitHub](https://github.com/reactiveui/Sextant)
Navigation that starts from the view model, so you can test it without a UI.
///

/// card | ReactiveUI.Maui.Plugins.Popup
    href: maui-plugins-popup.md
    image: https://raw.githubusercontent.com/reactiveui/styleguide/master/logo/main.png
    links:
      - [:material-arrow-right: Docs](maui-plugins-popup.md)
      - [:material-github: GitHub](https://github.com/reactiveui/Maui.Plugins.Popup)
Reactive popup pages for .NET MAUI.
///

/// card | Reactive Presentation Foundation
    href: reactive-presentation-foundation/index.md
    image: https://raw.githubusercontent.com/reactiveui/ReactivePresentationFoundation/main/assets/branding/rpf-icon.png
    links:
      - [:material-arrow-right: Docs](reactive-presentation-foundation/index.md)
      - [:material-download: Install](reactive-presentation-foundation/installation.md)
      - [:material-github: GitHub](https://github.com/reactiveui/ReactivePresentationFoundation)
The WPF API on Windows, Linux and macOS, with a stream for each property and event. A development preview.
///

////

## Foundations

//// cards | 2
/// card | ReactiveUI.Primitives
    href: primitives/index.md
    image: https://raw.githubusercontent.com/reactiveui/Primitives/main/images/logo.png
    links:
      - [:material-arrow-right: Docs](primitives/index.md)
      - [:material-github: GitHub](https://github.com/reactiveui/Primitives)
Small, fast streams and operators, ready for Native AOT. Every library here uses them.
///

/// card | Splat
    href: splat/index.md
    image: https://raw.githubusercontent.com/reactiveui/splat/main/images/logo.png
    links:
      - [:material-arrow-right: Docs](splat/index.md)
      - [:material-github: GitHub](https://github.com/reactiveui/splat)
A service locator and logging for every .NET platform.
///

////

## Data and networking

//// cards | 2
/// card | Refit
    href: refit/index.md
    image: https://raw.githubusercontent.com/reactiveui/refit/main/images/logo.png
    links:
      - [:material-arrow-right: Docs](refit/index.md)
      - [:material-github: GitHub](https://github.com/reactiveui/refit)
Turns a C# interface into a REST client.
///

/// card | Akavache
    href: akavache/index.md
    image: https://raw.githubusercontent.com/reactiveui/Akavache/main/Images/logo.png
    links:
      - [:material-arrow-right: Docs](akavache/index.md)
      - [:material-github: GitHub](https://github.com/reactiveui/Akavache)
Stores objects, settings and encrypted secrets on the device.
///

/// card | Punchclock
    href: punchclock/index.md
    image: https://raw.githubusercontent.com/reactiveui/punchclock/main/images/logo.png
    links:
      - [:material-arrow-right: Docs](punchclock/index.md)
      - [:material-github: GitHub](https://github.com/reactiveui/punchclock)
A queue that limits how many tasks run at once.
///

/// card | Fusillade
    href: fusillade/index.md
    image: https://raw.githubusercontent.com/reactiveui/styleguide/master/logo_fusillade/main.png
    links:
      - [:material-arrow-right: Docs](fusillade/index.md)
      - [:material-github: GitHub](https://github.com/reactiveui/Fusillade)
An `HttpClient` handler that sends requests in order of importance.
///

/// card | SignalR client
    href: signalr/index.md
    links:
      - [:material-arrow-right: Docs](signalr/index.md)
      - [:material-github: GitHub](https://github.com/reactiveui/AspNetCore.SignalR.Client.Rx)
Calls hub methods and receives live updates from an ASP.NET Core server.
///

////

## Across the libraries

- [Getting started](getting-started/index.md) helps you pick a library.
- [Installation](getting-started/installation.md) lists every package, and explains how ReactiveUI brings
  ReactiveUI.Binding with it.
- [Reactive programming](reactive-programming/index.md) explains streams, the idea several libraries share.
- [Resources](resources/samples.md) collects samples, videos, talks and articles.
- [Roadmap](roadmap/index.md) says what the maintainers work on next.
- [Security](security/index.md) describes how the packages are signed.
