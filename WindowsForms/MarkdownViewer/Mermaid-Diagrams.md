---
layout: post
title: Mermaid Support in Windows Forms Markdown Viewer | Syncfusion®
description: Learn how to render Mermaid diagrams from Markdown code blocks and customize their appearance in the Syncfusion® Windows Forms Markdown Viewer.
platform: windowsforms
control: SfMarkdownViewer
documentation: ug
---

# Mermaid Diagram Support in Windows Forms Markdown Viewer

The [SfMarkdownViewer](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.SfMarkdownViewer.html) control renders Mermaid code blocks as diagrams. Assign a Mermaid code fence to its [Source](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.SfMarkdownViewer.html#Syncfusion_WinForms_MarkdownViewer_SfMarkdownViewer_Source) property to display a diagram.

{% tabs %}
{% highlight c# %}

markdownViewer.Source = @"# Mermaid Flowchart

                        Mermaid flowcharts let you describe processes and decision trees in plain text. The viewer renders them into clear, interactive diagrams.

                        ---

                        ```mermaid
                        flowchart TD
                            A[User Opens App] --> B[MarkdownViewer Loads]
                            B --> C{Contains Mermaid?}
                            C -->|Yes| D[Render Diagram]
                            C -->|No| E[Render Plain Markdown]
                            D --> F[Display Enhanced Output]
                            E --> F

                        ```
";

{% endhighlight %}
{% endtabs %}

**Output:**

![Mermaid flowchart rendered in Windows Forms Markdown Viewer](Mermaid_diagram_images/windows-forms-markdownviewer-mermaid.png)

The control loads Mermaid from `cdn.jsdelivr.net` only when the Markdown contains a Mermaid diagram. Ensure the application can access this host for diagrams to render.

Set the viewer's [Style](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.SfMarkdownViewer.html#Syncfusion_WinForms_MarkdownViewer_SfMarkdownViewer_Style).[MermaidStyle](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.MarkdownStyle.html#Syncfusion_WinForms_MarkdownViewer_MarkdownStyle_MermaidStyle) settings to customize the diagram's background and border.
