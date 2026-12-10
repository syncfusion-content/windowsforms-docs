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

## Create a Windows Forms project

In Visual Studio, create a Windows Forms App project and select a target framework supported by your application.

## Install the Markdown Viewer NuGet package

1. In **Solution Explorer**, right-click the project and choose **Manage NuGet Packages**
2. Search for `Syncfusion.SfMarkdownViewer.WinForms` and install the package
3. Restore the project packages

The control uses the Microsoft Edge WebView2 Runtime to render content.

## Assembly deployment

The Markdown Viewer package references the following Syncfusion assemblies:

* `Syncfusion.SfMarkdownViewer.WinForms`
* `Syncfusion.Markdown`
* `Syncfusion.Shared.Base`

For package and assembly requirements, see [Control Dependencies](https://help.syncfusion.com/windowsforms/control-dependencies#sfmarkdownviewer).

## Add the control through the designer

Add the `SfMarkdownViewer` to a form through the Visual Studio designer as follows:

1. Make sure the `Syncfusion.SfMarkdownViewer.WinForms` NuGet package is installed in the project
2. Open the form in the Visual Studio designer
3. Drag `SfMarkdownViewer` from the **Toolbox** onto the form
4. Set its `Dock` property to `Fill` to use the available form area

If `SfMarkdownViewer` is not listed in the **Toolbox**, rebuild the project after installing the package.

![SfMarkdownViewer in the Visual Studio Toolbox](Getting-Started_images/windows-forms-markdownviewer-toolbox.png)

## Add the control through the designer using an installed build

You can also add `SfMarkdownViewer` from the Syncfusion Windows Forms build installed on your computer. The installer configures the Visual Studio Toolbox for Windows Forms .NET Framework projects.

1. Install the Syncfusion Essential Studio Windows Forms build. During setup, select **Configure Syncfusion controls in Visual Studio** and **Register Syncfusion assemblies in GAC**. For installation steps, see [Install the Windows Forms offline installer](https://help.syncfusion.com/windowsforms/installation/offline-installer/how-to-install).
2. Create or open a Windows Forms **.NET Framework** project in Visual Studio.
3. Open the form in the designer, find `SfMarkdownViewer` in the Syncfusion section of the **Toolbox**, and drag it onto the form.
4. Build the project to verify the control and its references.

### Resolve the missing WebView2 assembly exception

When you drag `SfMarkdownViewer` from the **Toolbox** using the installed build, Visual Studio may display an exception stating that it cannot load `Microsoft.Web.WebView2.WinForms`. Install the [Microsoft.Web.WebView2 NuGet package](https://www.nuget.org/packages/Microsoft.Web.WebView2) in the project, rebuild the project, and try adding the control again.

![Missing WebView2 assembly exception when adding SfMarkdownViewer](Getting-Started_images/winforms-markdown-viewer-toolbox-exception.png)

If the control is not available in the Toolbox, use the [Toolbox Configuration utility](https://help.syncfusion.com/windowsforms/visual-studio-integration/toolbox-configuration) to configure the installed build for your Visual Studio version.

## Add the control through code

Import the `Syncfusion.WinForms.MarkdownViewer` namespace. Create the control, assign Markdown to its `Source` property, and add it to the form's `Controls` collection.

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
