---
layout: post
title: Getting Started with Syncfusion® A2UI for WinForms | Syncfusion®
description: Step-by-step guide to install Syncfusion® A2UI for WinForms and render your first A2UI v0.9 surface using Syncfusion® WinForms controls.
control: A2UI Getting Started
platform: windowsforms
documentation: ug
---

# Getting Started with Syncfusion® A2UI for WinForms

This section explains the steps to add and configure [Syncfusion® A2UI for WinForms](https://a2ui.org/specification/v0.9-a2ui/) in a WinForms application. Follow the steps below to integrate the A2UI renderer and render A2UI v0.9 content using Syncfusion® WinForms controls.

The package converts streamed [A2UI v0.9](https://a2ui.org/specification/v0.9-a2ui/) messages into a `SurfaceModel` that is rendered as native WinForms controls, including `DataGrid`, `Chart`, `Scheduler`, `Calendar`, `TreeView`, `Gauges`, and more.

The runtime is composed of two NuGet packages:

- [Syncfusion.A2UI.Core](https://www.nuget.org/packages/Syncfusion.A2UI.Core): The framework-independent A2UI v0.9 engine.
- `Syncfusion.A2UI.WinForms`: The WinForms renderer that adds 59 Syncfusion® WinForms control adapters and 26 basic A2UI catalog primitives on top of the engine. When you register the components using `BasicCatalogSetup.RegisterAll()` and `SyncfusionComponentRegistration.RegisterAll()`, it brings in the Syncfusion® WinForms control packages it depends on, including `DataGrid`, `Chart`, `Scheduler`, `Diagram`, `Maps`, `Gauges`, `TreeView`, `Spreadsheet`, and more.

> Syncfusion® A2UI for WinForms is currently in **preview (beta)** and will be published on NuGet under the package `Syncfusion.A2UI.WinForms` (with `Syncfusion.A2UI.Core` as a transitive dependency).
{% tabcontents %}
{% tabcontent Visual Studio %}

## Prerequisites

Before proceeding, ensure the following are set up:

1. Install the **.NET 8**, **.NET 10**, or **.NET 11** SDK.
2. Install Visual Studio 2022 with the Windows desktop and platform tools required by the project.

## Step 1: Create a new WinForms project

1. Select **File > New > Project**.
2. Choose the appropriate **WinForms application** template.
3. Enter the project name and location.
4. Select .NET 8, .NET 10, or .NET 11, and create the project.

## Step 2: Install the Syncfusion® WinForms A2UI NuGet package

1. In **Solution Explorer**, right-click the project and choose **Manage NuGet Packages**.
2. Search for `Syncfusion.A2UI.WinForms` and install the latest compatible version.
3. Restore and build the project.

{% endtabcontent %}
{% tabcontent Visual Studio Code %}

## Prerequisites

Before proceeding, ensure the following are set up:

1. Install the **.NET 8**, **.NET 10**, or **.NET 11** SDK.
2. Install Visual Studio Code and C# Dev Kit.
3. Install the Windows desktop and platform tools required by the existing project.

## Step 1: Create a new WinForms project

Open the Command Palette, select **.NET: New Project**, and choose the appropriate WinForms template. For WinUI, an existing WinUI 3 project created with the Windows App SDK templates can also be used.

## Step 2: Install the Syncfusion® WinForms A2UI NuGet package

Open the integrated terminal in the project directory and run:

{% tabs %}
{% highlight powershell %}
dotnet add package Syncfusion.A2UI.WinForms
dotnet restore
dotnet build
{% endhighlight %}
{% endtabs %}

{% endtabcontent %}
{% tabcontent JetBrains Rider %}

## Prerequisites

Before proceeding, ensure the following are set up:

1. Install the **.NET 8**, **.NET 10**, or **.NET 11** SDK.
2. Install a Rider version that supports the selected target framework and Windows desktop project.
3. Install the Windows desktop and platform tools required by the project.

## Step 1: Create a new WinForms project

Create or open the WinForms solution and select .NET 8, .NET 10, or .NET 11 as the target framework.

## Step 2: Install the Syncfusion® WinForms A2UI NuGet package

1. Open **Manage NuGet Packages** for the project.
2. Search for `Syncfusion.A2UI.WinForms` and install the latest compatible version.
3. Restore and build the project.

{% endtabcontent %}
{% endtabcontents %}

> The required Syncfusion® WinForms control packages are restored with or referenced by the A2UI package according to its package dependencies. See [Supported Components](./supported-components) for the complete component catalog.

## Register the A2UI service

Register the basic A2UI components and Syncfusion WinForms component renderers. Combine their schemas into a catalog, and create a `MessageProcessor` to process A2UI messages.

{% tabs %}
{% highlight C# %}

using Syncfusion.A2UI.Core.Catalog;
using Syncfusion.A2UI.Core.Processing;
using Syncfusion.A2UI.WinForms.Catalog;
using Syncfusion.A2UI.WinForms.SyncfusionComponents;

private static MessageProcessor CreateProcessor()
{
    SyncfusionComponentRegistration.RegisterAll();
    BasicCatalogSetup.RegisterAll();

    var schemas = new List<IComponentSchema>(SyncfusionComponentFactory.AllSchemas);

    schemas.AddRange(Syncfusion.A2UI.Core.BasicCatalog.BasicComponents.All);

    var catalog = new Catalog("winforms-app3", schemas, Syncfusion.A2UI.Core.BasicCatalog.BasicFunctions.All);

    return new MessageProcessor(new[] { catalog }, _ => { });
}

{% endhighlight %}
{% endtabs %}

## Register the Syncfusion® license key

The Syncfusion® WinForms components require a valid license key to be registered before they render without a trial-license. The A2UI adapters call into the same components under the hood, so a registered key is required even when the UI is generated by an agent.

For instructions on generating and registering a license key, see [Register License Key in a WinForms application](https://help.syncfusion.com/windowsforms/licensing/overview).

{% tabs %}
{% highlight C# %}
using Syncfusion.Licensing;

SyncfusionLicenseProvider.RegisterLicense("YOUR LICENSE KEY");
{% endhighlight %}
{% endtabs %}

## Import the A2UI namespace

Add the following namespace in XAML or C#.

{% tabs %}
{% highlight C# %}
using Syncfusion.A2UI.WinForms.Hosting;
{% endhighlight %}
{% endtabs %}

## Render your first WinForms A2UI surface


Open `MainForm.cs`. Parse the A2UI JSON, process the generated messages using `MessageProcessor`, retrieve the surface from the processor model, and attach the surface to the `A2uiSurface` control.


{% tabs %}
{% highlight C# %}

using System.Text.Json;
using Syncfusion.A2UI.Core.Processing;
using Syncfusion.A2UI.Core.Serialization;
using Syncfusion.A2UI.WinForms.Hosting;
using WinForms = System.Windows.Forms;

public sealed class MainForm : WinForms.Form
{
    private const string SurfaceId = "orders";

    private readonly MessageProcessor _processor;
    private readonly A2uiSurface _ordersSurface;

    public MainForm() : this(CreateProcessor())
    {
    }

    public MainForm(MessageProcessor processor)
    {
        ArgumentNullException.ThrowIfNull(processor);
        _processor = processor;
        _ordersSurface = new A2uiSurface
        {
            Name = "OrdersSurface",
            Dock = WinForms.DockStyle.Fill,
            Margin = WinForms.Padding.Empty,
            BackColor = Color.White,
        };
        Controls.Add(_ordersSurface);
        Shown += OnFormShown;
        FormClosed += OnFormClosed;
    }

    private void OnFormShown(object? sender, EventArgs e)
    {
        RenderSurface();
    }

    private void RenderSurface()
    {
        SuspendLayout();
        try
        {
            DeleteExistingSurface();
            using JsonDocument document = JsonDocument.Parse(OrdersJson);
            var messages = A2uiJson.ParseMessages(document.RootElement);
            _processor.ProcessMessages(messages);
            var surface =_processor.Model.GetSurface(SurfaceId) ?? throw new InvalidOperationException($"Surface '{SurfaceId}' was not created.");
            _ordersSurface.Attach(surface);
        }
        catch (JsonException exception)
        {
            ShowRenderingError("The A2UI JSON is invalid.", exception);
        }
        catch (Exception exception)
        {
            ShowRenderingError("The A2UI surface could not be rendered.", exception);
        }
        finally
        {
            ResumeLayout(true);
        }
    }

    private void DeleteExistingSurface()
    {
        try
        {
            _processor.Model.DeleteSurface(SurfaceId);
        }
        catch (KeyNotFoundException)
        {
            // The surface has not been created.
        }
        catch (InvalidOperationException)
        {
            // The surface is not currently registered.
        }
    }

    private void ShowRenderingError(string message, Exception exception)
    {
        System.Diagnostics.Debug.WriteLine(exception);

        WinForms.MessageBox.Show(this, $"{message}{Environment.NewLine}{Environment.NewLine}" + exception.Message, "A2UI Rendering Error", WinForms.MessageBoxButtons.OK, WinForms.MessageBoxIcon.Error);
    }

    private void OnFormClosed(object? sender, WinForms.FormClosedEventArgs e)
    {
        Shown -= OnFormShown;
        FormClosed -= OnFormClosed;
        DeleteExistingSurface();
    }
}

{% endhighlight %}
{% endtabs %}

Open `Program.cs` and configure the application to launch MainForm. The form creates the A2UI MessageProcessor, hosts the `A2uiSurface`, and renders the surface when the form is displayed.

{% tabs %}
{% highlight c# %}

namespace WinFormsApp3;

internal static class Program
{
    [STAThread]
    private static void Main()
    {
        ApplicationConfiguration.Initialize();
        Application.Run(new MainForm());
    }
}

{% endhighlight %}
{% endtabs %}

The page renders a Syncfusion® WinForms `SfDataGrid` populated with sample order data. The interface is driven by an A2UI v0.9 message list. No agent is involved in this example.

> In production, replace the embedded JSON with messages streamed from an [A2UI v0.9-compatible agent](https://a2ui.org/specification/v0.9-a2ui/).

## See also

- [Overview](./overview)
- [Supported Components](./supported-components)
- [A2UI v0.9 protocol](https://a2ui.org/specification/v0.9-a2ui/)
