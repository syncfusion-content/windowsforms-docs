---
layout: post
title: About Syncfusion Windows Forms AI AssistView Control | Syncfusion
description: 	Learn about introduction of Syncfusion Essential Studio Windows Forms AI AssistView control and more details.
platform: windowsforms
control: SfAIAssistView
documentation: ug
---

# About Syncfusion Windows Forms SfAIAssistView Control

The Syncfusion Windows Forms AI AssistView ([SfAIAssistView](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html)) control is used to enhance interaction between users and AI services. It offers a user-friendly interface for creating intelligent and responsive applications with AI services. Users can easily customize its appearance.

## Prerequisites

- **Required package:** [Syncfusion.SfAIAssistView.WinForms](https://www.nuget.org/packages/Syncfusion.SfAIAssistView.WinForms) NuGet package (or the equivalent Syncfusion WinForms assemblies). See [Getting Started](https://help.syncfusion.com/windowsforms/ai-assistview/getting-started) for installation details.

## Use Cases

AI AssistView is well suited for:

- AI chat assistants integrated into desktop applications.
- Customer support or help-desk conversational UIs.
- Productivity tools that require natural-language input and suggestions.

## Key Features

- **Suggestions**: Offers selectable response suggestions to expedite the flow of conversation. See [Suggestions](https://help.syncfusion.com/windowsforms/ai-assistview/suggestions).
- **Typing indicator**: Displays a loading indicator to represent asynchronous communication with AI services. See [Typing Indicator](https://help.syncfusion.com/windowsforms/ai-assistview/typing-indicator).
- **Banner customization**: The AI AssistView supports a customizable banner at the top, which allows users to display additional information such as a welcome note or an introduction to integrated AI services. See [Customization](https://help.syncfusion.com/windowsforms/ai-assistview/customization).
- **Theme**: AI AssistView supports both light and dark themes, allowing it to automatically adjust based on the system’s theme settings. This ensures a consistent and visually appealing experience for users in any environment.
- **Response toolbar**: Provides Copy, Regenerate, Like, Dislike, and custom action buttons for each bot response. See [Response Toolbar](https://help.syncfusion.com/windowsforms/ai-assistview/response-toolbar).
- **Stop responding**: Allows users to cancel an in-flight AI response. See [Stop Responding](https://help.syncfusion.com/windowsforms/ai-assistview/stop-responding).
- **OpenAI integration**: Connect to OpenAI or Azure OpenAI to power responses. See [OpenAI Integration](https://help.syncfusion.com/windowsforms/ai-assistview/open-ai).
- **Conversation history**: Shows a pane of saved conversations that users can open, search, pin, rename, delete and organize into groups.
- **Empty View**: Shows a customizable greeting, starter suggestions and a centered composer before the first message.
- **Input composer**: Two layouts (`Collapsed` and `Expanded`), styled corners, borders, shadow, focus glow and send button.
- **Streaming text generation**: Reveals bot responses progressively with a thinking indicator, a blinking cursor and host-driven chunk streaming.
- **Right-to-left support**: Mirrors the layout, text and composer for right-to-left languages such as Arabic and Hebrew. See [Right-to-Left Support](#right-to-left-support).
- **Events**: Handle the [PromptRequest](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_PromptRequest), [ResponseToolBarItemClicked](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ResponseToolBarItemClicked), [MessagesChanged](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_MessagesChanged), [ConversationActionInvoked](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ConversationActionInvoked),  and [StopRespondingButtonClicked](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_StopRespondingButtonClicked) events.

## Right-to-Left Support

Set the `RightToLeft` property to `RightToLeft.Yes` to mirror the control for right-to-left languages. The message bubbles, the composer and the send button follow the reading direction.

{% tabs %}

{% highlight c# %}
sfAIAssistView1.RightToLeft = RightToLeft.Yes;
{% endhighlight %}

{% endtabs %}

![Windows Forms AI AssistView with right-to-left layout](aiassistview_images/windowsforms-aiassistview-rtl_support.png)
