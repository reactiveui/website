---
Order: 3
description: "Keep screen logic out of the window, with or without ReactiveUI."
---
# View models

Code in a window is hard to test, because a test needs the window too. A **view model** holds the data and logic for one
screen and knows nothing about the controls. The window only connects the two.

RPF has no view model framework of its own. You can write a plain class, or use [ReactiveUI](../../reactiveui/index.md).

## Write a plain view model

A `BehaviorSignal<T>` is a stream you can also send values into. It keeps the newest value and sends it to each new
subscriber.

```csharp
using ReactiveUI.Primitives;
using ReactiveUI.Primitives.Signals;

namespace HelloRpf;

public sealed class SignUpViewModel : IDisposable
{
    private readonly BehaviorSignal<string> _userName = new(string.Empty);

    public SignUpViewModel() =>
        CanSignUp = _userName
            .Select(static name => name.Trim().Length >= 3)
            .Unique();

    public IObservable<bool> CanSignUp { get; }

    public void SetUserName(string name) => _userName.OnNext(name);

    public void Dispose() => _userName.Dispose();
}
```

The window sends what the user types to the view model, and shows what the view model reports.

```xml
<Window x:Class="HelloRpf.SignUpWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Sign up" Width="300" Height="160">
  <StackPanel Margin="16">
    <TextBox x:Name="UserName" />
    <Button x:Name="SignUp" Content="Sign up" />
  </StackPanel>
</Window>
```

```csharp
using System.Windows;
using System.Windows.Controls;
using ReactiveUI.Primitives;
using ReactiveUI.Primitives.Disposables;

namespace HelloRpf;

public partial class SignUpWindow : Window
{
    private readonly SignUpViewModel _model = new();
    private readonly MultipleDisposable _subscriptions = new();

    public SignUpWindow()
    {
        InitializeComponent();
        _subscriptions.Add(UserName.ObserveText().Subscribe(_model.SetUserName));
        _subscriptions.Add(_model.CanSignUp.Subscribe(ready => SignUp.IsEnabled = ready));
    }

    protected override void OnClosed(EventArgs e)
    {
        _subscriptions.Dispose();
        _model.Dispose();
        base.OnClosed(e);
    }
}
```

To only show a value, a [binding](../bindings.md) is simpler.

## Use ReactiveUI for the view model

ReactiveUI writes the property code for you, and adds commands and navigation. Its core `ReactiveUI` package does not
depend on a UI framework, so your view models can use it on every system.

!!! note

    RPF does not test ReactiveUI on the portable backend, so check your own app there. `ReactiveUI.WPF` is for Windows
    only, and a portable project cannot use it.

/// steps
1. **Add the core package.**

    ```bash
    dotnet add package ReactiveUI
    ```

2. **Start ReactiveUI when the app starts.** Give it RPF's sequencer, so its commands report results on the UI thread.
    This is `App.xaml.cs`.

    ```csharp
    using System.Windows;
    using ReactiveUI.Builder;
    using RPF.Reactive;

    namespace HelloRpf;

    public partial class App : Application
    {
        protected override void OnStartup(StartupEventArgs e)
        {
            base.OnStartup(e);
            RxAppBuilder.CreateReactiveUIBuilder()
                .WithMainThreadScheduler(Dispatcher.ToRpfSequencer())
                .WithCoreServices()
                .BuildApp();
        }
    }
    ```

3. **Write the view model.** `[Reactive]` writes a property that reports its changes. `WhenAnyValue` watches it.

    ```csharp
    using ReactiveUI;
    using ReactiveUI.SourceGenerators;

    namespace HelloRpf;

    public partial class GreeterViewModel : ReactiveObject
    {
        public GreeterViewModel() =>
            Greeting = this.WhenAnyValue(static x => x.Name, static (string name) => $"Hello, {name}");

        [Reactive]
        public partial string Name { get; set; } = string.Empty;

        public IObservable<string> Greeting { get; }
    }
    ```

4. **Connect the window.** RPF's methods watch the controls, and ReactiveUI holds the logic.

    ```csharp
    _subscriptions.Add(NameBox.ObserveText().Subscribe(name => _model.Name = name));
    _subscriptions.Add(_model.Greeting.Subscribe(greeting => Greeting.Text = greeting));
    ```
///

On the `WindowsWpf` backend you can add `ReactiveUI.WPF` instead. Follow the
[WPF installation guide](../../reactiveui/getting-started/installation/windows-presentation-foundation.md), which covers
`ReactiveWindow<T>` and `WhenActivated`.

Use the default `ReactiveUI` packages with `ToRpfSequencer()`, not the `.Reactive` ones. The `.Reactive` packages use a
different scheduler type.

## Choose what to use

| You want to | Use |
| --- | --- |
| React to a control: typing, clicks, size | RPF's `ObserveX()` methods |
| Test screen logic without a window | A view model |
| Get properties, commands and navigation written for you | ReactiveUI |
