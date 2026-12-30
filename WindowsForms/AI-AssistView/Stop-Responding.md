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

![Windows Forms AI AssistView control StopResponding](aiassistview_images/windowsforms_aiassistview_stopresponding.png)

## Enabling the Stop Responding Button

The [`EnableStopResponding`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_EnableStopResponding) property is `true` by default, so the Stop Responding button is displayed. To hide the button, set the `EnableStopResponding` property to `false`.

{% tabs %}

{% highlight c# %}

SfAIAssistView sfAIAssistView1 = new SfAIAssistView();
sfAIAssistView1.EnableStopResponding = true;
{% endhighlight %}

{% endtabs %}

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
