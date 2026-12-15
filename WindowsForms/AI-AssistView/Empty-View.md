---
layout: post
title: Empty View in Windows Forms AI AssistView | Syncfusion
description: Customize the Empty View greeting, suggestions and composer layout shown before the first message in the Syncfusion Windows Forms AI AssistView control.
platform: windowsforms
control: SfAIAssistView
documentation: ug
---

# Empty View in Windows Forms AI AssistView

The Empty View is the screen that the SfAIAssistView control shows while its [Messages](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_Messages) property is empty. It shows a greeting above a centered composer. When the first message is added, the control switches to the active conversation layout, and the composer moves to the bottom.

This guide explains how the Empty View works and how to customize its greeting, suggestions and composer layout.

## Prerequisites

- An `SfAIAssistView` control named `sfAIAssistView1` is added to the form. See [Getting Started](https://help.syncfusion.com/windowsforms/ai-assistview/getting-started) for setup details.
- The [Messages](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_Messages) property is bound to a collection that implements `INotifyCollectionChanged`, such as `ObservableCollection<object>`.
- The following `using` directives are included in your file:

{% tabs %}

{% highlight c# %}
using System;
using System.Collections.ObjectModel;
using System.Drawing;
using System.Threading.Tasks;
using System.Windows.Forms;
using Syncfusion.WinForms.AIAssistView;
{% endhighlight %}

{% endtabs %}

## How the Empty View Works

The control chooses its layout from the [Messages](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_Messages) property:

- **Empty collection:** the control shows the Empty View. The greeting appears above the composer, and the composer is centered.
- **One or more messages:** the control shows the active conversation. The greeting hides, and the composer docks at the bottom.
- **`ResetToEmptyView()` or a cleared collection:** the control returns to the Empty View.

The Empty View appears only when the [EnableEmptyView](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_EnableEmptyView) property is `true`, which is the default. The following example starts the control with an empty collection, so the Empty View appears on the first paint.

{% tabs %}

{% highlight c# %}
public partial class Form1 : Form
{
    private readonly ObservableCollection<object> messages = new ObservableCollection<object>();

    public Form1()
    {
        InitializeComponent();

        sfAIAssistView1.User = new Author { Name = "John" };
        sfAIAssistView1.Messages = messages;   // empty collection shows the Empty View
        sfAIAssistView1.PromptRequest += sfAIAssistView1_PromptRequest;
    }
}
{% endhighlight %}

{% endtabs %}

The control only needs the [Messages](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_Messages) property to be a list that raises change notifications. If your project uses another collection type, use that type instead of `ObservableCollection<object>`.

## Enabling or Disabling the Empty View

The [EnableEmptyView](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_EnableEmptyView) property controls whether the Empty View is shown. The default value is `true`. When it is `false`, an empty control shows only the composer, with no greeting.

{% tabs %}

{% highlight c# %}
sfAIAssistView1.EnableEmptyView = false;
{% endhighlight %}

{% endtabs %}

## Customizing the Greeting

All greeting settings are on the [EmptyViewSettings](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_EmptyViewSettings) property. Read the object from `sfAIAssistView1.EmptyViewSettings` and change its properties, or assign a new object. Changes apply immediately.

{% tabs %}

{% highlight c# %}
private void ConfigureEmptyView()
{
    sfAIAssistView1.EnableEmptyView = true;

    var settings = sfAIAssistView1.EmptyViewSettings;
    settings.GreetingTitle = "Hey there, {UserName}";      // {UserName} and {User} tokens
    settings.GreetingSubTitle = "How can I help you today?";
    settings.GreetingFont = new Font("Georgia", 24f);      // null uses the theme default
    settings.GreetingColor = Color.Empty;                  // Color.Empty uses the theme default
    settings.GreetingSubTitleColor = Color.Gray;
    settings.GreetingIconSize = new Size(32, 32);
    settings.GreetingIcon = Image.FromFile(@"Asset\Logo.png");
}
{% endhighlight %}

{% endtabs %}

You can also build the settings object first and assign it in one step:

{% tabs %}

{% highlight c# %}
sfAIAssistView1.EmptyViewSettings = new EmptyViewSettings
{
    GreetingTitle = "Welcome, {User}",
    GreetingSubTitle = "Ask me anything",
    ShowGreetingIcon = false
};
{% endhighlight %}

{% endtabs %}

The following table lists the greeting settings.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `GreetingTitle` | `string` | Built-in text | Greeting title. `{UserName}` and `{User}` are replaced with the user name. |
| `GreetingSubTitle` | `string` | Built-in text | Text below the title. |
| `GreetingIcon` | `Image` | `null` | Your own image. `null` draws the built-in glyph. |
| `ShowGreetingIcon` | `bool` | `true` | Shows or hides the icon. |
| `GreetingIconSize` | `Size` | `32 x 32` | Size of the icon. |
| `GreetingFont` | `Font` | `null` | Title font. `null` uses the theme font. |
| `GreetingColor` | `Color` | Theme color | Title color. |
| `GreetingSubTitleColor` | `Color` | Theme color | Subtitle color. |
| `GreetingContent` | `Control` | `null` | Replaces the built-in greeting with your own control. See [Custom Greeting Content](#custom-greeting-content). |

## Icon Painting and Clicks

The [EmptyViewActionInvoked](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_EmptyViewActionInvoked) event reports actions on the greeting icon. Check `e.Action` to find the action. The `EmptyViewActionInvokedEventArgs.Action` property returns one of the following `EmptyViewAction` values:

- `IconPaint`: the control asks you to draw the icon. Draw inside `e.Bounds` with `e.Graphics`, then set `e.Handled` to `true` to skip the built-in icon.
- `IconClicked`: the user clicked the icon.

{% tabs %}

{% highlight c# %}
sfAIAssistView1.EmptyViewActionInvoked += (s, e) =>
{
    switch (e.Action)
    {
        case EmptyViewAction.IconPaint:
            using (var brush = new SolidBrush(Color.OrangeRed))
            {
                e.Graphics.FillEllipse(brush, e.Bounds);
            }
            e.Handled = true;
            break;

        case EmptyViewAction.IconClicked:
            MessageBox.Show("Icon clicked");
            break;
    }
};
{% endhighlight %}

{% endtabs %}

## Custom Greeting Content

To replace the built-in icon, title and subtitle, assign any control to `GreetingContent`. Use this when the greeting needs an avatar, several labels or a custom layout.

{% tabs %}

{% highlight c# %}
var greeting = new FlowLayoutPanel
{
    AutoSize = true,
    FlowDirection = FlowDirection.TopDown,
    BackColor = Color.Transparent
};

greeting.Controls.Add(new PictureBox
{
    Image = Image.FromFile(@"Asset\AI_Assist.png"),
    SizeMode = PictureBoxSizeMode.Zoom,
    Size = new Size(64, 64)
});
greeting.Controls.Add(new Label
{
    Text = "Welcome back, John",
    Font = new Font("Segoe UI", 20f),
    AutoSize = true
});
greeting.Controls.Add(new Label
{
    Text = "Ask me anything",
    AutoSize = true,
    ForeColor = Color.Gray
});

sfAIAssistView1.EmptyViewSettings.GreetingContent = greeting;   // replaces the built-in greeting
// sfAIAssistView1.EmptyViewSettings.GreetingContent = null;    // restores the built-in greeting
{% endhighlight %}

{% endtabs %}

- The control centers the content above the composer. Controls with `AutoSize` use their preferred size. Other controls need a `Width` and `Height`.
- While `GreetingContent` is set, the title, subtitle, font, color and icon settings are not drawn. The [EmptyViewActionInvoked](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_EmptyViewActionInvoked) event does not fire for the icon.
- Use a transparent or theme-matching `BackColor`. The control does not set the colors of your content.
- Your application owns the control. Dispose it when you no longer need it. The view does not dispose it.
- The greeting hides with the Empty View and shows again after `ResetToEmptyView()` or a cleared collection.

N> Use `Color.Transparent` for the panel so the theme background shows through.

## Composer Layout in the Empty View

The [EmptyViewInputLayoutMode](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_EmptyViewInputLayoutMode) property sets the composer layout for the Empty View only. When it is `null`, which is the default, the Empty View uses the [InputLayoutMode](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_InputLayoutMode) property.

{% tabs %}

{% highlight c# %}
sfAIAssistView1.InputLayoutMode = InputLayoutMode.Expanded;             // active conversation
sfAIAssistView1.EmptyViewInputLayoutMode = InputLayoutMode.Collapsed;   // Empty View: one inline row
{% endhighlight %}

{% endtabs %}

Composer appearance and send button styling are described in [Input Composer](https://help.syncfusion.com/windowsforms/ai-assistview/input-composer).

## Returning to the Empty View

`ResetToEmptyView()` clears the conversation and shows the Empty View again. Clearing all items from the [Messages](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_Messages) property has the same effect.

{% tabs %}

{% highlight c# %}
private void btnReset_Click(object sender, EventArgs e)
{
    sfAIAssistView1.ResetToEmptyView();
}
{% endhighlight %}

{% endtabs %}

![Empty View greeting above the composer](aiassistview_images/windowsforms_aiassistview_emptyview.png)
