## Messaging

Now that we have our user created and logged in and the user has at least one cashew account associated with it, the next step is to start the message queues. All Cashew messages are delivered via AMQP message queues, messages cannot be sent or received until the message queues are started. To start the message queue, call start() passing in the user and account objects:

```
new MessagingManager().start(context, cnUser, account, new StartMessageQueuesCallback() {...}
```

Now that the message queues are started, the next step is to create a conversation. All cashew messages occur in the context of a conversation. The conversation happens with a specific recipient, so we pass in a recipient object to the createConversation() call:

```
new MessagingManager().createConversation(context, contact, new CreateConversationCallback() {...}
```

If a conversation has already been started thats ok, the function will just immediately return if a conversation is already created. After creating the conversation the last step is to send the message to the recipient. Before we can send a message we need to setup event handlers so we can tell if the message was sent successfully or not:

```
@Override
public void onSendMessageSuccess(CNMessage message){
	//Handle message sent successfully
}

@Override
public void onSendMessageError(CNMessage message, CNError error){
	//Handle message error
}
```

With the handlers in place, we can now send a message. Here we are passing in the conversation object, the message text, and any options we want to apply (priority, expiry, forward & backup restricted, read acknowledgement, schedule, etc.). This takes place in the context of the event handler for creating a conversation:

```
@Override
public void onCreateConversationSuccess(CNConversation conversation){     
  new MessagingManager().sendMessage(context,
		conversation,
		message,
		fileUri,
		controlOptions,
		expirationOptions,
		sendMessageCallback(),
		msgType);

}
```

Note that we do not need to specify the recipient here. That information is already contained in the conversation object we created earlier and passed in as an argument to sendMessage().

Below call will provide the unread count for each conversation

```
CNConversation conversation = getItem(position);
conversation.getUnreadCount()
```

## Setting Priority Indicator to a message

Priority level can be set to a message by choosing from the given options(Low, Medium, High, and Highest).

## Setting Expiration Time to a message

An expiration time in minutes can be set to a message. The message will be deleted from the receiver's conversation after expiration time ends. For example, if expiry time is set to 5 mins, then the message will be deleted from the receiver's conversation after 5 mins from the time receiver receives the message.

## Setting Forward & Backup Restriction to a message

A message can be restricted without forwarding further by the receiver by setting Forward Restriction to the message.  

