---
layout: post
title: Edit Prompt in Windows Forms AI AssistView | Syncfusion
description: Learn how to enable inline prompt editing, message actions, and version navigation in the Syncfusion Windows Forms AI AssistView control.
platform: windowsforms
control: SfAIAssistView
documentation: ug
---

# Edit Prompt in Windows Forms AI AssistView

This section explains how to let users edit a prompt they already sent, copy it, and move between its edited versions in the Windows Forms [SfAIAssistView](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html) control.

## Overview

When the action bar is turned on, each user message shows a small bar of actions:

| Action | Action id | What it does |
|---|---|---|
| Edit | `edit` | Replaces the message bubble with an inline editor. Sending the edit creates a new version of the message. |
| Copy | `copy` | Copies the message text to the clipboard as plain text and rich text. |
| Previous version | `previous-version` | Shows the earlier version of an edited message. |
| Next version | `next-version` | Shows the later version of an edited message. |

The action bar is shown for user messages only. It never appears on bot messages.

## Enable the action bar

Set the [`EnableUserMessageActionBar`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_EnableUserMessageActionBar) property to `true`. The default value is `false`, so existing applications look the same until you turn it on.

{% tabs %}

{% highlight c# %}
using Syncfusion.WinForms.AIAssistView;

sfAIAssistView1.EnableUserMessageActionBar = true;
{% endhighlight %}

{% endtabs %}

![Windows Forms AI AssistView control Edit Prompt Action Bar](aiassistview_images/windowsforms_aiassistview_edit_prompt_action_bar.png)

## Edit a prompt

1. Move the pointer over a user message (or move keyboard focus to it) and select **Edit**.
2. The message bubble becomes an inline editor that holds the original text and attachments.
3. Change the text and select **Send**, or press <kbd>Enter</kbd>. Press <kbd>Shift</kbd>+<kbd>Enter</kbd> for a new line.
4. To leave without saving, select **Cancel** or press <kbd>Esc</kbd>.

The **Send** button in the inline editor is disabled while a response is pending or streaming. The **Edit** action is also disabled during that time.

![Windows Forms AI AssistView control Edit Prompt](aiassistview_images/windowsforms_aiassistview_edit_prompt.png)

### Handle an edited prompt

An edited prompt arrives in the same [`PromptRequest`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_PromptRequest) event as a new prompt. Use [`IsEditedPrompt`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.PromptRequestEventArgs.html#Syncfusion_WinForms_AIAssistView_PromptRequestEventArgs_IsEditedPrompt) to tell them apart.

{% tabs %}

{% highlight c# %}
sfAIAssistView1.PromptRequest += async (sender, e) =>
{
    if (e.IsEditedPrompt)
    {
        // The control already keeps the edited message in the thread.
        // Do not add it to Messages again.
    }

    e.Messages?.Add(new TextMessage
    {
        Author = new Author { Name = "Bot" },
        Text = await GetResponseAsync(e.Message.Text)
    });
};
{% endhighlight %}

{% endtabs %}

> Note: The control adds an edited prompt to `Messages` after the event, even when `e.Handled` is `true`. A handler that adds user messages itself should not add the edited prompt again.

### Save an edit without sending it

Set [`AutoSubmitAfterEdit`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.InlineEditorSettings.html#Syncfusion_WinForms_AIAssistView_InlineEditorSettings_AutoSubmitAfterEdit) to `false` to store the edit as a new version without raising `PromptRequest`. The edited text stays in place and no new response is requested.

{% tabs %}

{% highlight c# %}
sfAIAssistView1.InlineEditorSettings.AutoSubmitAfterEdit = false;
{% endhighlight %}

{% endtabs %}

## Switch between versions

Each sent edit adds a version. The action bar shows previous and next buttons, with the position such as `2 / 3`, when a message has more than one version. Switching version shows that version's prompt and the bot response that belongs to it.

* Set [`InlineEditorSettings.ShowVersionNavigator`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.InlineEditorSettings.html#Syncfusion_WinForms_AIAssistView_InlineEditorSettings_ShowVersionNavigator) to `false` to hide the navigator.
* Set [`InlineEditorSettings.MaxVersions`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.InlineEditorSettings.html#Syncfusion_WinForms_AIAssistView_InlineEditorSettings_MaxVersions) to limit how many versions a message keeps. `0` means unlimited. A value above `0` is raised to at least `2`.

{% tabs %}

{% highlight c# %}
sfAIAssistView1.InlineEditorSettings.MaxVersions = 5;
sfAIAssistView1.InlineEditorSettings.ShowVersionNavigator = true;

int count = sfAIAssistView1.GetMessageVersionCount(message.Id); // 0 if the message is not found
int index = sfAIAssistView1.GetMessageVersionIndex(message.Id); // zero-based, -1 if not found
{% endhighlight %}

{% endtabs %}

![Windows Forms AI AssistView control Version Navigator](aiassistview_images/windowsforms_aiassistview_edit_prompt_version_navigator.png)

## Configure User Message Action Bar Visibility

Use the [`UserMessageActionBarMode`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.UserMessageActionBarMode.html) property.

| Value | Behavior |
|---|---|
| `HoverOrFocus` (default) | The bar shows while the pointer is over the message or keyboard focus is in the bar. It takes no space while hidden. |
| `AlwaysVisible` | The bar is always shown. |

{% tabs %}

{% highlight c# %}
sfAIAssistView1.UserMessageActionBarMode = UserMessageActionBarMode.AlwaysVisible;
{% endhighlight %}

{% endtabs %}

![Windows Forms AI AssistView control Message Action Bar](aiassistview_images/windowsforms_aiassistview_message_action_bar_mode.png)

## Customize the inline editor

Use [`InlineEditorSettings`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.InlineEditorSettings.html). Leave a color as `Color.Empty` to use the theme color.

{% tabs %}

{% highlight c# %}
sfAIAssistView1.InlineEditorSettings.EditorBackgroundColor = Color.WhiteSmoke;
sfAIAssistView1.InlineEditorSettings.SendButtonColor = Color.RoyalBlue;
sfAIAssistView1.InlineEditorSettings.SendButtonDisabledColor = Color.LightGray;
sfAIAssistView1.InlineEditorSettings.CancelButtonColor = Color.Gray;
{% endhighlight %}

{% endtabs %}

![Windows Forms AI AssistView control typing Customize Inline Editor](aiassistview_images/windowsforms_aiassistview_customize_inline_editor.png)

## Keyboard support

| Where | Key | Result |
|---|---|---|
| Action bar | <kbd>Left</kbd> / <kbd>Right</kbd>, <kbd>Home</kbd> / <kbd>End</kbd> | Moves between the actions. |
| Action bar | <kbd>Enter</kbd> / <kbd>Space</kbd> | Runs the focused action. |
| Action bar | <kbd>Up</kbd> / <kbd>Down</kbd> | Moves to the action bar of the previous or next user message. |
| Action bar | <kbd>Tab</kbd> / <kbd>Shift</kbd>+<kbd>Tab</kbd> | Moves through the actions. |
| Action bar | <kbd>Esc</kbd> | Returns focus to the message list. |
| Inline editor | <kbd>Enter</kbd> | Sends the edit. |
| Inline editor | <kbd>Shift</kbd>+<kbd>Enter</kbd> | Inserts a new line. |
| Inline editor | <kbd>Esc</kbd> | Cancels the edit. |

The action buttons expose their name, state and tooltip to screen readers through UI Automation.

## Events

### MessageActionInvoking

Occurs before an action runs, whether the user clicked it or your code called `InvokeMessageAction`. The event data is [`MessageActionInvokingEventArgs`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.MessageActionInvokingEventArgs.html), which derives from `CancelEventArgs`.

| Property | Type | Description |
|---|---|---|
| `Cancel` | `bool` | Set to `true` to stop the action. |
| `Message` | `TextMessage` | The user message the action targets. |
| `ActionId` | `string` | `edit`, `copy`, `previous-version` or `next-version`. |
| `Reason` | `string` | `user` for a gesture in the action bar, or `programmatic` for `InvokeMessageAction`. |
| `Payload` | `MessageActionPayload` | For `copy`, the text that will be copied. Change it to copy something else. `null` for other actions. |

{% tabs %}

{% highlight c# %}
sfAIAssistView1.MessageActionInvoking += (sender, e) =>
{
    if (e.ActionId == "copy" && e.Payload != null)
    {
        e.Payload.PlainTextContent = e.Payload.PlainTextContent.Trim();
    }

    if (e.ActionId == "edit")
    {
        e.Cancel = true;
    }
};
{% endhighlight %}

{% endtabs %}

### MessageActionInvoked

Occurs after an action ran, whether it succeeded or failed. It cannot be canceled. The event data is [`MessageActionInvokedEventArgs`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.MessageActionInvokedEventArgs.html).

| Property | Type | Description |
|---|---|---|
| `Message` | `TextMessage` | The user message the action targeted. |
| `ActionId` | `string` | The action that ran. |
| `Reason` | `string` | `user` or `programmatic`. |
| `Result` | `string` | `succeeded` or `failed`. |
| `Error` | `Exception` | The exception when `Result` is `failed`; otherwise `null`. |

{% tabs %}

{% highlight c# %}
sfAIAssistView1.MessageActionInvoked += (sender, e) =>
{
    if (e.Result == "failed")
    {
        Debug.WriteLine($"{e.ActionId} failed: {e.Error?.Message}");
    }
};
{% endhighlight %}

{% endtabs %}

## Invoke Message Actions Programmatically

[`InvokeMessageAction`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_InvokeMessageAction_System_String_System_String_) runs an action with the same checks and events as a click in the action bar. It runs **synchronously on the UI thread** and returns `void`. Call it only from the UI thread.

{% tabs %}

{% highlight c# %}
sfAIAssistView1.InvokeMessageAction(message.Id, "copy");
{% endhighlight %}

{% endtabs %}

The method throws in these cases:

| Exception | Cause |
|---|---|
| `ObjectDisposedException` | The control is disposed. |
| `NullReferenceException` | `EnableUserMessageActionBar` is `false`, the message is not a user message, the action is hidden or disabled (for example Edit while a response is pending), or the call is not on the UI thread. |
| `ArgumentException` | The message id or action id is empty or unknown. |
| `OperationCanceledException` | A `MessageActionInvoking` handler canceled the action. |

If the action itself fails while running, no exception is thrown. The failure is reported through `MessageActionInvoked` with `Result` set to `failed`.
