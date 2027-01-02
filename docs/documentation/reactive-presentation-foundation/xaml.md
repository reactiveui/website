---
Order: 6
description: "See which elements the portable XAML compiler accepts, and how to create the others."
---
# XAML

RPF uses WPF's XAML, so the files you know keep working. The `Portable` backend has its own XAML compiler, and that
compiler accepts a set list of elements and attributes. This page shows what is on the list and what to do about the
rest. The `WindowsWpf` backend uses Microsoft's compiler and has no such list.

## How XAML becomes your window

When you build, RPF reads each `.xaml` file and writes a C# file from it. The C# compiler then builds that file with
your code-behind.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Roboto, Helvetica, Arial, sans-serif", "fontSize": "15px", "primaryColor": "#DCE9FF", "primaryBorderColor": "#6C8EC4", "primaryTextColor": "#0B2447", "secondaryColor": "#E3F2E8", "secondaryBorderColor": "#7FA88C", "secondaryTextColor": "#12301C", "tertiaryColor": "#F3E5F5", "tertiaryBorderColor": "#A98BB0", "tertiaryTextColor": "#2E1437", "lineColor": "#7B8699", "textColor": "#1B1F27", "noteBkgColor": "#FFF4D6", "noteBorderColor": "#C9A94F", "noteTextColor": "#3A2A00", "actorBkg": "#DCE9FF", "actorBorder": "#6C8EC4", "actorTextColor": "#0B2447", "signalColor": "#7B8699", "signalTextColor": "#1B1F27", "labelBoxBkgColor": "#F1F3F8", "labelBoxBorderColor": "#A7AEBB", "edgeLabelBackground": "#F7F9FC", "clusterBkg": "#F7F9FC", "clusterBorder": "#C9D1DE"}}}%%
flowchart LR
    classDef view fill:#DCE9FF,stroke:#6C8EC4,color:#0B2447
    classDef vm fill:#E3F2E8,stroke:#7FA88C,color:#12301C
    classDef model fill:#F3E5F5,stroke:#A98BB0,color:#2E1437
    classDef neutral fill:#F1F3F8,stroke:#A7AEBB,color:#1B1F27
    Xaml([".xaml file"]):::view --> Compiler(["RPF XAML compiler"]):::model
    Compiler --> Generated(["Generated C#"]):::neutral
    Generated --> CSharp(["C# compiler"]):::model
    Code(["Code-behind"]):::vm --> CSharp
    CSharp --> App(["Your app"]):::neutral
```

A mistake in your XAML therefore stops the build, with the file and line, instead of failing when a user opens the
window.

The SDK finds `App.xaml` and every other `.xaml` file in your project folder. To use a file from somewhere else, list it
and give it a path inside your app:

```xml
<ItemGroup>
  <Page Include="../Shared/AboutView.xaml" Link="Views/AboutView.xaml" />
</ItemGroup>
```

## Check which elements the compiler accepts

These are the main elements the portable compiler accepts:

| Group | Elements |
| --- | --- |
| App and screens | `Application`, `Window`, `Page`, `PageFunction`, `UserControl` |
| Layout | `Grid`, `RowDefinition`, `ColumnDefinition`, `StackPanel`, `DockPanel`, `WrapPanel`, `Canvas`, `UniformGrid`, `Border`, `Decorator`, `ScrollViewer`, `GridSplitter` |
| Controls | `Button`, `RepeatButton`, `CheckBox`, `RadioButton`, `Label`, `TextBlock`, `TextBox`, `PasswordBox`, `RichTextBox`, `Slider`, `ProgressBar`, `ScrollBar`, `Thumb`, `GroupBox`, `Expander`, `Separator`, `Image`, `MediaElement`, `WebBrowser`, `Viewport3D`, `ToolTip`, `Popup`, `Control`, `ContentControl`, `HeaderedContentControl` |
| Lists and menus | `ItemsControl`, `HeaderedItemsControl`, `ListBox`, `ListBoxItem`, `ComboBox`, `ComboBoxItem`, `TabControl`, `TabItem`, `Menu`, `MenuItem` |
| Styles and resources | `ResourceDictionary`, `Style`, `Setter`, `ControlTemplate`, `DataTemplate`, `ContentPresenter`, `ItemsPresenter`, `SolidColorBrush`, `LinearGradientBrush`, `GradientStop` |
| Documents | `FlowDocument`, `Paragraph`, `Run`, `Span`, `Bold`, `Italic`, `Underline`, `Hyperlink`, `LineBreak`, `Section`, `List`, `ListItem`, `Table`, `TableRowGroup`, `TableRow`, `TableCell` |

Your own controls work too. Map a prefix to your namespace, such as `xmlns:local="clr-namespace:HelloRpf"`, then write
`<local:Gauge />`.

These common elements are not on the list: `DataGrid`, `ListView`, `TreeView`, `ToggleButton`, `Rectangle`, `Ellipse` and
`Frame`. RPF has all of them. You create them in C#.

## Create the other elements in C#

An element the compiler does not know stops the build with `RPF1001`, such as `Unsupported element 'DataGrid'.` Give a
panel a name in your XAML:

```xml
<DockPanel x:Name="Root" />
```

Then add the control after `InitializeComponent()`:

```csharp
public OrdersWindow()
{
    InitializeComponent();
    Root.Children.Add(new DataGrid { ItemsSource = _orders });
}
```

Do the same for an attribute or event the compiler rejects. Name the element with `x:Name`, then set the property or add
the handler with `+=` in C#.

## Work around the other limits

- **Some properties need C#.** `WindowStartupLocation`, `ShutdownMode`, `FlowDirection` and `Cursor` are examples.
- **Only common events connect in XAML.** `Click`, `Loaded`, `KeyDown` and `TextChanged` work. `MouseDown` and `Closing`
  do not.
- **Few `x:` names work.** Use `x:Class`, `x:Name`, `x:Key`, `x:DataType` and `x:TypeArguments`. Others are errors.
- **Triggers and states are limited.** `EventTrigger`, `VisualStateManager` and `x:Array` are not supported.
- **Resource keys** must be text or `{x:Type ...}`, not `{x:Static ...}`.

## Load XAML while the app runs

`XamlReader` builds objects from XAML text. Use it for a layout that you do not know when you build.

```csharp
const string Markup = """
    <Button xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            Content="Loaded at run time" />
    """;

var button = (Button)XamlReader.Parse(Markup);
```

Text loaded this way cannot use `x:Class` or name event handlers. Connect events in C# afterwards.

!!! warning

    XAML text can create any object. Only load it from a source you trust.

For the language itself, read RPF's
[XAML guide](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/fundamentals/xaml.md). It also
has guides to [styles](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/fundamentals/styles-and-triggers.md),
[templates](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/fundamentals/templates.md) and
[themes](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/fundamentals/themes.md).
