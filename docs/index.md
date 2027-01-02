---
title: Home
description: A family of open-source .NET libraries for building reactive, testable apps across desktop, mobile and web.
hide:
  - navigation
  - toc
---

/// hero
    attributes: .rxui-landing
    actions:
      - [:material-rocket-launch: Get started](documentation/getting-started/index.md)
      - [:material-github: Browse on GitHub](https://github.com/reactiveui)
# ReactiveUI

A family of open-source .NET libraries for building apps. Use them together, or pick only the one you need.
///

## Build your app

These libraries shape how your app fits together. Several of them use streams. A **stream** is a series of
values that arrive over time, such as each new value of a property. You **subscribe** to a stream to receive
its values.

//// cards | 2
/// card | ReactiveUI
    href: documentation/reactiveui/getting-started/index.md
    image: https://raw.githubusercontent.com/reactiveui/ReactiveUI/main/images/logo.png
    links:
      - [:material-arrow-right: Docs](documentation/reactiveui/getting-started/index.md)
      - [:material-github: GitHub](https://github.com/reactiveui/ReactiveUI)
A model-view-viewmodel (MVVM) framework for WPF, WinForms, WinUI, MAUI, Avalonia and Uno. MVVM keeps
screen logic in a view model class that you can test without a UI. Here the Save button turns off while
the name is empty.

```csharp
IObservable<bool> canSave = this.WhenAnyValue(
    x => x.Name, name => !string.IsNullOrWhiteSpace(name));

Save = ReactiveCommand.CreateFromTask(SaveAsync, canSave);
```
///

/// card | ReactiveUI.Binding
    href: documentation/binding/index.md
    image: https://raw.githubusercontent.com/reactiveui/ReactiveUI.Binding.SourceGenerators/main/images/logo.png
    links:
      - [:material-arrow-right: Docs](documentation/binding/index.md)
      - [:material-github: GitHub](https://github.com/reactiveui/ReactiveUI.Binding.SourceGenerators)
Keeps a view and a view model in step. A source generator writes the binding code when you build,
so bindings are safe to trim and to publish with Native AOT. Dispose a binding to stop it.

```csharp
// The text box shows Name, and typing updates Name.
using var binding = view.Bind(
    viewModel, vm => vm.Name, v => v.NameBox.Text);
```
///

/// card | ReactiveUI.Validation
    href: documentation/validation.md
    image: https://raw.githubusercontent.com/reactiveui/ReactiveUI.Validation/main/media/logo.png
    links:
      - [:material-arrow-right: Docs](documentation/validation.md)
      - [:material-github: GitHub](https://github.com/reactiveui/ReactiveUI.Validation)
Adds validation rules to a view model. Each rule names a property, a check and the message to show
when the check fails.

```csharp
this.ValidationRule(
    vm => vm.Email,
    email => email?.Contains('@') == true,
    "Enter a valid email address.");
```
///

/// card | Sextant
    href: documentation/sextant.md
    image: https://raw.githubusercontent.com/reactiveui/styleguide/master/logo_sextant/vertical.png
    links:
      - [:material-arrow-right: Docs](documentation/sextant.md)
      - [:material-github: GitHub](https://github.com/reactiveui/Sextant)
Navigation that starts from the view model. You open and close pages by naming view models, so you
can test navigation without a UI.

```csharp
// Show the page for DetailsViewModel, then go back.
await viewStack.PushPage<DetailsViewModel>();
await viewStack.PopPage();
```
///

/// card | Reactive Presentation Foundation
    href: documentation/reactive-presentation-foundation/index.md
    image: https://raw.githubusercontent.com/reactiveui/ReactivePresentationFoundation/main/assets/branding/rpf-icon.png
    links:
      - [:material-arrow-right: Docs](documentation/reactive-presentation-foundation/index.md)
      - [:material-github: GitHub](https://github.com/reactiveui/ReactivePresentationFoundation)
The WPF API on Windows, Linux and macOS, as a development preview. Each public property and event of a
control is also a stream.

```csharp
// The greeting follows the text box.
using var greeting = NameBox.ObserveText()
    .Subscribe(name => Greeting.Text = $"Hello, {name}");
```
///

////

## Foundations

Every library on this page uses ReactiveUI.Primitives for its streams. ReactiveUI, ReactiveUI.Binding, Akavache and
Fusillade also use Splat. You can use either one on its own.

//// cards | 2
/// card | Splat
    href: documentation/splat/index.md
    image: https://raw.githubusercontent.com/reactiveui/splat/main/images/logo.png
    links:
      - [:material-arrow-right: Docs](documentation/splat/index.md)
      - [:material-github: GitHub](https://github.com/reactiveui/splat)
A service locator and logging for every .NET platform. A **service locator** is one shared place that
hands out services. Register a service when your app starts, then ask for it anywhere.

```csharp
AppLocator.CurrentMutable.RegisterLazySingleton<IWeatherService>(
    () => new WeatherService());

var weather = AppLocator.Current.GetService<IWeatherService>();
```
///

/// card | ReactiveUI.Primitives
    href: documentation/primitives/index.md
    image: https://raw.githubusercontent.com/reactiveui/Primitives/main/images/logo.png
    links:
      - [:material-arrow-right: Docs](documentation/primitives/index.md)
      - [:material-github: GitHub](https://github.com/reactiveui/Primitives)
Small, fast streams, ready for Native AOT. Turn events, timers and tasks into streams. Then shape them
with **operators**, methods that take a stream and return a new one. `Calm` waits for 300 ms of quiet.

```csharp
using var search = Signal.FromEventPattern(
        h => box.TextChanged += h, h => box.TextChanged -= h)
    .Select(_ => box.Text)
    .Calm(TimeSpan.FromMilliseconds(300))
    .Subscribe(RunSearch);
```
///

////

## Data and networking

These libraries call web services and keep data on the device. None of them needs ReactiveUI.

//// cards | 2
/// card | Refit
    href: documentation/refit/index.md
    image: https://raw.githubusercontent.com/reactiveui/refit/main/images/logo.png
    links:
      - [:material-arrow-right: Docs](documentation/refit/index.md)
      - [:material-github: GitHub](https://github.com/reactiveui/refit)
Turns a C# interface into a REST client. An attribute on each method describes the request, and Refit
writes the code that sends it. Refit takes advantage of System.Text.Json
[source generation](https://learn.microsoft.com/dotnet/standard/serialization/system-text-json/source-generation)
to read JSON without reflection. `AppJsonContext` is only this example's name for your context class.

```csharp
public interface IGitHubApi
{
    [Get("/users/{user}")]
    Task<User> GetUserAsync(string user, CancellationToken token);
}

var api = RestService.ForGenerated<IGitHubApi>(
    httpClient, AppJsonContext.Default);
```
///

/// card | Akavache
    href: documentation/akavache/index.md
    image: https://raw.githubusercontent.com/reactiveui/Akavache/main/Images/logo.png
    links:
      - [:material-arrow-right: Docs](documentation/akavache/index.md)
      - [:material-github: GitHub](https://github.com/reactiveui/Akavache)
Stores objects on the device: a cache, user settings and encrypted secrets. Ask for a key, and
Akavache returns the saved copy, or fetches a new one when the copy is missing or has expired.

```csharp
var news = await CacheDatabase.LocalMachine.GetOrFetchObject(
    "news",
    () => api.GetNewsAsync(),
    DateTimeOffset.Now.AddHours(1));
```
///

/// card | Punchclock
    href: https://github.com/reactiveui/punchclock#readme
    image: https://raw.githubusercontent.com/reactiveui/punchclock/main/images/logo.png
    links:
      - [:material-github: Read the guide on GitHub](https://github.com/reactiveui/punchclock#readme)
A queue that limits how many tasks run at once. When a slot frees up, the task with the highest
priority runs next.

```csharp
using var queue = new OperationQueue(maximumConcurrent: 2);

var page = queue.Enqueue(1, () => http.GetStringAsync(pageUrl));
var urgent = queue.Enqueue(10, () => http.GetStringAsync(urgentUrl));
await Task.WhenAll(page, urgent);
```
///

/// card | Fusillade
    href: https://github.com/reactiveui/Fusillade#readme
    image: https://raw.githubusercontent.com/reactiveui/styleguide/master/logo_fusillade/main.png
    links:
      - [:material-github: Read the guide on GitHub](https://github.com/reactiveui/Fusillade#readme)
An `HttpClient` handler that sends requests in order of importance. Requests the user waits on go
first, background work waits, and identical requests share one download.

```csharp
using var client = new HttpClient(
    NetCache.UserInitiated, disposeHandler: false);

string json = await client.GetStringAsync(url);
```
///

////

## Open source

Every library here is free for commercial use under an OSI-approved licence. The ReactiveUI Association and
its contributors maintain them. [Contribute](contribute/index.md) or [sponsor the work](sponsors.md).
