---
layout: post
title: Stop Responding in Windows Forms AI AssistView | Syncfusion
description: Cancel ongoing AI responses using the Stop Responding feature in the Syncfusion Windows Forms AI AssistView control.
platform: windowsforms
control: SfAIAssistView
documentation: ug
---

# 	Stop Responding in Windows Forms AI AssistView

The [`SfAIAssistView`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html) control includes a **Stop Responding** feature that allows users to cancel an ongoing AI response by clicking the **Stop Responding** button. This feature ensures that users can interrupt the response if it is no longer needed.

## Prerequisites

- `SfAIAssistView` has been created and added to your form. See [Getting Started](https://help.syncfusion.com/windowsforms/ai-assistview/getting-started) for setup details.
- A `ViewModel` is bound to the control via the `Messages` property. See [OpenAI Integration](https://help.syncfusion.com/windowsforms/ai-assistview/open-ai) for a working example of an in-flight bot response that can be canceled.
- The following `using` directives are included in your file:

{% tabs %}

{% highlight c# %}
using System;
using System.Threading;
using System.Threading.Tasks;
using Syncfusion.WinForms.AIAssistView;
{% endhighlight %}

{% endtabs %}

## Enabling the Stop Responding Button

By default, the Stop Responding button is not displayed. To enable it, set the `EnableStopResponding` property to `true`.

{% tabs %}

{% highlight c# %}

SfAIAssistView sfAIAssistView1 = new SfAIAssistView();
sfAIAssistView1.EnableStopResponding = true;
{% endhighlight %}

{% endtabs %}

![Windows Forms AI AssistView control StopResponding](aiassistview_images/windowsforms_aiassistview_stopresponding.png)

The button is displayed when `EnableStopResponding` is set to `true`.

## Stop Responding Event

The control provides the `StopRespondingButtonClicked` event. This is triggered when the Stop Responding button is clicked. Use it to cancel any in-flight AI request:

{% tabs %}

{% highlight c# %}
sfAIAssistView1.StopRespondingButtonClicked += SfaiAssistView1_StopResponding;

private void SfaiAssistView1_StopResponding(object sender, EventArgs e)
{
    CancelAIRequest();
}

private CancellationTokenSource cs;

private void CancelAIRequest()
{
    if (cs != null && !cs.IsCancellationRequested)
    {
        cs.Cancel();
        cs.Dispose();
        cs = null;
    }
}
{% endhighlight %}

{% endtabs %}

`CancellationTokenSource` is created and assigned to `cs` when an AI request is started, and the resulting token is passed into the AI service call. The event handler cancels that token when the user clicks Stop.

### Wiring Cancellation into an AI Request

{% tabs %}

{% highlight c# %}

private async void Chats_CollectionChanged(object sender, NotifyCollectionChangedEventArgs e)
{
    if (e.NewItems == null || e.NewItems.Count == 0) return;
    var item = e.NewItems[0] as TextMessage;
    if (item == null) return;
    if (item.Author?.Name != viewModel.CurrentUser?.Name) return;

    viewModel.ShowTypingIndicator = true;
    cs = new CancellationTokenSource();

    try
    {
        string response = await aiService.NonStreamingChatAsync(item.Text, cs.Token);
        viewModel.Chats.Add(new TextMessage
        {
            Author = new Author { Name = "Bot" },
            Text = response
        });
    }
    catch (OperationCanceledException)
    {
        // User clicked Stop Responding; no response is added.
    }
    finally
    {
        viewModel.ShowTypingIndicator = false;
    }
}
{% endhighlight %}

{% endtabs %}
