---
Order: 7
description: "Connect a screen to your data, with bindings that the build checks, and run actions with commands."
---
# Bindings and commands

Copying values between your data and your controls by hand is easy to get wrong. A **binding** links the two. When one
changes, the other updates. Bindings work as they do in WPF, and the portable backend adds a kind that the build checks.

## Bind a screen to a view model

A **view model** is a class that holds the data and actions for one screen. It knows nothing about the controls.

/// steps
1. **Write the view model.** It raises `PropertyChanged` so the screen knows when a value changes. `Greeting` depends on
    `Name`, so the setter reports both.

    ```csharp
    using System.ComponentModel;
    using System.Runtime.CompilerServices;

    namespace HelloBinding;

    public sealed class GreetingViewModel : INotifyPropertyChanged
    {
        private string _name = "Ada";

        public event PropertyChangedEventHandler? PropertyChanged;

        public string Name
        {
            get => _name;
            set
            {
                if (_name == value)
                {
                    return;
                }

                _name = value;
                Notify();
                Notify(nameof(Greeting));
            }
        }

        public string Greeting => $"Hello, {Name}";

        private void Notify([CallerMemberName] string? property = null) =>
            PropertyChanged?.Invoke(this, new(property));
    }
    ```

2. **Bind the controls.** `{Binding Name}` means "use the `Name` property of the data".
    `UpdateSourceTrigger=PropertyChanged` saves each letter as the user types. Without it, a text box saves when it loses
    focus.

    ```xml
    <Window x:Class="HelloBinding.MainWindow"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            Title="Hello" Width="300" Height="150">
      <StackPanel Margin="12">
        <TextBox Text="{Binding Name, UpdateSourceTrigger=PropertyChanged}" />
        <TextBlock Text="{Binding Greeting}" />
      </StackPanel>
    </Window>
    ```

3. **Give the window its data.** Every element inside the window reads from its `DataContext`.

    ```csharp
    using System.Windows;

    namespace HelloBinding;

    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
            DataContext = new GreetingViewModel();
        }
    }
    ```
///

!!! warning

    A misspelled name in `{Binding}` does not stop the build or the app. The control shows nothing, or an old value.

ReactiveUI can write the property code for you. See
[Use ReactiveUI for the view model](reactive/view-models.md#use-reactiveui-for-the-view-model).

## Let the build check a binding

`{x:Bind}` is a **compiled binding**. The build checks the property name and turns the binding into plain C#, so a
misspelled name stops the build. WPF does not have it.

| | `{Binding}` | `{x:Bind}` |
| --- | --- | --- |
| Wrong property name | You find out when the app runs. | The build fails. |
| How it reads your property | It looks the name up while the app runs. | It calls the property directly. |
| Backends | Both | `Portable` only |

Prefer `{x:Bind}` in an app that builds only for `Portable`. Use `{Binding}` in XAML that must also build for Microsoft's
WPF.

Add `x:DataType` to say what type the data will be. You still set `DataContext` in C#.

```xml
<Window x:Class="HelloBinding.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:local="clr-namespace:HelloBinding"
        x:DataType="local:GreetingViewModel"
        Title="Hello" Width="300" Height="150">
  <StackPanel Margin="12">
    <TextBox Text="{x:Bind Name, UpdateSourceTrigger=PropertyChanged}" />
    <TextBlock Text="{x:Bind Greeting}" />
  </StackPanel>
</Window>
```

A template does not take its type from the window, so give each one its own `x:DataType`:

```xml
<ListBox ItemsSource="{x:Bind People}">
  <ListBox.ItemTemplate>
    <DataTemplate x:DataType="local:Person">
      <TextBlock Text="{x:Bind Name}" />
    </DataTemplate>
  </ListBox.ItemTemplate>
</ListBox>
```

A path can follow properties (`Address.City`) and indexes (`People[0].Name`). It cannot call a method. Put a calculation
in a property on your class instead.

## Run an action with a command

A **command** is an object that stands for an action, such as Save. A button runs it, and turns itself off when the
command says it cannot run.

```csharp
public sealed class SaveCommand(Action save, Func<bool> canSave) : ICommand
{
    public event EventHandler? CanExecuteChanged;

    public bool CanExecute(object? parameter) => canSave();

    public void Execute(object? parameter) => save();

    public void Refresh() => CanExecuteChanged?.Invoke(this, EventArgs.Empty);
}
```

Expose it as a property on the view model and bind to it:

```xml
<Button Content="Save" Command="{Binding Save}" />
```

Call `Refresh` each time the answer from `canSave` changes. Otherwise the button keeps its old state.

If you use ReactiveUI, [`ReactiveCommand`](../reactiveui/handbook/commands/index.md) is a ready-made command. It also
handles async work, errors and when the command can run.

### Add a keyboard shortcut

The portable XAML compiler does not accept a `{Binding}` as the `Command` of a key binding. Create it in C#, after
`InitializeComponent()`:

```csharp
InputBindings.Add(new KeyBinding(viewModel.Save, Key.S, ModifierKeys.Control));
```

!!! warning

    A `MouseBinding` does not run its command yet. Handle the mouse event and run the command there.

## Binding or stream?

| You want to | Use |
| --- | --- |
| Show a value from the view model | A binding |
| Run an action when the user clicks | A command |
| Filter, delay or join values before you use them | [A stream](reactive/index.md) |

RPF's [data guides](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/data/README.md) cover
converters, collections, validation and templates.
