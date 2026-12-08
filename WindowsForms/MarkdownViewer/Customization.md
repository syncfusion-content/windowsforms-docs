---
layout: post
title: Customization in Windows Forms Markdown Viewer | Syncfusion®
description: Learn how to customize Markdown element colors, fonts, and backgrounds in the Syncfusion® Windows Forms Markdown Viewer control.
platform: windowsforms
control: SfMarkdownViewer
documentation: ug
---

# Customization in Windows Forms Markdown Viewer

The [`SfMarkdownViewer`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.SfMarkdownViewer.html) control provides a flexible styling system through its [`Style`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.SfMarkdownViewer.html#Syncfusion_WinForms_MarkdownViewer_SfMarkdownViewer_Style) property, which exposes a [`MarkdownStyle`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.MarkdownStyle.html) object. Use it to customize the appearance of rendered Markdown elements. Style sizes use CSS pixels.

## Style settings for Markdown Viewer

The `MarkdownStyle` class provides style customization for the document background and Markdown elements through these properties:

* `BackColor` – Sets the background color of the rendered document.
* `ParagraphStyle` – Defines the style for paragraph text.
* `HeaderStyle` – Defines the default style for headings.
* `H1Style` to `H6Style` – Defines styles for individual heading levels.
* `ListStyle` – Applies to ordered and unordered lists.
* `TableStyle` – Applies to tables, including header and content cells.
* `BlockQuoteStyle` – Styles block quotes.
* `InlineQuoteStyle` – Styles inline code.
* `ThematicStyle` – Styles horizontal rules.
* `LinkStyle` – Defines hyperlink appearance.
* `CodeBlockStyle` – Applies to fenced code blocks.
* `MermaidStyle` – Customizes Mermaid diagram background and border.

Each element style provides properties appropriate to its content, such as font, foreground, background, or border settings.

## Customize element styles

Set the properties on the viewer's existing `Style` object to customize its appearance.

{% tabs %}
{% highlight c# %}

using System.Drawing;
using Syncfusion.WinForms.MarkdownViewer;

markdownViewer.Source = "# What is the Markdown Viewer ?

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
