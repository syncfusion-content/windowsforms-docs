---
layout: post
title: Getting Started with Windows Forms Markdown Viewer | Syncfusion®
description: Learn how to add the Syncfusion® Windows Forms Markdown Viewer control to an application and display Markdown content.
platform: windowsforms
control: SfMarkdownViewer
documentation: ug
keywords: windows forms markdown viewer, syncfusion markdown viewer, sfmarkdownviewer, winforms markdown rendering
---

# Getting Started with Windows Forms Markdown Viewer

This section explains how to add the Windows Forms Markdown Viewer ([`SfMarkdownViewer`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.MarkdownViewer.SfMarkdownViewer.html)) control to a Windows Forms application and display Markdown content.

## Assembly Deployment

Refer to the [control dependencies](https://help.syncfusion.com/windowsforms/control-dependencies#sfmarkdownviewer) section to get the list of assemblies or the [NuGet package](https://help.syncfusion.com/windowsforms/installation/install-nuget-packages) that needs to be added as a reference to use the SfMarkdownViewer control in an application.

The control uses the Microsoft Edge WebView2 Runtime to render content.

## Creating Application with Windows Forms Markdown Viewer

In this walkthrough, users will create a Windows Forms application that contains the Markdown Viewer control.

### Creating the Project

Create a new Windows Forms project in Visual Studio and select a target framework supported by your application.

### Adding Control via Designer

Windows Forms Markdown Viewer (SfMarkdownViewer) control can be added to the application by dragging it from the **Toolbox** and dropping it in the designer. The required assembly references will be added automatically.

![SfMarkdownViewer in the Visual Studio Toolbox](Getting-Started_images/windows-forms-markdownviewer-toolbox.png)

#### Resolve the missing WebView2 assembly exception

When adding `SfMarkdownViewer` from the **Toolbox** using the installed Syncfusion Windows Forms build, Visual Studio may display an exception stating that it cannot load `Microsoft.Web.WebView2.WinForms`. Install the [Microsoft.Web.WebView2 NuGet package](https://www.nuget.org/packages/Microsoft.Web.WebView2) in the project, rebuild the project, and try adding the control again.

![Missing WebView2 assembly exception when adding SfMarkdownViewer](Getting-Started_images/winforms-markdown-viewer-toolbox-exception.png)

### Adding Control in Code

To add the control manually, do the following steps:

1. Add the required [assembly references](https://help.syncfusion.com/windowsforms/control-dependencies#sfmarkdownviewer) or install the [NuGet package](https://help.syncfusion.com/windowsforms/installation/install-nuget-packages) in the project.
2. Create an instance of the `SfMarkdownViewer` control and add it to the form.

{% tabs %}
{% highlight c# %}

using System.Windows.Forms;
using Syncfusion.WinForms.MarkdownViewer;

public partial class MainForm : Form
{
    public MainForm()
    {
        InitializeComponent();

        SfMarkdownViewer markdownViewer = new SfMarkdownViewer
        {
            Dock = DockStyle.Fill
        };

        Controls.Add(markdownViewer);
    }
}

{% endhighlight %}
{% endtabs %}

### Load Markdown Content

Set the `Source` property to display content in the Markdown Viewer. It accepts Markdown text, a local file path, a file URI, or an HTTP/HTTPS URL. The following example sets `Source` to a Markdown string:

{% tabs %}
{% highlight c# %}

using System.Windows.Forms;
using Syncfusion.WinForms.MarkdownViewer;

public partial class MainForm : Form
{
    public MainForm()
    {
        InitializeComponent();

        SfMarkdownViewer markdownViewer = new SfMarkdownViewer
        {
            Dock = DockStyle.Fill,
            Source = "# What is the Markdown Viewer?  
                      The MarkdownViewer control is used to render and preview Markdown files. It converts markdown syntax into a clean, readable format and supports elements such as headings, lists, code blocks, tables, and other common markdown structures.

                      # Header 1  
                      Used for the main title or top-level heading in a Markdown document.

                      ## Header 2  
                      Used to define major sections within your Markdown content."
        };

        Controls.Add(markdownViewer);
    }
}

{% endhighlight %}
{% endtabs %}

![Markdown Viewer](Getting-Started_images/winforms-markdown-viewer-gettingstarted.png)

For details on assigning Markdown strings, files, and URLs, see [Loading Markdown Content](Loading-Content). For a feature overview of Syncfusion Windows Forms controls, see the [Windows Forms UI controls feature tour](https://www.syncfusion.com/winforms-ui-controls).
