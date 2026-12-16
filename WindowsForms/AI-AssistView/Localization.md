---
layout: post
title: Localization in Windows Forms AI AssistView | Syncfusion
description: Learn how to localize built-in labels, tooltips, and accessibility strings in the Syncfusion Windows Forms AI AssistView control.
platform: windowsforms
control: SfAIAssistView
documentation: ug
---

# Localization in Windows Forms AI AssistView

Localization allows the `SfAIAssistView` control to display built-in text, tooltips, messages, and accessibility labels in different languages.

The control supports localization using `.resx` resource files. Applications can also use `ILocalizationProvider` to customize localized strings programmatically.

## How localization works

The control retrieves localized strings based on `CultureInfo.CurrentUICulture`.

1. **ILocalizationProvider:** If an application registers a localization provider and it returns a non-empty value, the control uses that value.
2. **Culture-specific resources:** Otherwise, the control retrieves the corresponding value from culture-specific `.resx` resources.
3. **Neutral resources:** If the culture-specific resource does not contain the requested key, the control uses the default English resource.
4. **Final fallback:** If no resource value is available, the resource key itself is returned.

## Localize using .resx files

The `SfAIAssistView` control supports localization through neutral and culture-specific `.resx` resource files.

### Step 1: Create a Resources folder

Create a folder named `Resources` in the application project.

### Step 2: Add the default resource file

1.	[Download](https://github.com/syncfusion/winforms-controls-localization-resx-files) or copy the default English resource file named Syncfusion.SfAIAssistView.WinForms.resx. 
2.	Add the file to the application's Resources folder. 
3.	Open the resource file in Visual Studio. 
4.	Verify that the resource file contains the built-in resource keys and their default English values.


{% tabs %}

{% highlight xml %}
<data name="ResponseToolBarItemCopy" xml:space="preserve">
    <value>Copy</value>
</data>

<data name="TypingIndicatorText" xml:space="preserve">
    <value>Typing</value>
</data>
{% endhighlight %}

{% endtabs %}

> Note: The default resource file contains the English values used when culture-specific translations are unavailable.

### Step 3: Add culture-specific resource files

1.	Right-click the Resources folder in Visual Studio.
2.	Select Add -> New Item.
3.	Select Resources File (.resx).
4.	Name the file using the control assembly name followed by the culture name.

**For German:**

`Syncfusion.SfAIAssistView.WinForms.de-DE.resx`

**For French:**

`Syncfusion.SfAIAssistView.WinForms.fr-FR.resx`

5.	Copy the required resource keys from the default English resource file. 
6.	Replace the English values with the corresponding translated values.

{% tabs %}

{% highlight xml %}
<data name="ResponseToolBarItemCopy" xml:space="preserve">
    <value>Kopieren</value>
</data>

<data name="TypingIndicatorText" xml:space="preserve">
    <value>Schreibt</value>
</data>
{% endhighlight %}

{% endtabs %}

7.	Save the resource file and rebuild the application.

### Resource-file naming convention

Resource files must follow the control assembly naming convention.

**Default resource:**

```text
Syncfusion.SfAIAssistView.WinForms.resx
```

**Culture-specific resources:**

```text
Syncfusion.SfAIAssistView.WinForms.<culture>.resx
```

**Examples:**

- `Syncfusion.SfAIAssistView.WinForms.de-DE.resx`
- `Syncfusion.SfAIAssistView.WinForms.fr-FR.resx`

**Note:** The resource keys must match the identifiers used by the control.

### Step 4: Configure the application culture

Set the required culture before initializing the control.

{% tabs %}

{% highlight c# %}
CultureInfo germanCulture = new CultureInfo("de-DE");

CultureInfo.DefaultThreadCurrentCulture = germanCulture;

CultureInfo.DefaultThreadCurrentUICulture = germanCulture;
{% endhighlight %}

{% endtabs %}

### Step 5: Register the resource assembly

If the resource files are located in another assembly or namespace, register them using `SfAIAssistViewLocalizationResourceAccessor`.

{% tabs %}

{% highlight c# %}
SfAIAssistViewLocalizationResourceAccessor.Instance.SetResources(
    typeof(Program).Assembly,
    "Syncfusion.AssistViewDemo.WinForms.Resources");
{% endhighlight %}

{% endtabs %}

When the localization resource files are stored in a different assembly or namespace, use the `SetResources()` method to register the resource assembly and namespace before initializing the control.

> Note: Replace `Syncfusion.AssistViewDemo.WinForms.Resources` with the actual resource namespace of your application.

### Step 6: Initialize the application

After configuring the culture and resources, initialize the application.

{% tabs %}

{% highlight c# %}
ApplicationConfiguration.Initialize();

Application.Run(new Form1());
{% endhighlight %}

{% endtabs %}

The control retrieves localized strings based on the configured UI culture.

### Resource fallback

When a culture-specific resource does not contain a requested key, the control uses the corresponding value from the neutral English resource.

**For example:**

**Neutral English:**

{% tabs %}

{% highlight xml %}
<data name="ResponseToolBarItemCopy" xml:space="preserve">
    <value>Copy</value>
</data>
{% endhighlight %}

{% endtabs %}

**German:**

{% tabs %}

{% highlight xml %}
<data name="ResponseToolBarItemCopy" xml:space="preserve">
    <value>Kopieren</value>
</data>
{% endhighlight %}

{% endtabs %}

If `ResponseToolBarItemCopy` is removed from the German resource file, the control displays **Copy**.

> Note: For untranslated strings, remove the entire `<data>` entry from the culture-specific resource file instead of leaving an empty `<value>`. Ensure that the corresponding key exists in the neutral English resource file.

## Localize using ILocalizationProvider

Applications can also implement `ILocalizationProvider` to customize built-in text programmatically.

### Step 1: Create a localization provider

Implement the `ILocalizationProvider` interface.

{% tabs %}

{% highlight c# %}
public class AIAssistViewLocalizer : ILocalizationProvider
{
    public string GetLocalizedString(
        CultureInfo culture,
        string name,
        object obj)
    {
        switch (name)
        {
            case SfAIAssistViewResourceIdentifiers.ResponseToolBarItemCopy:
                return "CopyCustom";

            case SfAIAssistViewResourceIdentifiers.StopRespondingButtonText:
                return "StopCustom";

            default:
                return string.Empty;
        }
    }
}
{% endhighlight %}

{% endtabs %}

The `SfAIAssistViewResourceIdentifiers` class provides resource identifiers for the built-in strings.

### Step 2: Register the provider

Assign the custom localization provider before creating the control.

{% tabs %}

{% highlight c# %}
LocalizationProvider.Provider = new AIAssistViewLocalizer();
{% endhighlight %}

{% endtabs %}

When the provider returns a non-empty string, the control uses the customized value.

If the provider returns `null` or `string.Empty`, the control continues with the existing `.resx` resource lookup.

> Note: Register `ILocalizationProvider` before initializing the `SfAIAssistView` control. When the provider returns `null` or `string.Empty`, the control uses the existing `.resx` resource values.

![Windows Forms AI AssistView control localization](aiassistview_images\windowsforms_aiassistview_localization.png)
