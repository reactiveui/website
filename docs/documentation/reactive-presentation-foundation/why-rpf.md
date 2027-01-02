---
Order: 1
description: "See what RPF adds to WPF, and what to check before you choose it."
---
# Why use RPF?

A WPF app runs on Windows. To reach Linux or macOS, you usually rewrite its screens in another framework. RPF keeps
the WPF API and replaces what is underneath, so the same XAML and C# can run on all three systems.

This page shows what you gain, what is not finished, and when another choice suits you better.

## What changes from WPF

| WPF | RPF |
| --- | --- |
| Runs on Windows. | Runs on Windows, Linux and macOS. |
| Draws through DirectX. | Draws through Skia, a graphics library that works on each desktop system. |
| You watch a control with event handlers and callbacks. | You can also watch each public property and event as a typed stream. |
| Compiles XAML to a binary format that the app reads when it runs. | Compiles XAML to C# when you build. |
| Has one implementation. | Has two **backends**, chosen by one setting: Microsoft's WPF, or RPF's own runtime. |

A backend is the implementation that runs and draws your app. [Choose a backend](backends.md) explains both.

## Keep what you know

A `Button` is still a `Button`, and a binding is still a binding. Books, tutorials and answers written for WPF still
apply.

On Windows, the same project can still build against Microsoft's WPF. You can move an existing app one step at a time
and compare the two as you go. [Migrate a WPF app](migrate-from-wpf.md) shows how.

## Watch a control without event handlers

Here is one job done two ways: show a greeting that follows a text box. With an event handler, you set the first value
by hand and remember to remove the handler.

```csharp
public MainWindow()
{
    InitializeComponent();
    Greeting.Text = $"Hello, {NameBox.Text}";
    NameBox.TextChanged += OnNameChanged;
    Closed += (_, _) => NameBox.TextChanged -= OnNameChanged;
}

private void OnNameChanged(object sender, TextChangedEventArgs e) =>
    Greeting.Text = $"Hello, {NameBox.Text}";
```

With RPF, one stream starts with the current value and sends each change.

```csharp
_greeting = NameBox.ObserveText()
    .Subscribe(name => Greeting.Text = $"Hello, {name}");
```

| | Event handler | Stream |
| --- | --- | --- |
| First value | You set it by hand. | It arrives when you subscribe. |
| Value type | You read the value back from the control. | You receive a `string`. |
| Clean-up | You remove each handler. | You dispose one subscription. |
| Combining values | You write the logic in each handler. | You filter, delay and join streams. |

These methods work on both backends, so a Windows-only app can use them too.
[Observe properties and events](reactive/index.md) covers them in full.

## Find mistakes when you build

RPF writes C# from your XAML when you build. A wrong element or value stops the build and names the file and line.
[Compiled bindings](bindings.md#let-the-build-check-a-binding) do the same for a misspelled property name.

## What RPF does not do yet

Check this list before you choose RPF's own runtime, which is the `Portable` backend.

- **XAML:** the portable compiler accepts a set list of elements. You create the others in C#.
  [XAML](xaml.md) has the list.
- **Publishing:** a portable app cannot be published trimmed, as Native AOT, as a single file or with ReadyToRun.
- **Linux:** windows need a Wayland session. X11, the older Linux display system, is not supported.
- **macOS:** support is early. RPF does not give you a finished way to build, sign and notarize an `.app` bundle.
- **Windows features:** types that wrap Windows itself, such as `WindowsFormsHost` and Direct3D surfaces, need Windows.
- **WPF behavior:** some types behave differently or are partly done. RPF keeps a list of
  [missing and partial WPF API](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/missing-api-by-assembly.md).

## When to choose something else

| Your case | A better fit today |
| --- | --- |
| The app ships on Windows only and uses a feature in the list above. | WPF. You can still add RPF's streams to it. |
| You need a finished framework for a production app on several systems. | A released framework, such as Avalonia or Uno Platform. |
| You need phones or a web browser. | Avalonia, Uno Platform or .NET MAUI. RPF is for desktop apps. |
| You must publish with Native AOT or trimming. | A framework that supports it. A portable RPF app cannot. |

RPF's own [framework comparison](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/comparisons/other-ui-frameworks.md)
covers more cases, with sources.

## How fast is it?

One recorded test runs the same dashboard on WPF and on RPF's portable backend, on Windows with .NET 10. RPF updated
bound values about 7% to 41% faster, depending on how many items were on screen. Layout was about 12% to 15% slower in
two sizes, and showed no clear difference in the third.

It is one app on one machine, so measure your own. RPF's
[performance page](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/performance.md) has every
figure and the test conditions.

## RPF and ReactiveUI

RPF and [ReactiveUI](../reactiveui/index.md) solve different problems. RPF is the framework that shows your windows.
ReactiveUI helps you write the view models behind them. You can use either one alone.
[Use ReactiveUI with RPF](reactive/view-models.md#use-reactiveui-for-the-view-model) shows them together.
