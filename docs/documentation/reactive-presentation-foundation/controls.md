---
Order: 9
description: "Find the guide for each control, panel and dialog, and see which ones need C#."
---
# Controls

RPF has the same controls as WPF, with the same names and properties. This page helps you pick one and links to its
guide in the RPF repository. Each guide starts with a small working example, then lists the control's limits.

Some controls need C#, because the portable XAML compiler does not accept them. The tables mark the most common of
these. [Create the other elements in C#](xaml.md#create-the-other-elements-in-c) shows how. On the `WindowsWpf` backend,
all of them work in XAML.

## Start with these

Most windows need only a few controls. A `Grid` or `StackPanel` arranges them. A `TextBlock` shows text, a `TextBox`
takes input and a `Button` runs an action.

```xml
<Window x:Class="HelloRpf.LoginWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Sign in" Width="320" Height="180">
  <Grid Margin="16">
    <Grid.RowDefinitions>
      <RowDefinition Height="Auto" />
      <RowDefinition Height="Auto" />
      <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <Grid.ColumnDefinitions>
      <ColumnDefinition Width="Auto" />
      <ColumnDefinition Width="*" />
    </Grid.ColumnDefinitions>

    <TextBlock Text="User name" Margin="0,0,8,8" />
    <TextBox x:Name="UserName" Grid.Column="1" Margin="0,0,0,8" />
    <TextBlock Text="Password" Grid.Row="1" Margin="0,0,8,8" />
    <PasswordBox x:Name="Password" Grid.Row="1" Grid.Column="1" Margin="0,0,0,8" />
    <Button Content="Sign in" Grid.Row="2" Grid.Column="1" />
  </Grid>
</Window>
```

## Arrange a window

| Control | Use it for |
| --- | --- |
| [Grid](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/grid.md) | Rows and columns. |
| [StackPanel](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/stack-panel.md) | Elements in one column or row. |
| [DockPanel](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/dock-panel.md) | Elements attached to the edges. |
| [WrapPanel](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/wrap-panel.md) | A row that starts a new line when it is full. |
| [Canvas](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/canvas.md) | Exact positions that you choose. |
| [ScrollViewer](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/scroll-viewer.md) | Content that does not fit. |
| [TabControl](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/tab-control.md) | Several pages that share one space. |
| [Window](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/window.md) | The frame around it all. |

## Take input

| Control | Use it for |
| --- | --- |
| [Button](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/button.md) | Running an action. |
| [TextBox](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/text-box.md) | Plain text. |
| [PasswordBox](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/password-box.md) | Secret text. |
| [RichTextBox](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/rich-text-box.md) | Text with formatting. |
| [CheckBox](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/check-box.md) | One choice that is on or off. |
| [RadioButton](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/radio-button.md) | One choice from a group. |
| [ToggleButton](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/toggle-button.md) | A button that stays pressed. Needs C#. |
| [Slider](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/slider.md) | A number the user drags. |
| [DatePicker](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/date-picker.md) | A date. |

## Show a list

| Control | Use it for |
| --- | --- |
| [ListBox](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/list-box.md) | An open list the user picks from. |
| [ComboBox](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/combo-box.md) | A drop-down list. |
| [ItemsControl](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/items-control.md) | A list with nothing to pick. |
| [ListView](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/list-view.md) | Columns to read. Needs C#. |
| [DataGrid](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/data-grid.md) | Columns to sort and edit. Needs C#. |
| [TreeView](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/tree-view.md) | Items inside items. Needs C#. |

Long lists stay quick because RPF creates controls only for the items on screen. RPF's
[virtualization guide](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/virtualization.md)
explains how to keep it that way.

## Show menus and dialogs

| Control | Use it for |
| --- | --- |
| [Menu](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/menu.md) | The menu at the top of a window. |
| [ContextMenu](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/context-menu.md) | The right-click menu. |
| [ToolTip](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/tool-tip.md) | A hint under the pointer. |
| [MessageBox](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/message-box.md) | A short message with buttons. |
| [File dialogs](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/file-dialogs.md) | Picking a file or folder. |
| [Ribbon](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/ribbon.md) | A tabbed toolbar. Add the [`RPF.Ribbon` package](installation.md#add-the-optional-packages). |

## Show pictures, media and web pages

| Control | Use it for |
| --- | --- |
| [Image](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/image.md) | A picture. |
| [MediaElement](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/media-element.md) | Video and sound. Needs FFmpeg. |
| [WebBrowser](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/web-browser.md) | Web pages. Needs the Servo engine. |
| [Viewport3D](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/viewport-3d.md) | A 3D scene. |

[Platforms](platforms.md#add-what-optional-features-need) explains how to supply FFmpeg and Servo.

## Write your own

Build a [UserControl](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/user-control.md)
when you want to reuse a group of controls. Write a
[custom control](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/custom-controls.md)
when others must be able to replace its look.

The [full list of controls](https://github.com/reactiveui/ReactivePresentationFoundation/blob/main/docs/controls/README.md)
has every guide, including the less common ones.
