---
Order: 1
description: "Recipes that filter, delay and join streams for common jobs in a window."
---
# Combine streams

One control is rarely the whole story. A button might need two boxes filled in, and a search should wait until the user
stops typing. These recipes join and shape streams with **operators**, methods that take a stream and return a new one.

The operators come from [ReactiveUI.Primitives](../../primitives/index.md), which the SDK adds for you. Each recipe uses
these lines:

```csharp
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using ReactiveUI.Primitives;
using ReactiveUI.Primitives.Disposables;
using ReactiveUI.Primitives.Signals;
using RPF.Reactive;
```

Each one also keeps its subscriptions in a group, and disposes the group when the window closes.
[Threads and lifetime](lifetime-and-threads.md#dispose-subscriptions-together) shows the whole window.

```csharp
private readonly MultipleDisposable _subscriptions = new();
```

## Turn a button on when two boxes have text

`SyncLatest` joins the newest value of each stream. It runs your function each time either one changes.

```xml
<StackPanel Margin="12">
  <TextBox x:Name="FirstName" />
  <TextBox x:Name="LastName" />
  <Button x:Name="Register" Content="Register" />
</StackPanel>
```

```csharp
_subscriptions.Add(FirstName.ObserveText()
    .SyncLatest(
        LastName.ObserveText(),
        static (first, last) => !string.IsNullOrWhiteSpace(first) && !string.IsNullOrWhiteSpace(last))
    .Unique()
    .Subscribe(ready => Register.IsEnabled = ready));
```

Both boxes send their current text when you subscribe, so the button starts in the right state. `Unique` drops a value
that equals the one before it.

## Search as the user types

A search should wait for a pause. It should also drop the answer to an older search.

```xml
<DockPanel Margin="12">
  <TextBox x:Name="Query" DockPanel.Dock="Top" />
  <ListBox x:Name="Results" />
</DockPanel>
```

```csharp
var ui = Dispatcher.ToRpfSequencer();

_subscriptions.Add(Query.ObserveText()
    .Select(static text => text.Trim())
    .Calm(TimeSpan.FromMilliseconds(300), ui)
    .Unique()
    .Select(static text => Signal.FromAsync(token => SearchAsync(text, token)))
    .SwitchTo()
    .ObserveOn(ui)
    .Subscribe(found => Results.ItemsSource = found));
```

```csharp
private static async Task<string[]> SearchAsync(string text, CancellationToken token)
{
    string[] fruit = ["apple", "banana", "cherry", "grape", "mango"];

    // Stands in for a call to a database or web service.
    await Task.Delay(200, token).ConfigureAwait(false);
    return Array.FindAll(fruit, item => item.Contains(text, StringComparison.OrdinalIgnoreCase));
}
```

1. `Calm` waits until no key has arrived for 300 milliseconds.
2. `Unique` skips a search for the same text as last time.
3. `Signal.FromAsync` turns the task into a stream.
4. `SwitchTo` follows only the newest search, and cancels the older one.
5. `ObserveOn(ui)` brings the answer back to the UI thread, the only thread that may change a control.

!!! warning

    One error ends the stream, and later typing then does nothing. Catch the errors you expect inside `SearchAsync` and
    return an empty array.

## Merge several buttons

`Blend` sends every value from every stream as it arrives.

```csharp
_subscriptions.Add(Signal.Blend(
        BoldButton.ObserveClick().Select(static _ => "bold"),
        ItalicButton.ObserveClick().Select(static _ => "italic"))
    .Subscribe(style => Status.Text = $"You chose {style}"));
```

## Pick an operator

| Operator | What it does |
| --- | --- |
| [`Select`](../../primitives/transformation.md) | Changes each value. |
| [`Where`](../../primitives/filtering.md) | Lets through only the values that pass a test. |
| [`Unique`](../../primitives/filtering.md) | Drops a value that equals the one before it. |
| [`Calm`](../../primitives/time.md) | Waits for a quiet period, then sends the newest value. |
| [`SyncLatest`](../../primitives/combination.md) | Joins the newest value of two or more streams. |
| [`Blend`](../../primitives/combination.md) | Merges several streams into one. |
| [`SwitchTo`](../../primitives/combination.md) | Follows only the newest inner stream. |

[ReactiveUI.Primitives](../../primitives/index.md) lists every operator.
