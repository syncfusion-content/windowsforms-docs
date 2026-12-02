---
layout: post
title: Events in Windows Forms Markdown Viewer | Syncfusion®
description: Learn how to handle hyperlink activation and Markdown source changes in the Syncfusion® Windows Forms Markdown Viewer control.
platform: windowsforms
control: SfMarkdownViewer
documentation: ug
---

# Events in Windows Forms Markdown Viewer

The [`SfMarkdownViewer`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.SfMarkdownViewer.html) control provides the [`HyperlinkClicked`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.SfMarkdownViewer.html#Syncfusion_WinForms_MarkdownViewer_SfMarkdownViewer_HyperlinkClicked) and [`SourceChanged`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.SfMarkdownViewer.html#Syncfusion_WinForms_MarkdownViewer_SfMarkdownViewer_SourceChanged) events.

## HyperlinkClicked event

The event occurs when a hyperlink in the rendered document is activated. The [`MarkdownHyperlinkClickedEventArgs`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.MarkdownHyperlinkClickedEventArgs.html) arguments provide the clicked URL through [`Url`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.MarkdownHyperlinkClickedEventArgs.html#Syncfusion_WinForms_MarkdownViewer_MarkdownHyperlinkClickedEventArgs_Url) and let you cancel the default navigation by setting [`Cancel`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.MarkdownHyperlinkClickedEventArgs.html#Syncfusion_WinForms_MarkdownViewer_MarkdownHyperlinkClickedEventArgs_Cancel) to `true`.

By default, HTTP, HTTPS, and mailto links open in the system handler. Other URL schemes raise the event but do not trigger default navigation.

### Cancel default navigation

Cancel the default action to handle a link in your application.

{% tabs %}
{% highlight c# %}

markdownViewer.HyperlinkClicked += MarkdownViewer_HyperlinkClicked;

private void MarkdownViewer_HyperlinkClicked(object sender, MarkdownHyperlinkClickedEventArgs e)
{
    e.Cancel = true;
}

{% endhighlight %}
{% endtabs %}

### Get the clicked URL

Read the `Url` property to inspect the activated hyperlink.

{% tabs %}
{% highlight c# %}

private void MarkdownViewer_HyperlinkClicked(object sender, MarkdownHyperlinkClickedEventArgs e)
{
    string url = e.Url;
    statusLabel.Text = url;
}

{% endhighlight %}
{% endtabs %}

## SourceChanged event

The [`SourceChanged`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.SfMarkdownViewer.html#Syncfusion_WinForms_MarkdownViewer_SfMarkdownViewer_SourceChanged) event occurs when the [`Source`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.SfMarkdownViewer.html#Syncfusion_WinForms_MarkdownViewer_SfMarkdownViewer_Source) property changes, before the new content is rendered. For an example, see [Respond to source changes](Loading-Content#respond-to-source-changes).
