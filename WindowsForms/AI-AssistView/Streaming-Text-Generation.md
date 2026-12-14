---
layout: post
title: Streaming Text Generation in Windows Forms AI AssistView | Syncfusion
description: Reveal bot responses progressively with a thinking indicator, blinking cursor and host-driven streaming in the Syncfusion Windows Forms AI AssistView control.
platform: windowsforms
control: SfAIAssistView
documentation: ug
---

# Streaming Text Generation in Windows Forms AI AssistView

The SfAIAssistView control can show bot responses progressively, the way a person types. While a response is being prepared, the control shows a thinking indicator. When text arrives, the control reveals it with a blinking cursor. Your application can also push chunks as they arrive from an AI service.

Streaming is additive. Existing code keeps working, and no per-message setting is required.

## Contents

1. [Quick start](#1-quick-start)
2. [Thinking indicator](#2-thinking-indicator)
3. [Automatic reveal](#3-automatic-reveal)
4. [Host-driven (push) streaming](#4-host-driven-push-streaming)
5. [Cancelling a stream](#5-cancelling-a-stream)
6. [API reference](#6-api-reference)
7. [Scenarios](#7-scenarios)
8. [Accessibility, RTL and reduced motion](#8-accessibility-rtl-and-reduced-motion)
9. [Known limitations](#9-known-limitations)

---

## 1. Quick start

Streaming is on by default. Add the finished reply to `Messages`, and the control reveals it progressively.

{% tabs %}

{% highlight c# %}
// Defaults: streaming on, inline shimmer for "> thinking", cursor on.
sfAIAssistView1.User = new Author { Name = "User" };

// Add the finished reply. The control reveals it progressively.
viewModel.Chats.Add(new TextMessage
{
    Type = MessageType.Bot,
    Author = new Author { Name = "Bot" },
    Text = fullResponse
});
{% endhighlight %}

{% endtabs %}

`TextMessage.IsStreamingEnabled` defaults to `true`, so you do not need to set it.

## 2. Thinking indicator

The `ThinkingIndicatorMode` property selects the indicator that shows while the control waits for a response.

| Value | Behavior |
|-------|----------|
| `InlineShimmer` (default) | A shimmering `> thinking` line inside a bot response. |
| `BubbleTypingIndicator` | The classic typing-indicator bubble at the bottom. See [Typing Indicator](https://help.syncfusion.com/windowsforms/ai-assistview/typing-indicator). |
| `None` | Nothing is shown. Text starts as soon as it is available. |

### Waiting for a response

Set `ShowTypingIndicator` to `true` before the request, and set it to `false` after the reply is added. In `InlineShimmer` mode, a placeholder bot message shows the shimmer. The placeholder is replaced when the reply is added or the first chunk is pushed, and it is removed when `ShowTypingIndicator` becomes `false`.

{% tabs %}

{% highlight c# %}
sfAIAssistView1.ShowTypingIndicator = true;
string reply = await service.AskAsync(prompt);
viewModel.Chats.Add(new TextMessage { Type = MessageType.Bot, Author = bot, Text = reply });
sfAIAssistView1.ShowTypingIndicator = false;
{% endhighlight %}

{% endtabs %}

The shimmer stays visible until the first character of the reply appears.

`ShimmerDisplayDurationMs` sets a minimum display time. Time that the placeholder has already been visible counts toward this minimum.

![Inline shimmer shown while a bot response is prepared](aiassistview_images/windowsforms_aiassistview_text_streaming_inline_Shimmer.gif)

### Shimmer appearance

{% tabs %}

{% highlight c# %}
sfAIAssistView1.ShimmerThinkingText = "Thinking...";
sfAIAssistView1.ShimmerBaseColor = Color.Gray;          // Color.Empty uses the theme
sfAIAssistView1.ShimmerHighlightColor = Color.White;    // Color.Empty uses the theme
sfAIAssistView1.ShimmerFillColor = Color.Empty;         // Color.Empty resolves from the theme
sfAIAssistView1.ShimmerSpeed = 0.03f;
sfAIAssistView1.ShimmerDisplayDurationMs = 800;
{% endhighlight %}

{% endtabs %}

## 3. Automatic reveal

When you add a single bot `TextMessage` that has text to `Messages`, the control reveals the text in steps. Each step adds `StreamingChunkSize` characters, and steps are `StreamingInterval` milliseconds apart. The row keeps a stable width, and only the text grows, so long responses appear without flicker.

{% tabs %}

{% highlight c# %}
sfAIAssistView1.StreamingChunkSize = 4;
sfAIAssistView1.StreamingInterval = 15;
sfAIAssistView1.MaxStreamingChars = 10000;   // text beyond this appears at once
sfAIAssistView1.CanAutoScrollToBottom = true; // follow the text only while the view is at the bottom

sfAIAssistView1.StreamingStateChanged += (s, e) =>
{
    if (e.Status == StreamingStatus.Completed)
        Debug.WriteLine(e.Message.Text);
};
{% endhighlight %}

{% endtabs %}

The following messages are not streamed:

- History loads, when more than one item is added at once.
- Messages with `HasStreamingCompleted = true`. Set this on messages restored from history.
- Messages with `IsStreamingEnabled = false`.
- User messages.
- All messages, when `EnableStreaming` is `false`. The text then shows at once, and the thinking shimmer still works.

Set `StreamingInterval` to `0` to reveal the whole text in one step.

Only one reveal runs at a time. When a new bot reply arrives during a reveal, the earlier reply finishes at once. Its full text appears, it is marked complete, and its response toolbar appears. Only the newest reply animates. A reveal that reaches the end of its text raises `Completed`, even when the next prompt ends it.

### Cursor style

`StreamingCursorStyle` selects the cursor shown at the end of the revealed text. The cursor takes the text color.

{% tabs %}

{% highlight c# %}
sfAIAssistView1.StreamingCursorVisible = true;
sfAIAssistView1.StreamingCursorStyle = StreamingCursorStyle.Line;        // thin caret (default)
sfAIAssistView1.StreamingCursorStyle = StreamingCursorStyle.Underscore;  // _
sfAIAssistView1.StreamingCursorStyle = StreamingCursorStyle.Block;       // solid block
sfAIAssistView1.StreamingCursorStyle = StreamingCursorStyle.Dot;         // round dot
sfAIAssistView1.StreamingCursorStyle = StreamingCursorStyle.None;        // no cursor

sfAIAssistView1.StreamingCursorBlinkInterval = 500;   // blink period in ms
sfAIAssistView1.StreamingCursorBlinkInterval = 0;     // solid cursor, no blinking
{% endhighlight %}

{% endtabs %}

The cursor is hidden when reduced motion is active.

## 4. Host-driven (push) streaming

Use push streaming when your AI service returns chunks. Add an empty bot message, which shows the shimmer. Then append each chunk as it arrives. `AppendStreamingText` is safe to call from any thread. It renders at most once every 16 ms.

{% tabs %}

{% highlight c# %}
private async Task StreamReplyAsync(string prompt)
{
    var bot = new Author { Name = "Bot" };
    var msg = new TextMessage { Type = MessageType.Bot, Author = bot };
    viewModel.Chats.Add(msg);                        // shows the shimmer

    await foreach (var chunk in service.StreamAsync(prompt))
    {
        sfAIAssistView1.AppendStreamingText(msg, chunk);   // the first chunk replaces the shimmer
    }

    sfAIAssistView1.CompleteStreaming(msg);          // shows the toolbar and raises Completed
}
{% endhighlight %}

{% endtabs %}

N> `await foreach` requires C# 8 or later, and an AI service that returns `IAsyncEnumerable<string>`. Your own service may use a different type. Call `AppendStreamingText` for each piece of text that it returns.

## 5. Cancelling a stream

`CancelStreaming` stops the stream, keeps the partial text, and raises `StreamingStateChanged` with `Cancelled`.

{% tabs %}

{% highlight c# %}
sfAIAssistView1.CancelStreaming(msg);
{% endhighlight %}

{% endtabs %}

Pressing **Esc** or the Stop button cancels the active stream. A cancelled message keeps its partial text. It hides the response toolbar, and its `HasStreamingCompleted` value stays `false`. If an automatic reveal is running and you call `AppendStreamingText` for the same message, your code takes over, and the text already shown is kept.

The built-in Stop button needs no extra code. To stop a stream from your own code, call `CancelStreaming(msg)` and also cancel your service request, so no more chunks arrive. See [Stop Responding](https://help.syncfusion.com/windowsforms/ai-assistview/stop-responding) for the button settings.

## 6. API reference

### SfAIAssistView properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| [`ThinkingIndicatorMode`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ThinkingIndicatorMode) | `ThinkingIndicatorMode` | `InlineShimmer` | Indicator shown before text starts. |
| [`ShimmerThinkingText`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ShimmerThinkingText) | `string` | `"> thinking"` | Text drawn by the inline shimmer. Localizable. |
| [`ShimmerBaseColor`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ShimmerBaseColor) | `Color` | `Color.Empty` | Gradient base color. Empty uses the theme. |
| [`ShimmerHighlightColor`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ShimmerHighlightColor) | `Color` | `Color.Empty` | Gradient highlight color. Empty uses the theme. |
| [`ShimmerFillColor`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ShimmerFillColor) | `Color` | `Color.Empty` | Shimmer fill color. Empty resolves from the theme. |
| [`ShimmerSpeed`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ShimmerSpeed) | `float` | `0.03` | Sweep speed for each animation tick. |
| [`ShimmerDisplayDurationMs`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ShimmerDisplayDurationMs) | `int` | `800` | Minimum shimmer time before text starts. |
| [`EnableStreaming`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_EnableStreaming) | `bool` | `true` | Turns the progressive reveal on or off. Turning it off finishes an active reveal at once. |
| [`StreamingChunkSize`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_StreamingChunkSize) | `int` | `4` | Characters revealed in each step. Minimum 1. Surrogate pairs are never split. |
| [`StreamingInterval`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_StreamingInterval) | `int` | `15` | Milliseconds between steps. `0` reveals at once. |
| [`MaxStreamingChars`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_MaxStreamingChars) | `int` | `10000` | Characters revealed progressively. The rest appears at once. |
| [`StreamingCursorVisible`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_StreamingCursorVisible) | `bool` | `true` | Shows the cursor at the end of the revealed text. |
| [`StreamingCursorStyle`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_StreamingCursorStyle) | `StreamingCursorStyle` | `Line` | Cursor shape. `None` hides the cursor. |
| [`StreamingCursorBlinkInterval`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_StreamingCursorBlinkInterval) | `int` | `500` | Blink period in ms. `0` keeps the cursor solid. |
| [`CanAutoScrollToBottom`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_CanAutoScrollToBottom) | `bool` | `true` | Follows the streaming text while the view is at the bottom. |

### SfAIAssistView methods

| Method | Description |
|--------|-------------|
| `AppendStreamingText(TextMessage message, string chunk)` | Appends text to a message. Starts a stream if none is active. Safe to call from any thread. |
| `CompleteStreaming(TextMessage message)` | Marks the message complete, shows the toolbar, and raises `StreamingStateChanged` with `Completed`. |
| `CancelStreaming(TextMessage message)` | Stops the stream, keeps the partial text, and raises `StreamingStateChanged` with `Cancelled`. |

### SfAIAssistView events

| Event | Arguments | Raised |
|-------|-----------|--------|
| [`StreamingStateChanged`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_StreamingStateChanged) | `StreamingStateChangedEventArgs`: `Message`, `Status`, `CurrentText`, `CharactersRevealed`, `TotalCharacters`, `Exception` | On every state change. Read `Status` to tell the changes apart. |

The `StreamingStatus` values are:

| Status | Raised when |
|--------|-------------|
| `Progress` | After each rendered batch of text. |
| `Completed` | All text is shown. This happens after `CompleteStreaming`, or when the last character of an automatic reveal appears. |
| `Cancelled` | Esc, the Stop button, `CancelStreaming`, or a new prompt that cannot take over the reveal stops the stream. The partial text is kept. |
| `Error` | Streaming fails. The partial text is kept, and `Exception` is set. |

### TextMessage properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `IsStreamingEnabled` | `bool` | `true` | Set to `false` to show this message at once. |
| `HasStreamingCompleted` | `bool` | `false` | Set to `true` for restored history, so the message is never streamed again. |

### Enums

- `ThinkingIndicatorMode`: `None`, `InlineShimmer`, `BubbleTypingIndicator`.
- `StreamingStatus`: `Progress`, `Completed`, `Cancelled`, `Error`.
- `StreamingCursorStyle`: `None`, `Line` (default), `Underscore`, `Block`, `Dot`.

## 7. Scenarios

**Streaming off, shimmer on.** Responses show at once, and the shimmer shows while the control waits:

{% tabs %}

{% highlight c# %}
sfAIAssistView1.EnableStreaming = false;
sfAIAssistView1.ThinkingIndicatorMode = ThinkingIndicatorMode.InlineShimmer;
{% endhighlight %}

{% endtabs %}

**Classic bubble.** Use the typing-indicator bubble instead of the inline shimmer:

{% tabs %}

{% highlight c# %}
sfAIAssistView1.ThinkingIndicatorMode = ThinkingIndicatorMode.BubbleTypingIndicator;
{% endhighlight %}

{% endtabs %}

**Fast, no animation.** Reveal the text at once and hide the indicator:

{% tabs %}

{% highlight c# %}
sfAIAssistView1.StreamingInterval = 0;
sfAIAssistView1.ThinkingIndicatorMode = ThinkingIndicatorMode.None;
{% endhighlight %}

{% endtabs %}

**Restoring history.** Set `HasStreamingCompleted` to `true` on each message, so the control does not stream it again:

{% tabs %}

{% highlight c# %}
foreach (var item in history)
{
    if (item is TextMessage text)
        text.HasStreamingCompleted = true;

    viewModel.Chats.Add(item);
}
{% endhighlight %}

{% endtabs %}

**Opt one message out.** Show a single message at once:

{% tabs %}

{% highlight c# %}
viewModel.Chats.Add(new TextMessage
{
    Type = MessageType.Bot,
    Author = bot,
    Text = notice,
    IsStreamingEnabled = false
});
{% endhighlight %}

{% endtabs %}

**Handling failures.** Log the error and keep the partial text:

{% tabs %}

{% highlight c# %}
sfAIAssistView1.StreamingStateChanged += (s, e) =>
{
    if (e.Status == StreamingStatus.Error)
        logger.LogError(e.Exception, "Stream failed after: {Text}", e.CurrentText);
};
{% endhighlight %}

{% endtabs %}

## 8. Accessibility, RTL and reduced motion

- The control has no public property for reduced motion. The shimmer and cursor properties are the only animation settings.
- The shimmer and cursor follow `RightToLeft`. High Contrast uses system colors.
- Esc cancels streaming from the keyboard.
- Strings such as `> thinking` and author names come from the resource file, and you can localize them.

## 9. Known limitations

- While the inline thinking placeholder is visible, it is an item in `Messages`. `Messages.Count` is one higher during that time. The control cannot add the placeholder if `Messages` is read-only or fixed-size.
- With `BubbleTypingIndicator`, your code still sets `ShowTypingIndicator`.
- Screen-reader progress announcements, such as "50% complete", are not available yet.
