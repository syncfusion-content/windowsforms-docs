---
layout: post
title: Conversation History in Windows Forms AI AssistView | Syncfusion
description: Learn how to show the conversation history pane, manage conversations and groups, and handle conversation events in the Syncfusion Windows Forms AI AssistView control.
platform: windowsforms
control: SfAIAssistView
documentation: ug
---

# Conversation History in Windows Forms AI AssistView

The Windows Forms [SfAIAssistView](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html) control can show a conversation history pane next to the chat area. The pane lists saved conversations, lets users open, rename, pin, delete and group them, and starts new chats. Your application supplies the conversations and the AI replies, and the control displays them.

The feature is off by default. Existing applications behave as before until you set [ShowNavigationView](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ShowNavigationView) to `true`.

![Windows Forms AI AssistView control Conversation History](aiassistview_images/windowsforms_aiassistview_conversation_history.webp)

## Prerequisites

- **Required package:** [Syncfusion.SfAIAssistView.WinForms](https://www.nuget.org/packages/Syncfusion.SfAIAssistView.WinForms) NuGet package. See [Getting Started](https://help.syncfusion.com/windowsforms/ai-assistview/getting-started) for installation details.
- A control build that contains the conversation history members, such as [ShowNavigationView](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ShowNavigationView), [MessagesChanged](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_MessagesChanged), [NavigationHeaderIcon](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_NavigationHeaderIcon) and [PromptRequestEventArgs.Messages](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.PromptRequestEventArgs.html#Syncfusion_WinForms_AIAssistView_PromptRequestEventArgs_Messages). Older builds do not have them.
- `SfAIAssistView` has been created and added to your form.
- The following `using` directives are included in your file:

{% tabs %}

{% highlight c# %}
using System;
using System.Collections;
using System.Collections.ObjectModel;
using System.Collections.Specialized;
using System.Drawing;
using System.Linq;
using System.Windows.Forms;
using Syncfusion.WinForms.AIAssistView;
{% endhighlight %}

{% endtabs %}

N> The names `ai`, `store` and `settings` in the examples are placeholders for your own AI service, storage and settings. They are not part of the control.

## Key capabilities

- **Conversation list**: Shows saved conversations, newest first, with pinned conversations at the top.
- **Conversation actions**: Open, rename, pin, unpin and delete a conversation, from the pane or from code.
- **Groups**: Organize conversations into single-level groups.
- **New chat**: Start a chat from the empty view. The control creates the conversation when the first message is added.
- **Resizable pane**: Drag, collapse or expand the pane, and set its width, header text and icon.
- **One event for all changes**: [ConversationActionInvoked](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ConversationActionInvoked) reports every conversation and group change, and `Deleting` can be canceled.

## Enabling Conversation History

The following example is a minimal setup. It shows the pane, adds two saved conversations, answers prompts from your own service.

{% tabs %}

{% highlight c# %}
public partial class MainForm : Form
{
    private readonly SfAIAssistView assist = new SfAIAssistView { Dock = DockStyle.Fill };
    private readonly Author bot = new Author { Name = "Assistant" };

    public MainForm()
    {
        InitializeComponent();
        Controls.Add(assist);

        assist.User = new Author { Name = "You" };
        assist.ConversationHeaderText = "Chat History";        // empty hides the header title
        assist.NavigationHeaderIcon = null;                     // null draws the default sparkle; or set any Image
        assist.Placeholder = "Ask me anything...";
        assist.ShowNavigationView = true;                       // turns the feature on

        LoadSavedConversations();
        assist.PromptRequest += OnPromptRequest;                // subscribe once
        assist.ConversationActionInvoked += OnConversationAction;
        ShowStarters();
    }

    private void LoadSavedConversations()
    {
        DateTime now = DateTime.Now;
        string[] topics = { "Listening skills", "What is MAUI?" };
        string[] answers =
        {
            "Common types of listening are active listening and passive listening.",
            "MAUI stands for .NET Multi-platform App UI."
        };

        for (int i = 0; i < topics.Length; i++)
        {
            DateTime when = now.AddDays(-i);
            assist.Conversations.Add(new AssistConversationItem
            {
                Title = topics[i],
                DateTime = when,
                AssistItems = new ObservableCollection<object>
                {
                    new TextMessage { Text = topics[i],  Author = assist.User, DateTime = when },
                    new TextMessage { Text = answers[i], Author = bot,         DateTime = when }
                }
            });
        }
    }

    private async void OnPromptRequest(object sender, PromptRequestEventArgs e)
    {
        e.Handled = true;                  // you add the user message yourself
        IList list = e.Messages;           // the list on screen now; keep it for the reply
        list.Add(e.Message);

        string answer = await GetReplyAsync(e.Message.Text);    // your own AI call
        list.Add(new TextMessage { Text = answer, Author = bot, DateTime = DateTime.Now, Type = MessageType.Bot });
    }

    private System.Threading.Tasks.Task<string> GetReplyAsync(string prompt)
        => System.Threading.Tasks.Task.FromResult("You said: " + prompt);    // replace with your service

    private void OnConversationAction(object sender, ConversationActionInvokedEventArgs e)
    {
         switch (e.Action)
        {
            case ConversationActionType.Deleting:
                if (MessageBox.Show("Delete \"" + e.Conversation.Title + "\"?", "Delete conversation",
                                    MessageBoxButtons.YesNo) != DialogResult.Yes)
                    e.Cancel = true;      // nothing is deleted
                break;
        }
    }
}
{% endhighlight %}

{% endtabs %}

Notes on the example:

- [ShowNavigationView](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ShowNavigationView) can be set before or after the conversations are added.
- The control creates a conversation when the first message of a new chat is added. Its title is the first user prompt, shortened to 60 characters at a word boundary. A title that you set yourself is never overwritten.

## Conversation History Concepts

| Term | Meaning |
| --- | --- |
| Conversation | An [AssistConversationItem](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.AssistConversationItem.html) with [Id](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.AssistConversationItem.html#Syncfusion_WinForms_AIAssistView_AssistConversationItem_Id), [Title](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.AssistConversationItem.html#Syncfusion_WinForms_AIAssistView_AssistConversationItem_Title), [DateTime](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.AssistConversationItem.html#Syncfusion_WinForms_AIAssistView_AssistConversationItem_DateTime), [IsPinned](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.AssistConversationItem.html#Syncfusion_WinForms_AIAssistView_AssistConversationItem_IsPinned), [GroupId](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.AssistConversationItem.html#Syncfusion_WinForms_AIAssistView_AssistConversationItem_GroupId) and its own [AssistItems](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.AssistConversationItem.html#Syncfusion_WinForms_AIAssistView_AssistConversationItem_AssistItems) list. |
| Messages | [assist.Messages](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_Messages) is the list on screen. It is the open conversation's own `AssistItems` list, not a copy. |
| Group | An [AssistConversationGroup](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.AssistConversationGroup.html) that holds conversations. Groups have one level and do not nest. |
| Empty view | What the chat shows when no conversation is open ([SelectedConversation](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_SelectedConversation) is `null`). |
| Pane states | Expanded (wider than 180 px), Compact (49 to 180 px) and Collapsed (48 px). |

### Message List per Conversation

Each conversation owns its message list. Opening a conversation points [assist.Messages](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_Messages) at that list. Nothing is copied or added again, so the control raises no per-message change notification when the user switches conversations.

This has the following effects on your code:

- `assist.Messages` changes whenever the user opens another conversation or starts a new chat. Read it when you need it. Do not keep it in a field.
- A `CollectionChanged` handler on a list that you created earlier fires only while that list is on screen. Use [assist.MessagesChanged](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_MessagesChanged) to follow whichever list is open. See [Events](https://help.syncfusion.com/windowsforms/ai-assistview/events#conversation-history-events).
- A new chat reuses the list that you first assigned to `Messages`, as long as no conversation owns it yet. After that, the control creates a new list. If `Messages` is not an `ObservableCollection<object>`, the control copies it and keeps the copy in step.

### Navigation Drawer Animation

The following properties affect the composer and the pane. They work with or without the pane.

{% tabs %}

{% highlight c# %}

// Pane: open and close without animation (default: Animated).
assist.NavigationDrawerAnimationMode = NavigationDrawerAnimationMode.Immediate;
{% endhighlight %}

{% endtabs %}

The pane stays off until you set [ShowNavigationView](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ShowNavigationView) to `true`. The [NavigationDrawerAnimationMode](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_NavigationDrawerAnimationMode) property takes a value of the [NavigationDrawerAnimationMode](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.NavigationDrawerAnimationMode.html) enum.

## Managing Conversations

### Creating, Opening, Pinning and Deleting Conversations

{% tabs %}

{% highlight c# %}
// Create a conversation with its messages and add it. It appears in the pane immediately.
var item = new AssistConversationItem { Title = "Trip planning", DateTime = DateTime.Now };
item.AssistItems.Add(new TextMessage { Text = "Plan a trip to Rome", Author = assist.User, DateTime = DateTime.Now });
assist.Conversations.Add(item);

assist.LoadConversation(item);                  // open it (same as assist.SelectedConversation = item)
assist.PinConversation(item, true);             // pinned conversations are listed first
item.Title = "Rome trip";                       // a title you set is never replaced by the automatic title
bool deleted = assist.DeleteConversation(item); // false when a handler canceled the Deleting action
assist.NewChat();                               // shows the empty view; the conversation is created on the first message
AssistConversationItem saved = assist.SaveCurrentConversation("Optional title");
{% endhighlight %}

{% endtabs %}

- [LoadConversation](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_LoadConversation_Syncfusion_WinForms_AIAssistView_AssistConversationItem_) throws `ArgumentNullException` for `null`. It adds the conversation to [Conversations](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_Conversations) if it is missing. Setting [SelectedConversation](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_SelectedConversation) to `null` shows the empty view.
- [NewChat()](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_NewChat) does not create an empty conversation. The control creates one when the first message is added.
- Add or remove items in `assist.Conversations` at any time. The pane follows the changes.
- Assign `assist.Conversations = new ObservableCollection<AssistConversationItem>(...)` to replace the whole collection.
- Pinned conversations are listed first, then the rest by `DateTime`, newest first. A conversation moves to the top of its section when a message is added.

### Canceling a Conversation Delete

All conversation and group changes raise one event, [ConversationActionInvoked](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ConversationActionInvoked). Check [e.Action](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.ConversationActionInvokedEventArgs.html#Syncfusion_WinForms_AIAssistView_ConversationActionInvokedEventArgs_Action) to see what happened. For [Deleting](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.ConversationActionType.html#Syncfusion_WinForms_AIAssistView_ConversationActionType_Deleting), set `e.Cancel` to `true` to stop the delete.

{% tabs %}

{% highlight c# %}
assist.ConversationActionInvoked += (s, e) =>
{
    switch (e.Action)
    {
        case ConversationActionType.Deleting:
            if (MessageBox.Show($"Delete \"{e.Conversation.Title}\"?", "Delete",
                                MessageBoxButtons.YesNo) != DialogResult.Yes)
                e.Cancel = true;                        // nothing is deleted
            break;

        case ConversationActionType.Deleted:
            store.Delete(e.Conversation.Id);
            break;
    }
};
{% endhighlight %}

{% endtabs %}

Deleting the open conversation clears the chat and shows the empty view. `SelectedConversation` becomes `null`.

### Hiding Conversation Actions

Use [AllowConversationRename](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_AllowConversationRename), [AllowConversationDelete](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_AllowConversationDelete) and [AllowConversationPin](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_AllowConversationPin) to hide actions in the pane.

{% tabs %}

{% highlight c# %}
assist.AllowConversationRename = false;   // hides Rename and F2
assist.AllowConversationDelete = false;   // hides Delete and the Delete key
assist.AllowConversationPin    = false;   // hides Pin and Unpin
{% endhighlight %}

{% endtabs %}

### Saving Conversation Changes

{% tabs %}

{% highlight c# %}
assist.ConversationActionInvoked += (s, e) =>
{
    switch (e.Action)
    {
        case ConversationActionType.Renamed:    store.SaveTitle(e.Conversation.Id, e.NewValue); break;
        case ConversationActionType.PinChanged: store.SavePinned(e.Conversation.Id, e.Conversation.IsPinned); break;
        case ConversationActionType.Selected:   store.MarkOpened(e.Conversation.Id); break;
    }
};

assist.MessagesChanged += (s, e) =>
{
    var open = assist.SelectedConversation;
    if (open != null) store.SaveMessages(open.Id, open.AssistItems);    // debounce this in a real application
};
{% endhighlight %}

{% endtabs %}

The control raises [Selected](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.ConversationActionType.html#Syncfusion_WinForms_AIAssistView_ConversationActionType_Selected) after the messages are shown. It does so for a click, for `LoadConversation`, and when the control creates a conversation from the first message of a new chat.

### Setting the Placeholder Hint

{% tabs %}

{% highlight c# %}
assist.Placeholder = "Ask me anything...";    // gray hint in the empty input box; shared by all chats
{% endhighlight %}

{% endtabs %}

[Placeholder](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_Placeholder) is a hint in the input box, not a message. To show a starter message in every chat, add a [TextMessage](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.TextMessage.html) as the first item of each conversation's `AssistItems`.

## Replying from an AI Service

There are two ways to answer a prompt. Use one of them, not both, or every prompt is answered twice.

### Replying with the PromptRequest Event

The [PromptRequest](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_PromptRequest) event passes a [PromptRequestEventArgs](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.PromptRequestEventArgs.html).

{% tabs %}

{% highlight c# %}
assist.PromptRequest += async (s, e) =>
{
    e.Handled = true;
    IList list = e.Messages;           // the list on screen when the prompt was sent
    list.Add(e.Message);

    string answer = await ai.AskAsync(e.Message.Text);       // .Text, not ToString()
    list.Add(new TextMessage { Text = answer, Author = bot, DateTime = DateTime.Now, Type = MessageType.Bot });
};
{% endhighlight %}

{% endtabs %}

- [e.Message](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.PromptRequestEventArgs.html#Syncfusion_WinForms_AIAssistView_PromptRequestEventArgs_Message) is one `TextMessage`. [e.Messages](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.PromptRequestEventArgs.html#Syncfusion_WinForms_AIAssistView_PromptRequestEventArgs_Messages) (with an "s") is the list. Mixing them up gives the error "cannot convert TextMessage to IList".
- Capture `list` before the `await`. A slow reply then lands in the conversation that asked, even if the user opened another conversation in the meantime.
- [e.Conversation](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.PromptRequestEventArgs.html#Syncfusion_WinForms_AIAssistView_PromptRequestEventArgs_Conversation) is the conversation that the prompt belongs to, or `null` for the first prompt of a new chat.
- With [e.Handled](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.PromptRequestEventArgs.html#Syncfusion_WinForms_AIAssistView_PromptRequestEventArgs_Handled) set to `false`, the control adds the user message for you, and you add only the reply.
- Subscribe once. A handler subscribed inside a method that runs on every conversation switch runs several times per prompt. Use a named method and `-=` before `+=` if you cannot avoid that.

### Replying with the MessagesChanged Event

Use this if your existing code reacts to `CollectionChanged` of your own list. [MessagesChanged](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_MessagesChanged) has the same signature, so the same handler works, but it follows whichever list is open.

{% tabs %}

{% highlight c# %}
assist.MessagesChanged += async (s, e) =>
{
    if (e.Action != NotifyCollectionChangedAction.Add) return;
    var list = (IList)assist.Messages;                         // capture before the await
    var last = e.NewItems[0] as TextMessage;
    if (last == null || last.Author != assist.User) return;    // answer user messages only, never the bot's own

    string answer = await ai.AskAsync(last.Text);
    list.Add(new TextMessage { Text = answer, Author = bot, DateTime = DateTime.Now, Type = MessageType.Bot });
};
{% endhighlight %}

{% endtabs %}

`MessagesChanged` is not raised when a conversation is only opened.

## Conversation Groups

Groups organize conversations in the pane. Create them from code or let users create them from the conversation menu. A group is an [AssistConversationGroup](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.AssistConversationGroup.html), and the control keeps them in [ConversationGroups](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ConversationGroups).

{% tabs %}

{% highlight c# %}
AssistConversationGroup work = assist.CreateConversationGroup("Work");    // ArgumentNullException for an empty name
assist.MoveConversationToGroup(item, work);
assist.RenameConversationGroup(work, "Projects");
assist.MoveConversationOutOfGroup(item);
assist.DeleteConversationGroup(work);          // its conversations become ungrouped

// Create a group up front and assign conversations by id:
var archive = new AssistConversationGroup { Name = "Archive", DisplayOrder = 5 };
assist.ConversationGroups.Add(archive);
item.GroupId = archive.Id;
{% endhighlight %}

{% endtabs %}

The group methods are [CreateConversationGroup](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_CreateConversationGroup_System_String_), [MoveConversationToGroup](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_MoveConversationToGroup_Syncfusion_WinForms_AIAssistView_AssistConversationItem_Syncfusion_WinForms_AIAssistView_AssistConversationGroup_), [RenameConversationGroup](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_RenameConversationGroup_Syncfusion_WinForms_AIAssistView_AssistConversationGroup_System_String_), [MoveConversationOutOfGroup](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_MoveConversationOutOfGroup_Syncfusion_WinForms_AIAssistView_AssistConversationItem_) and [DeleteConversationGroup](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_DeleteConversationGroup_Syncfusion_WinForms_AIAssistView_AssistConversationGroup_).

Use [ConversationActionInvoked](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ConversationActionInvoked) to save group changes:

{% tabs %}

{% highlight c# %}
assist.ConversationActionInvoked += (s, e) =>
{
    switch (e.Action)
    {
        case ConversationActionType.GroupCreated: store.SaveGroup(e.Group.Id, e.Group.Name); break;
        case ConversationActionType.GroupRenamed: store.RenameGroup(e.Group.Id, e.NewValue); break;    // e.OldValue is the old name
        case ConversationActionType.GroupDeleted: store.DeleteGroup(e.Group.Id); break;
        case ConversationActionType.MovedToGroup: store.SetGroup(e.Conversation.Id, e.Group?.Id); break;    // e.OldGroup is the previous group
    }
};
{% endhighlight %}

{% endtabs %}

- Users can create groups from the conversation menu (Move to group, then Create new group), rename a group in place, change its order with Move up and Move down, and expand or collapse it.
- Groups are listed before the ungrouped "Chats" section, ordered by [DisplayOrder](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.AssistConversationGroup.html#Syncfusion_WinForms_AIAssistView_AssistConversationGroup_DisplayOrder). A group header shows the number of conversations in the group.
- [IsExpanded](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.AssistConversationGroup.html#Syncfusion_WinForms_AIAssistView_AssistConversationGroup_IsExpanded) on the group is its expanded state. Save and restore it with the group.
- A conversation whose [GroupId](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.AssistConversationItem.html#Syncfusion_WinForms_AIAssistView_AssistConversationItem_GroupId) names a group that does not exist is shown as ungrouped.

## Customizing the Navigation Pane

{% tabs %}

{% highlight c# %}
assist.ShowNavigationView = true;
assist.NavigationPaneWidth = 300;                  // 48 to 500, 96-DPI pixels, default 260
assist.IsNavigationPaneCollapsed = false;
assist.NavigationPaneSplitterWidth = 6;            // 1 to 24, default 6
assist.NavigationPaneAnimationDuration = 200;      // milliseconds, 0 turns the animation off
assist.ReadingTrackMaxWidth = 900;                 // 320 to 4000, default 900
assist.ConversationHeaderText = "Chat History";
assist.NavigationHeaderIcon = Image.FromFile(@"Asset\AI_Assist.png");    // you own the image; null draws the default sparkle

assist.IsNavigationPaneCollapsed = true;           // collapse; false expands
{% endhighlight %}

{% endtabs %}

The pane is configured with [ShowNavigationView](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ShowNavigationView), [NavigationPaneWidth](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_NavigationPaneWidth), [IsNavigationPaneCollapsed](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_IsNavigationPaneCollapsed), [NavigationPaneSplitterWidth](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_NavigationPaneSplitterWidth), [NavigationPaneAnimationDuration](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_NavigationPaneAnimationDuration), [ReadingTrackMaxWidth](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ReadingTrackMaxWidth), [ConversationHeaderText](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_ConversationHeaderText) and [NavigationHeaderIcon](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_NavigationHeaderIcon).

### Navigation Pane States

| State | Width | What shows |
| --- | --- | --- |
| Expanded | Above 180 px | Header, labeled actions and the full list. |
| Compact | 49 to 180 px | Icon-only actions and truncated titles. |
| Collapsed | 48 px | The hamburger and two icon buttons only. |

Collapsing remembers the previous width and restores it on expand. The user can drag the splitter or use the keyboard on it: Left and Right move it 16 px, Ctrl+Left and Ctrl+Right move it 50 px, Home and End jump to the smallest and largest width, Enter or Space collapses and expands the pane, and Esc undoes a drag. The splitter does not let the chat area become narrower than its narrow-viewport size.

The control raises no event when the pane resizes or toggles. Read the properties when you save your settings:

{% tabs %}

{% highlight c# %}
settings.PaneWidth = assist.NavigationPaneWidth;
settings.PaneCollapsed = assist.IsNavigationPaneCollapsed;
{% endhighlight %}

{% endtabs %}

## Saving and Restoring Pane State

The control does not save its own state. Keep the pane settings and the open conversation in your application, using public properties such as [NavigationPaneWidth](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_NavigationPaneWidth), [IsNavigationPaneCollapsed](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_IsNavigationPaneCollapsed) and [SelectedConversation](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_SelectedConversation).

{% tabs %}

{% highlight c# %}
// On close:
settings.PaneWidth = assist.NavigationPaneWidth;
settings.PaneCollapsed = assist.IsNavigationPaneCollapsed;
settings.OpenConversationId = assist.SelectedConversation?.Id;

// On start, after the conversations are loaded:
assist.NavigationPaneWidth = settings.PaneWidth;
assist.IsNavigationPaneCollapsed = settings.PaneCollapsed;
var open = assist.Conversations.FirstOrDefault(c => c.Id == settings.OpenConversationId);
if (open != null)
    assist.LoadConversation(open);
{% endhighlight %}

{% endtabs %}

- Setting `SelectedConversation` or calling [LoadConversation](https://help.syncfusion.com/cr/windowsforms/Syncfusion.WinForms.AIAssistView.SfAIAssistView.html#Syncfusion_WinForms_AIAssistView_SfAIAssistView_LoadConversation_Syncfusion_WinForms_AIAssistView_AssistConversationItem_) raises `ConversationActionInvoked` with `Selected`.
- If the saved conversation id no longer exists, `FirstOrDefault` returns `null` and nothing is opened.
- Group `IsExpanded` and conversation `GroupId` are part of your own data. Save them with your conversations.