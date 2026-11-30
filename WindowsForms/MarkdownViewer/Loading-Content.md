---
layout: post
title: Loading Markdown Content in Windows Forms Markdown Viewer | Syncfusion®
description: Load Markdown strings, local files, file URIs, and HTTP or HTTPS URLs in the Windows Forms Markdown Viewer.
platform: windowsforms
control: SfMarkdownViewer
documentation: ug
---

# Loading Markdown Content in Windows Forms Markdown Viewer

Set the [`Source`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.SfMarkdownViewer.html#Syncfusion_WinForms_MarkdownViewer_SfMarkdownViewer_Source) property to load content in the [`SfMarkdownViewer`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.SfMarkdownViewer.html). The control accepts raw Markdown text, an existing local file path, a file URI, or an HTTP/HTTPS URL.

## Load a Markdown string

Assign Markdown text directly to `Source`.

{% tabs %}
{% highlight c# %}

markdownViewer.Source = @"# What is the Markdown Viewer?

The Windows Forms Markdown Viewer control is used to render and preview Markdown files. It converts Markdown syntax into a clean, readable format and supports elements such as headings, lists, code blocks, tables, and other common Markdown structures.

# Header 1
Used for the main title or top-level heading in a Markdown document.

## Header 2
Used to define major sections within your Markdown content.";

{% endhighlight %}
{% endtabs %}

## Load a local file

Assign an existing Markdown file path or file URI to `Source`. Relative image paths in the document resolve from the folder containing the Markdown file.
If a value looks like a file path but the file does not exist, the control does not render that value as Markdown.

{% tabs %}
{% highlight c# %}

using System.IO;
using System.Windows.Forms;

string filePath = Path.Combine(Application.StartupPath, "Content", "Readme.md");
markdownViewer.Source = filePath;

{% endhighlight %}
{% endtabs %}

## Load content from a URL

Assign an HTTP or HTTPS URL to `Source` to load remote Markdown content.

{% tabs %}
{% highlight c# %}

markdownViewer.Source = "https://raw.githubusercontent.com/SyncfusionExamples/wpf-tabsplitter-example/refs/heads/master/README.md";

{% endhighlight %}
{% endtabs %}

Remote content requires network access. The control also loads Mermaid support from a content delivery network when the document contains a Mermaid diagram.

## Respond to source changes

The [`SourceChanged`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.SfMarkdownViewer.html#Syncfusion_WinForms_MarkdownViewer_SfMarkdownViewer_SourceChanged) event occurs after the [`Source`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.SfMarkdownViewer.html#Syncfusion_WinForms_MarkdownViewer_SfMarkdownViewer_Source) value changes and before the new content is rendered.

{% tabs %}
{% highlight c# %}

markdownViewer.SourceChanged += MarkdownViewer_SourceChanged;

private void MarkdownViewer_SourceChanged(object sender, EventArgs e)
{
    statusLabel.Text = "Markdown source changed";
}

{% endhighlight %}
{% endtabs %}
