---
Order: 2
description: "Dispose subscriptions at the right time, and bring background results to the screen."
---
# Threads and lifetime

A subscription keeps running until you dispose it. It also runs your code on whichever thread sent the value, and only
the UI thread may change a control. This page shows where to dispose, and how to get back to the UI thread.

## Dispose subscriptions together

Put the subscriptions in a `MultipleDisposable`. Subscribe after `InitializeComponent()`, and dispose the group when the
window closes.

```csharp
using System.Windows;
using System.Windows.Controls;
using ReactiveUI.Primitives;
using ReactiveUI.Primitives.Disposables;

namespace HelloRpf;

public partial class EditorWindow : Window
{
    private readonly MultipleDisposable _subscriptions = new();

    public EditorWindow()
    {
        InitializeComponent();
        _subscriptions.Add(NameBox.ObserveText()
            .Subscribe(name => Title = $"Editing {name}"));
    }

    protected override void OnClosed(EventArgs e)
    {
        _subscriptions.Dispose();
        base.OnClosed(e);
    }
}
```

!!! warning

    Call `Add`, as above, and not `DisposeWith`. On the portable backend, `DisposeWith` builds and then throws
    `MissingMethodException` when the app runs.

## Subscribe in a user control

A user control can leave the screen and come back. Subscribe when it loads, and clear the group when it unloads. `Clear`
disposes everything and lets you add more later. `Dispose` closes the group for good.

```csharp
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using ReactiveUI.Primitives;
using ReactiveUI.Primitives.Disposables;

namespace HelloRpf;

public partial class VolumePanel : UserControl
{
    private readonly MultipleDisposable _subscriptions = new();

    public VolumePanel()
    {
        InitializeComponent();
        Loaded += OnLoaded;
        Unloaded += OnUnloaded;
    }

    private void OnLoaded(object sender, RoutedEventArgs e)
    {
        _subscriptions.Clear();
        _subscriptions.Add(Volume.ObserveValue()
            .Subscribe(value => Readout.Text = $"{value:0}"));
    }

    private void OnUnloaded(object sender, RoutedEventArgs e) => _subscriptions.Clear();
}
```

`Clear` at the start of `OnLoaded` stops you subscribing twice if `Loaded` runs again.

## Know what can leak

A subscription holds your code, and your code often holds your window. If the thing you watch lives longer than the
window, it keeps the window in memory.

| You watch | Risk if you forget to dispose |
| --- | --- |
| A control in the same window | Low. Both are freed together. |
| The main window, the application or a shared object | High. It keeps your window alive. |
| A static event | Very high. It lasts until the app ends. |

Dispose every subscription anyway, so the habit is in place.

## Bring a background result to the screen

Slow work on the UI thread freezes the window. Do it on another thread, then move the result back.

A **sequencer** decides when and on which thread work runs. `ToRpfSequencer()` makes one from the window's `Dispatcher`,
the object that runs work on the UI thread. `ObserveOn` then sends each value through it.

```csharp
using ReactiveUI.Primitives;
using ReactiveUI.Primitives.Signals;
using RPF.Reactive;

var ui = Dispatcher.ToRpfSequencer();

_subscriptions.Add(Signal.FromAsync(token => Task.Run(() => CountWords(path, token), token))
    .ObserveOn(ui)
    .Subscribe(
        count => Status.Text = $"{count} words",
        error => Status.Text = error.Message));
```

`CountWords` is your own slow method. The second lambda runs if it fails. If you dispose the subscription first, the
token is canceled.

For a single result, `await Task.Run(...)` in an `async` event handler is simpler. It returns to the UI thread for you.

!!! warning

    Never wait for a task with `.Result` or `.Wait()` on the UI thread. The window can stay frozen.

## Stay on the UI thread when you subscribe

Call `ObserveX()` and `Subscribe` on the UI thread. Dispose there too.

On `WindowsWpf`, disposing a property subscription on another thread throws `InvalidOperationException`. The portable
backend allows it.

An operator that uses time, such as `Calm`, sends its value on a background thread unless you pass it a sequencer:

```csharp
_subscriptions.Add(Query.ObserveText()
    .Calm(TimeSpan.FromMilliseconds(300), ui)
    .Subscribe(text => Status.Text = text));
```

[Scheduling](../../primitives/scheduling.md) explains sequencers in full.
