With the new update v2.3.2 we can now schedule a message for later time.
## Schedule Messaging

Now that we have our instant messaging app logged in and the user has at least one cashew account associated with it, we are now implementing schedule messaging option. This also works as same as instant message but this takes time parameter from user and delivers the message that particular time in the future. the next step is to start the message queues. All Cashew messages are delivered via AMQP message queues, messages cannot be sent or received until the message queues are started. To start the message queue, call start() passing in the user and account objects:

```
new MessagingManager().start(context, cnUser, account, new StartMessageQueuesCallback() {...}
```

Now that the message queues are started, the next step is to create a conversation. All cashew messages occur in the context of a conversation. The conversation happens with a specific recipient, so we pass in a recipient object to the createConversation() call:

```
new MessagingManager().createConversation(context, contact, new CreateConversationCallback() {...}
```

If a conversation has already been started thats ok, the function will just immediately return if a conversation is already created. After creating the conversation the last step is to send the message to the recipient. Before we can send a message we need to setup event handlers so we can tell if the schedule message was sent successfully or not:

```
@Override
public void onSchduleMessageSuccess(CNMessage message){
	//Handle message sent successfully
}

@Override
public void onScheduleMessageError(CNMessage message, CNError error){
	//Handle message error
}
```

With the handlers in place, we can now send a message. Here we are passing in the conversation object, the message text, and any options we want to apply (read acknowledgement, expiry, priority, schedule time). This takes place in the context of the event handler for creating a conversation:

```
@Override
public void onCreateConversationSuccess(CNConversation conversation){     
  new MessagingManager().scheduleMessage(context,
		conversation,
		message,
                scheduleTime,
		fileUri,
		controlOptions,
		expirationOptions,
		sendMessageCallback(),
		msgType);

}
```

Note that we do not need to specify the recipient here. That information is already contained in the conversation object we created earlier and passed in as an argument to scheduleMessage().

Below call will provide the unread count for each conversation

```
CNConversation conversation = getItem(position);
conversation.getUnreadCount()
```
