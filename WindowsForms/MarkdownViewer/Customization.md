---
layout: post
title: Customization in Windows Forms Markdown Viewer | Syncfusion®
description: Customize Markdown element colors, fonts, and backgrounds in the Windows Forms Markdown Viewer.
platform: windowsforms
control: SfMarkdownViewer
documentation: ug
---

# Customization in Windows Forms Markdown Viewer

Use the [`Style`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.SfMarkdownViewer.html#Syncfusion_WinForms_MarkdownViewer_SfMarkdownViewer_Style) property of the [`SfMarkdownViewer`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.SfMarkdownViewer.html) control to customize the appearance of rendered Markdown elements. [`MarkdownStyle`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.MarkdownStyle.html) provides these settings. Style sizes use CSS pixels.

## Markdown style settings

`MarkdownStyle` provides settings for the document background and these elements:

* `ParagraphStyle` – Paragraph text
* `HeaderStyle` and `H1Style` through `H6Style` – Headings
* `LinkStyle` – Hyperlinks
* `ListStyle` – Ordered and unordered lists
* `TableStyle` – Table background, borders, headers, and content
* `CodeBlockStyle` and `InlineQuoteStyle` – Fenced code blocks and inline code
* `BlockQuoteStyle` – Block quotes
* `ThematicStyle` – Horizontal rules
* `MermaidStyle` – Mermaid diagram background and border

Each element style supports `ForeColor` and `Font`. Depending on the style type, you can also set background or border properties. For example, `TableStyle.HeaderStyle` and `TableStyle.ContentStyle` customize table cells.

## Customize element styles

Set the properties on the viewer's existing `Style` object to customize its appearance.

{% tabs %}
{% highlight c# %}

using System.Drawing;
using Syncfusion.WinForms.MarkdownViewer;

markdownViewer.Source = @"# What is the Markdown Viewer ?

The Markdown Viewer is a Windows Forms control that renders Markdown content with full formatting support. It supports headings, bold and italic text, lists, tables, images, code blocks, and more.

# Header 1

Used for the Main title or top-level heading in a Markdown document.

## Header 2

Used to define major sections within your Markdown content.";

markdownViewer.Style.H1Style.ForeColor = Color.MediumPurple;
markdownViewer.Style.H1Style.Font = new Font("Segoe UI", 50F, FontStyle.Regular, GraphicsUnit.Pixel);
markdownViewer.Style.H2Style.ForeColor = Color.MediumPurple;
markdownViewer.Style.H2Style.Font = new Font("Segoe UI", 50F, FontStyle.Regular, GraphicsUnit.Pixel);
markdownViewer.Style.ParagraphStyle.Font = new Font("Segoe UI", 15F, FontStyle.Regular, GraphicsUnit.Pixel);

{% endhighlight %}
{% endtabs %}

The following image shows the rendered output with the customized heading and paragraph styles:

![Markdown Viewer with customized styles](Customization_images/windows-forms-markdownviewer-customization.png)

The viewer updates the rendered document when a style value changes. The control's `BackColor` stays synchronized with `MarkdownStyle.BackColor`.
