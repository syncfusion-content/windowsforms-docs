---
layout: post
<<<<<<<< HEAD:WindowsForms/AI-AssistView/Text-Streaming.md
title: Text Streaming in Windows Forms AI AssistView | Syncfusion
========
title: Text Streaming Generation in Windows Forms AI AssistView | Syncfusion
>>>>>>>> origin/hotfix/hotfix-v36.1.28:WindowsForms/AI-AssistView/Text-Streaming-Generation.md
description: Reveal bot responses progressively with a thinking indicator, blinking cursor and host-driven streaming in the Syncfusion Windows Forms AI AssistView control.
platform: windowsforms
control: SfAIAssistView
documentation: ug
---

<<<<<<<< HEAD:WindowsForms/AI-AssistView/Text-Streaming.md
# Text Streaming in Windows Forms AI AssistView
========
# Text Streaming Generation in Windows Forms AI AssistView
>>>>>>>> origin/hotfix/hotfix-v36.1.28:WindowsForms/AI-AssistView/Text-Streaming-Generation.md

The SfAIAssistView control can show bot responses progressively, the way a person types. While a response is being prepared, the control shows a thinking indicator. When text arrives, the control reveals it with a blinking cursor. Your application can also push chunks as they arrive from an AI service.

Streaming is additive. Existing code keeps working, and no per-message setting is required.

## Quick start

Streaming is off by default and must be enabled. Set the [EnableStreaming](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_EnableStreaming) property to `true`, then add the finished reply to the [Messages](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_Messages) property, and the control reveals it progressively.

{% tabs %}

{% highlight c# %}
// Enable streaming first. The inline shimmer for "> thinking" and the cursor are on by default.
sfAIAssistView1.EnableStreaming = true;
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

Set `TextMessage.IsStreamingEnabled` to `true` on each bot message that should stream.

## Thinking indicator

The [ThinkingIndicatorMode](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ThinkingIndicatorMode) property selects the indicator that shows while the control waits for a response.

| Value | Behavior |
|-------|----------|
| `InlineShimmer` (default) | A shimmering `> thinking` line inside a bot response. |
| `BubbleTypingIndicator` | The classic typing-indicator bubble at the bottom. See [Typing Indicator](https://help.syncfusion.com/windowsforms/ai-assistview/typing-indicator). |
| `None` | Nothing is shown. Text starts as soon as it is available. |

### Waiting for a response

Set the [ShowTypingIndicator](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ShowTypingIndicator) property to `true` before the request, and set it to `false` after the reply is added. In `InlineShimmer` mode, a placeholder bot message shows the shimmer. The placeholder is replaced when the reply is added or the first chunk is pushed, and it is removed when the [ShowTypingIndicator](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ShowTypingIndicator) property becomes `false`.

{% tabs %}

{% highlight c# %}
sfAIAssistView1.ShowTypingIndicator = true;
string reply = await service.AskAsync(prompt);
viewModel.Chats.Add(new TextMessage { Type = MessageType.Bot, Author = bot, Text = reply });
sfAIAssistView1.ShowTypingIndicator = false;
{% endhighlight %}

{% endtabs %}

The shimmer stays visible until the first character of the reply appears.

The [ShimmerDisplayDurationMs](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ShimmerDisplayDurationMs) property sets a minimum display time. Time that the placeholder has already been visible counts toward this minimum.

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

## Automatic reveal

When you add a single bot `TextMessage` that has text to the [Messages](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_Messages) property, the control reveals the text in steps. Each step adds the number of characters set by the [StreamingChunkSize](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_StreamingChunkSize) property. The [StreamingInterval](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_StreamingInterval) property sets the milliseconds between steps. The row keeps a stable width, and only the text grows, so long responses appear without flicker.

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
- All messages, when the [EnableStreaming](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_EnableStreaming) property is `false`. The text then shows at once, and the thinking shimmer still works.

Set the [StreamingInterval](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_StreamingInterval) property to `0` to reveal the whole text in one step.

Only one reveal runs at a time. When a new bot reply arrives during a reveal, the earlier reply finishes at once. Its full text appears, it is marked complete, and its response toolbar appears. Only the newest reply animates. A reveal that reaches the end of its text raises `Completed`, even when the next prompt ends it.

### Cursor style

The [StreamingCursorStyle](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_StreamingCursorStyle) property selects the cursor shown at the end of the revealed text. The cursor takes the text color.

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

## Host-driven (push) streaming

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

N> `await foreach` requires an AI service that returns `IAsyncEnumerable<string>`. Your own service may use a different type. Call `AppendStreamingText` for each piece of text that it returns.

## Canceling a stream

`CancelStreaming` stops the stream, keeps the partial text, and raises the [StreamingStateChanged](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_StreamingStateChanged) event with `Cancelled`.

{% tabs %}

{% highlight c# %}
sfAIAssistView1.CancelStreaming(msg);
{% endhighlight %}

{% endtabs %}

Pressing **Esc** or the Stop button cancels the active stream. A canceled message keeps its partial text. It hides the response toolbar, and its `HasStreamingCompleted` value stays `false`. If an automatic reveal is running and you call `AppendStreamingText` for the same message, your code takes over, and the text already shown is kept.

The built-in Stop button needs no extra code. To stop a stream from your own code, call `CancelStreaming(msg)` and also cancel your service request, so no more chunks arrive. See [Stop Responding](https://help.syncfusion.com/windowsforms/ai-assistview/stop-responding) for the button settings.

## Common configurations

To show responses at once, turn streaming off. The shimmer still shows while the control waits for a reply:

{% tabs %}

{% highlight c# %}
sfAIAssistView1.EnableStreaming = false;
sfAIAssistView1.ThinkingIndicatorMode = ThinkingIndicatorMode.InlineShimmer;
{% endhighlight %}

{% endtabs %}

To show the typing-indicator bubble instead of the inline shimmer, set the mode to `BubbleTypingIndicator`:

{% tabs %}

{% highlight c# %}
sfAIAssistView1.ThinkingIndicatorMode = ThinkingIndicatorMode.BubbleTypingIndicator;
{% endhighlight %}

{% endtabs %}

To reveal text at once with no animation, set the interval to `0` and turn the indicator off:

{% tabs %}

{% highlight c# %}
sfAIAssistView1.StreamingInterval = 0;
sfAIAssistView1.ThinkingIndicatorMode = ThinkingIndicatorMode.None;
{% endhighlight %}

{% endtabs %}

When you restore saved chats, set `HasStreamingCompleted` to `true` on each message. The control then shows the text at once instead of streaming it again:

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

To show one message at once, set `IsStreamingEnabled` to `false` on that message:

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

To handle a failed stream, log the error. The partial text stays on screen:

{% tabs %}

{% highlight c# %}
sfAIAssistView1.StreamingStateChanged += (s, e) =>
{
    if (e.Status == StreamingStatus.Error)
        logger.LogError(e.Exception, "Stream failed after: {Text}", e.CurrentText);
};
{% endhighlight %}

{% endtabs %}

## Accessibility, RTL and reduced motion

- The control has no public property for reduced motion. The shimmer and cursor properties are the only animation settings.
- The shimmer and cursor follow `RightToLeft`. High Contrast uses system colors.
- Esc cancels streaming from the keyboard.
- Strings such as `> thinking` and author names come from the resource file, and you can localize them.
