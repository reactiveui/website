---
Order: 8
description: "Turn typing, clicks and other changes in a control into streams you can filter and combine."
---
# Observe properties and events

A screen reacts to many things: typing, clicks, window changes and finished downloads. With event handlers, each one
needs its own method, and you must remember to remove it.

RPF gives each public property and event of a WPF control a method that returns an **observable**. An observable is a
stream of values that arrive over time. You **subscribe** to run your code for each value, and dispose the subscription
to stop. [Reactive programming](../../reactive-programming/index.md) explains streams from the start.

These methods come with the SDK and work on both [backends](../backends.md).

## Watch a property

Put `Observe` in front of the property name. You receive the current value at once, then each change.

```csharp
using System.Windows.Controls;
using ReactiveUI.Primitives;

IDisposable subscription = NameBox.ObserveText()
    .Subscribe(name => Greeting.Text = $"Hello, {name}");

// Later, when you no longer want updates:
subscription.Dispose();
```

The stream has the type of the property. `ObserveText()` gives `string`, and `ObserveIsChecked()` gives `bool?`.

To react to changes only, drop the first value with `Skip(1)`:

```csharp
IDisposable unsaved = NameBox.ObserveText()
    .Skip(1)
    .Subscribe(_ => Status.Text = "You have unsaved changes");
```

## Watch an event

Put `Observe` in front of the event name. You receive the event's arguments each time it happens, and nothing when you
subscribe.

```csharp
using System.Windows.Controls.Primitives;

IDisposable clicks = SaveButton.ObserveClick()
    .Subscribe(_ => Status.Text = "Saved");
```

Events where you change the arguments work too. Setting `Cancel` here keeps the window open:

```csharp
IDisposable closing = this.ObserveClosing()
    .Subscribe(e => e.Cancel = _hasUnsavedChanges);
```

For one event that needs a few lines of code, an ordinary `+=` handler is simpler. For an app action such as Save, use a
[command](../bindings.md#run-an-action-with-a-command).

## Find the method you need

| You want to watch | Call | You receive |
| --- | --- | --- |
| A property `X` | `element.ObserveX()` | The property's type |
| An attached property, such as `Grid.Row` | `Grid.ObserveRow(element)` | The property's type |
| An event `E` | `element.ObserveE()` | The event arguments |
| An attached event, such as `Mouse.MouseDown` | `Mouse.ObserveMouseDown(element)` | The event arguments |
| A static event | `Owner.ObserveE()` | The event arguments |
| A property of your own control | `element.ObserveValue(Gauge.LevelProperty)` | `object?` |

If a property and an event share a name, the event's method ends in `Event`.

!!! note

    If the compiler cannot find a method, check your `using` lines. Each method lives in the namespace of the type that
    declares the member. `IsChecked` and `Click` need `System.Windows.Controls.Primitives`.

## Watch your own control

Your own controls and third-party controls have no ready-made methods. Pass the property's identifier to `ObserveValue`
and cast the value. An **identifier** is the static field that registers a WPF property, such as `Gauge.LevelProperty`.

```csharp
using ReactiveUI.Primitives;
using RPF.Reactive;

IDisposable level = gauge.ObserveValue(Gauge.LevelProperty)
    .Select(static value => (double)value!)
    .Subscribe(value => Status.Text = $"{value:0}%");
```

If you watch it in several places, write the typed method once:

```csharp
public static class GaugeObservables
{
    extension(Gauge gauge)
    {
        public IObservable<double> ObserveLevel() =>
            gauge.ObserveValue(Gauge.LevelProperty)
                .Select(static value => (double)value!);
    }
}
```

## Where to go next

- [Combine streams](combining.md) has recipes: turn a button on, search as you type, and merge several buttons.
- [Threads and lifetime](lifetime-and-threads.md) shows when to dispose, and how to bring background results to the
  screen.
- [View models](view-models.md) keeps this logic out of the window, with or without ReactiveUI.
