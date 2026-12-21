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

The control supports localization using `.resx` resource files. Applications can also use [`ILocalizationProvider`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.Windows.Forms.LocalizationProvider.html) to customize localized strings programmatically.

## How localization works

The control retrieves localized strings based on `CultureInfo.CurrentUICulture`.

1. **ILocalizationProvider:** If an application registers a localization provider and it returns a non-empty value, the control uses that value.
2. **Culture-specific resources:** Otherwise, the control retrieves the corresponding value from culture-specific `.resx` resources.
3. **Neutral resources:** If the culture-specific resource does not contain the requested key, the control uses the default English resource.
4. **Final fallback:** If no resource value is available, the resource key itself is returned.

## Localize SfAIAssistView using .resx file

You can localize the `SfAIAssistView` control by adding a resource file for each language.

### Changing application culture

When you are changing the application culture, you can localize the application based on the application culture by creating a `.resx` file.

{% tabs %}

{% highlight c# %}
CultureInfo germanCulture = new CultureInfo("de-DE");

CultureInfo.DefaultThreadCurrentCulture = germanCulture;

CultureInfo.DefaultThreadCurrentUICulture = germanCulture;
{% endhighlight %}

{% endtabs %}

### Creating .resx files

You can create `.resx` files for any language by following these steps:

N> You can get the default resource files of all Syncfusion Windows Forms libraries from [View resource files in GitHub](https://github.com/syncfusion/winforms-controls-localization-resx-files).

1. Right-click your project and click `New Folder`, and set the name as `Resources`.

2. Add the default resource file `Syncfusion.SfAIAssistView.WinForms.resx` into the `Resources` folder so you can see the key names and values of the default strings used in `SfAIAssistView`.

3. Right-click the `Resources` folder and select `Add` and then `New Item`. In the `Add New Item` wizard, select the `Resources File` option and name the file as `Syncfusion.SfAIAssistView.WinForms.<culture name>.resx`. For example, name it `Syncfusion.SfAIAssistView.WinForms.de-DE.resx` for German culture or `Syncfusion.SfAIAssistView.WinForms.fr-FR.resx` for French culture.

4. Select `Add` to add the culture-specific resource file to the `Resources` folder.

5. Copy the key names from the default resource file (`Syncfusion.SfAIAssistView.WinForms.resx`) and change their corresponding values based on the culture.

N> For untranslated strings, remove the entire `<data>` entry from the culture-specific resource file instead of leaving an empty `<value>`. Ensure that the corresponding key exists in the neutral English resource file.

### Localize when resource file is present in different namespaces or assemblies

If the `.resx` resource files are stored in a different assembly or namespace, register them using [`SfAIAssistViewLocalizationResourceAccessor.Instance.SetResources`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.Windows.Forms.LocalizationResourceAccessor.html#Syncfusion_Windows_Forms_LocalizationResourceAccessor_SetResources_System_Reflection_Assembly_System_String_):

{% tabs %}

{% highlight c# %}
SfAIAssistViewLocalizationResourceAccessor.Instance.SetResources(
    typeof(Program).Assembly,
    "Syncfusion.AssistViewDemo.WinForms.Resources");
{% endhighlight %}

{% endtabs %}

N> Replace `Syncfusion.AssistViewDemo.WinForms.Resources` with the actual resource namespace of your application.

### Resource fallback

When a culture-specific resource does not contain a requested key, the control uses the corresponding value from the neutral English resource. For example, if `ResponseToolBarItemCopy` is removed from `Syncfusion.SfAIAssistView.WinForms.de-DE.resx`, the control displays **Copy**.

![Windows Forms AI AssistView control localization](aiassistview_images\windowsforms_aiassistview_localization.png)

## Localize using ILocalizationProvider

Applications can also implement `ILocalizationProvider` to customize built-in text programmatically.

### Create a localization provider

Implement the `ILocalizationProvider` interface.

{% tabs %}

{% highlight c# %}
public class AIAssistViewLocalizer : ILocalizationProvider
{
    public string GetLocalizedString(CultureInfo culture, string name, object obj)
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

The [`SfAIAssistViewResourceIdentifiers`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistViewResourceIdentifiers.html) class provides resource identifiers for the built-in strings.

### Register the provider

Assign the custom localization provider using [`LocalizationProvider.Provider`](https://help.syncfusion.com/cr/windowsforms/Syncfusion.Windows.Forms.LocalizationProvider.html) before creating the control.

{% tabs %}

{% highlight c# %}
LocalizationProvider.Provider = new AIAssistViewLocalizer();
{% endhighlight %}

{% endtabs %}

When the provider returns a non-empty string, the control uses the customized value.

If the provider returns `null` or `string.Empty`, the control continues with the existing `.resx` resource lookup.

N> Register `ILocalizationProvider` before initializing the `SfAIAssistView` control. When the provider returns `null` or `string.Empty`, the control uses the existing `.resx` resource values.