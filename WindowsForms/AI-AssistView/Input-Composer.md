---
layout: post
title: Input Composer in Windows Forms AI AssistView | Syncfusion
description: Choose the composer layout, style the input area and send button, and read attachments in the Syncfusion Windows Forms AI AssistView control.
platform: windowsforms
control: SfAIAssistView
documentation: ug
---

# Input Composer in Windows Forms AI AssistView

The input composer is the area where users type a prompt, attach files and send a message. In SfAIAssistView, the composer uses one of two layouts, and you can change its colors, corner radius, shadow, focus glow and send button without changing layout code.

This guide explains the layout modes, the composer styling properties, the send button, and how attachments reach your application.

## Prerequisites

- An `SfAIAssistView` control named `sfAIAssistView1` is added to the form. See [Getting Started](https://help.syncfusion.com/windowsforms/ai-assistview/getting-started) for setup details.
- The following `using` directives are included in your file:

{% tabs %}

{% highlight c# %}
using System;
using System.Collections.ObjectModel;
using System.Drawing;
using System.Windows.Forms;
using Syncfusion.WinForms.AIAssistView;
{% endhighlight %}

{% endtabs %}

## Input Layout Modes

The `InputLayoutMode` property selects the composer layout for the active conversation. The Empty View uses the same property unless `EmptyViewInputLayoutMode` is set.

| Mode | Layout |
|------|--------|
| `Collapsed` | One inline row: the text input, then the attachment button and the send button. This is the default. |
| `Expanded` | Two rows: the text input on top, and an action row below with the attachment button, the toolbar or agent selector, and the send button. |

{% tabs %}

{% highlight c# %}
sfAIAssistView1.InputLayoutMode = InputLayoutMode.Expanded;             // two rows in the conversation
sfAIAssistView1.EmptyViewInputLayoutMode = InputLayoutMode.Collapsed;   // one row in the Empty View
{% endhighlight %}

{% endtabs %}

![Input composer in the Collapsed layout mode](aiassistview_images/windowsforms-aiassistview-emptyviewinputlayoutmode_collapsed.png)

`EmptyViewInputLayoutMode` is `null` by default. In that state, the Empty View keeps its two-row look until you set it to `InputLayoutMode.Collapsed`.

## Send Button Visibility

The `DisableSendButtonWhenEmpty` property controls how the send button looks while the composer is empty.

- `true` (default): the send button shows in a disabled state from the first paint.
- `false`: the send button is hidden until the composer has content.

Once you assign `DisableSendButtonWhenEmpty`, it takes precedence over `SendButtonVisibilityMode`.

{% tabs %}

{% highlight c# %}
sfAIAssistView1.DisableSendButtonWhenEmpty = false;   // hide the send button until the user types
{% endhighlight %}

{% endtabs %}

## Pending Attachments

The `Attachments` collection holds the files that the user adds before sending. The composer shows each item as a chip in its header. Items come from the built-in `+` menu, or from your application.

When the user sends the message, the composer copies `Attachments` into `TextMessage.Attachments`, raises `PromptRequest`, and then clears `Attachments`. See [Input Toolbar](https://help.syncfusion.com/windowsforms/ai-assistview/input-toolbar) for the attachment workflow and the `AttachmentItem` properties.

- **Track pending files:** subscribe to `CollectionChanged` on `sfAIAssistView1.Attachments` to follow files added or removed before the message is sent.
- **Pre-fill attachments:** add `AttachmentItem` instances to `sfAIAssistView1.Attachments`.
- **Read sent attachments:** in the `PromptRequest` handler, read `((TextMessage)e.Message).Attachments`.

{% tabs %}

{% highlight c# %}
sfAIAssistView1.PromptRequest += (sender, e) =>
{
    var textMessage = e.Message as TextMessage;
    if (textMessage == null || textMessage.Attachments == null) return;

    foreach (AttachmentItem attachment in textMessage.Attachments)
    {
        string name = attachment.FileName;
        string path = attachment.FilePath;
        byte[] bytes = attachment.FileContent;
    }
};
{% endhighlight %}

{% endtabs %}

### Replacing the Attachment Menu

Set `e.Handled` to `true` in the `AttachmentButtonClicked` handler to suppress the built-in file picker. Then add the `AttachmentItem` objects yourself.

{% tabs %}

{% highlight c# %}
sfAIAssistView1.AttachmentButtonClicked += (sender, e) =>
{
    e.Handled = true;   // skip the built-in file picker

    using (var dialog = new OpenFileDialog { Title = "Select a file to attach" })
    {
        if (dialog.ShowDialog() != DialogResult.OK) return;

        var fileInfo = new System.IO.FileInfo(dialog.FileName);
        sfAIAssistView1.Attachments.Add(new AttachmentItem
        {
            FileName = fileInfo.Name,
            FileSize = fileInfo.Length.ToString("N0") + " bytes",
            FileExtension = fileInfo.Extension,
            FilePath = fileInfo.FullName
        });
    }
};
{% endhighlight %}

{% endtabs %}

## Enums

| Enum | Values |
|------|--------|
| [`InputLayoutMode`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_InputLayoutMode) | `Collapsed` (single inline row, default), `Expanded` (input row above an action row). |
| `SendButtonAppearance` | `Circle`, `Square` (default), `Custom`. Only `Custom` uses `CornerRadius`. |
| `SendButtonIconStyle` | `Arrow` (thin-stroke up arrow, default), `FilledArrow` (the solid arrow used in earlier versions). |

## Composer Styling

Use `ComposerStyle` to change the composer appearance. Assign a `ComposerStyle` object to the `ComposerStyle` property of `sfAIAssistView1`. Sizes are in 96-DPI pixels, and they scale with the display DPI.

Settings that you leave unset fall back to the existing control properties. Existing applications keep their look.

| Property | Type | Default | Range | Description |
|----------|------|---------|-------|-------------|
| `CornerRadius` | `int?` | `null` (uses 18) | 0-40 | Corner radius of the outer composer container. Internal buttons do not use it. |
| `TextAreaCornerRadius` | `int` | `0` | 0-40 | Corner radius of the text input area. `0` draws a square area. |
| `BorderColor` | `Color` | `Color.Empty` (theme border color) | | Border color in the normal state. |
| `FocusedBorderColor` | `Color` | `Color.Empty` (system highlight) | | Border color while the composer has focus. |
| `BorderThickness` | `int?` | `null` (uses 1) | 0-4 | Border thickness. `0` hides the border. |
| `EnableShadow` | `bool` | `false` | | Draws a drop shadow so the composer appears to float. |
| `ShadowColor` | `Color` | `Color.Black` | | Shadow color. |
| `ShadowOpacity` | `float` | `0.2` | 0-1 | Shadow strength. |
| `ShadowDepth` | `int` | `4` | 0-24 | Shadow blur extent. The control reserves space for it. |
| `FocusGlowEnabled` | `bool` | `false` | | Draws a soft glow around the focused composer. |
| `FocusGlowColor` | `Color` | `Color.Empty` (focused border color) | | Glow color. |
| `DisabledBorderColor` | `Color` | `Color.Empty` (derived from the border color) | | Border color while the composer is disabled. |
| `DisabledOpacity` | `float` | `0.5` | 0-1 | Border opacity while disabled. Used when `DisabledBorderColor` is empty. |
| `MinInputHeight` | `int` | `0` (50, or 56 in the two-row layout) | 0 or more | Minimum height of the input row. |
| `MaxInputHeight` | `int` | `0` (six lines) | 0 or more | Maximum height of the input row. Text scrolls beyond it. A value below `MinInputHeight` is raised to `MinInputHeight`. |
| `EnableAnimation` | `bool` | `true` | | Enables composer transitions, such as the send button fade. The Windows animation setting and High Contrast still apply. |
| `AnimationDuration` | `int` | `150` | 0-200 ms | Transition duration. |
| `SendButtonStyle` | `SendButtonStyle` | New instance | | Style of the send button. See [Send Button Styling](#send-button-styling). |

## Send Button Styling

Set the send button appearance through `ComposerStyle.SendButtonStyle`. Empty colors use the built-in theme-aware defaults: a black face with a white arrow, a pale gray face when disabled, and a light outline on dark backgrounds.

| Property | Type | Default | Range | Description |
|----------|------|---------|-------|-------------|
| `Appearance` | `SendButtonAppearance` | `Square` | | Shape: `Circle`, `Square`, or `Custom`. |
| `CornerRadius` | `int?` | `null` (about 28% of the size) | 0-40 | Corner radius. Used only by `Custom`. `Circle` is fully round. |
| `IconStyle` | `SendButtonIconStyle` | `Arrow` | | Glyph drawn on the button. |
| `BackgroundColor` | `Color` | `Color.Empty` | | Face color in the normal state. |
| `ForegroundColor` | `Color` | `Color.Empty` | | Arrow color. |
| `HoverColor` | `Color` | `Color.Empty` | | Face color while the mouse is over the button. |
| `PressedColor` | `Color` | `Color.Empty` | | Face color while pressed. |
| `DisabledColor` | `Color` | `Color.Empty` | | Face color while disabled. When it is empty and `BackgroundColor` is set, the background fades toward the panel color. |
| `DisabledForegroundColor` | `Color` | `Color.Empty` (grey) | | Arrow color while disabled. |
| `BorderColor` | `Color` | `Color.Empty` | | Button border color. |
| `BorderThickness` | `int` | `0` | 0-4 | Button border thickness. |
| `ToolTipText` | `string` | `null` (localized `SendButtonName`) | | Tooltip text. |

Both `ComposerStyle` and `SendButtonStyle` raise a `Changed` event. The composer relayouts once for each change, so you can change any setting at run time.

## Example: Floating Composer with a Custom Send Button

{% tabs %}

{% highlight c# %}
private void ConfigureComposer()
{
    sfAIAssistView1.InputLayoutMode = InputLayoutMode.Expanded;             // two-row layout
    sfAIAssistView1.EmptyViewInputLayoutMode = InputLayoutMode.Collapsed;   // optional Empty View override
    sfAIAssistView1.DisableSendButtonWhenEmpty = true;

    var composerStyle = new ComposerStyle
    {
        CornerRadius = 16,
        TextAreaCornerRadius = 8,
        EnableShadow = true,
        FocusedBorderColor = Color.RoyalBlue,
        MaxInputHeight = 160
    };

    composerStyle.SendButtonStyle.Appearance = SendButtonAppearance.Circle;
    composerStyle.SendButtonStyle.BackgroundColor = Color.RoyalBlue;
    composerStyle.SendButtonStyle.ToolTipText = "Send message";

    sfAIAssistView1.ComposerStyle = composerStyle;
}
{% endhighlight %}

{% endtabs %}

The composer relayouts when you change any of these settings after assignment. Unchanged settings keep the default look.

![Composer with a custom send button](aiassistview_images/windowsforms_aiassistview_inputcomposer.png)

## Visual Defaults and Migration

- Unstyled controls keep their original look. The composer padding follows the radius, the two-row minimum height is 56 px, and the Empty View text margins are 8, 10, 8 and 2.
- The roomier spacing, side padding and rounded inner clip apply after you access `ComposerStyle`.
- The thin-stroke send arrow is the default glyph. This changes the look of the button for all users. To keep the previous solid arrow, set `ComposerStyle.SendButtonStyle.IconStyle` to `SendButtonIconStyle.FilledArrow`.
- No existing member changed. `SendButtonVisibilityMode` still works. `DisableSendButtonWhenEmpty` adds a second way to show the disabled button.

```csharp
sfAIAssistView1.ComposerStyle.SendButtonStyle.IconStyle = SendButtonIconStyle.FilledArrow;
```

## Behavior

- **Animation:** the send button fade follows `EnableAnimation` and `AnimationDuration`, which is capped at 200 ms. The Windows animation setting turns the fade off.
- **High Contrast:** custom colors, shadow and glow are ignored. The composer uses system colors.
- **Height:** the input grows up to `MaxInputHeight`, which defaults to six lines. After that, the text scrolls.
- **Right-to-left:** text wrapping follows right-to-left reading order. The attachment button, attachment chips, toolbar and send button mirror with the composer.
- **Accessibility:** the send button has a localized name and tooltip from `SendButtonName`. When the send button becomes enabled, the control announces it through `SendButtonAvailable`.

## API Reference

### SfAIAssistView members

| Member | Type | Default | Description |
|--------|------|---------|-------------|
| [`InputLayoutMode`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_InputLayoutMode) | `InputLayoutMode` | `Collapsed` | Composer layout for the active conversation and, by default, the Empty View. |
| [`EmptyViewInputLayoutMode`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_EmptyViewInputLayoutMode) | `InputLayoutMode?` | `null` | Composer layout for the Empty View only. |
| [`DisableSendButtonWhenEmpty`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_DisableSendButtonWhenEmpty) | `bool` | `true` | Shows a disabled send button when the composer is empty. `false` hides it. |
| [`ComposerStyle`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ComposerStyle) | `ComposerStyle` | | Composer and send button appearance. |
| [`Attachments`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_Attachments) | `ObservableCollection<AttachmentItem>` | Empty | Pending attachments shown as chips in the composer. |
| [`AttachmentButtonClicked`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_AttachmentButtonClicked) | event | | Raised when the attachment button is clicked. Set `Handled` to `true` to replace the built-in menu. |

### Classes

- `ComposerStyle`: composer appearance settings and the `SendButtonStyle` object. Raises `Changed`.
- `SendButtonStyle`: send button appearance settings. Raises `Changed`.

## Troubleshooting

| Issue | Possible Cause | Resolution |
|-------|----------------|------------|
| The send button is not visible | `DisableSendButtonWhenEmpty` is `false`, and the composer is empty. | Type text, or set `DisableSendButtonWhenEmpty` to `true`. |
| Custom colors have no effect | High Contrast is active. | Turn off High Contrast to see custom colors, or accept the system colors. |
| `CornerRadius` on the send button has no effect | `Appearance` is not `Custom`. | Set `SendButtonStyle.Appearance` to `SendButtonAppearance.Custom`. |
| The send arrow looks different after an update | The default glyph changed to the thin-stroke arrow. | Set `SendButtonStyle.IconStyle` to `SendButtonIconStyle.FilledArrow`. |
| Attachment chips are missing in `PromptRequest` | The handler reads `sfAIAssistView1.Attachments` after the composer clears it. | Read `((TextMessage)e.Message).Attachments` instead. |
