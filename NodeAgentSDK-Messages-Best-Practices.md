This guide summarizes the different ways your bot can receive message notifications and provides examples of some best practice guidelines to ensure that messages are not missed.

# Notification Types

There are two types of notifications that bots will receive from UMS:

1. Message notifications "ms.MessagingEventNotification", which are sent anytime a new publishEvent request completes successfully. These require that the bot has joined the conversation as a participant, either by accepting a ring, or by requesting to join through a updateConverationField request. Once added as a participant, the bot will get any messages published to the conversation in the future, until it is removed as a participant.

    To get previous messages the bot can use the [subscribeMessagingEvents](https://github.com/LivePersonInc/node-agent-sdk#subscribemessagingevents)
request, which performs a one time query of all messages that currently exist in the conversation and emits them as "ms.MessagingEventNotification" events.

2. Conversation state updates "cqm.ExConversationChangeNotification", which are sent anytime a conversation's state changes, including when a new message is sent. These require that the bot creates a subscription as described [here](https://github.com/LivePersonInc/node-agent-sdk#subscribeexconversations).

    If a conversation has already had a message notification, the conversation state will contain the most recent message in the attribute "lastContentEventNotification".

# Examples

To ensure that your bot receives all message event notifications we recommend using one of the methods below. The following examples assume that you have connected and to receive conversation change notifications.

## Method 1: Joining the conversation as a participant

The simplest way to get messages on a conversation is to join it as a participant, this will ensure your bot will receive all future messages on the conversation. However, sometimes the bot needs to know about all previously received messages. As mentioned above, these can be gotten by executing a subscribeMessagingEvents request, after which the messages will arrive via the
‘ms.MessagingEventNotification’ event.

To avoid race conditions, it is recommended that the bot should wait until receiving a cqm.ExConversationChangeNotification with a lastContentEventNotification.

#### Example 1 - querying the available messages and joining the conversation
```javascript
const conversations = {};
// connect agent
agentConnection = new Agent(config);

// Listen for conversation notification events
agentConnection.on('cqm.ExConversationChangeNotification', onConversationChangeNotification.bind(this));

// Listen for messaging events
agentConnection.on('ms.MessagingEventNotification', onMsNotification.bind(this));

function onMsNotification(body) {
    // implement logic for handling message event notifications
}

function onConversationChangeNotification(body) {
    for (let i = 0; i < body.changes.length; i++) {
        const change = body.changes[i];
        const conversationId = change.result.convId;

        // determine if the conversation already has a content event that has already processed
        const hasMessage = Boolean(change.result.lastContentEventNotification);
        
        // create an object to track the conversation (if it doesn't already exist)
        if (!conversations.hasOwnProperty(conversationId)) {
            conversations[conversationId] = {
                subscribedMs: false,
                botJoined: false
            }
        }

        // get the conversation state object
        const conversation = conversations[conversationId];

        // Join the conversation if we haven't joined previously
        if (!conversation.botJoined) {
            conversation.botJoined = true;
            agentConnection.updateConversationField({
                'conversationId': conversationId,
                'conversationField': [{
                    'field': 'ParticipantsChange',
                    'type': 'ADD',
                    'role': 'MANAGER'
                }]
            }, (e, resp) => {
                if (e) { console.error(e) }
                console.log(resp)
            });

            // If the lastContentEventNotification sequence is greater than zero that means that at 
            // least one message has been sent before we joined the conversation 
            // and we need to call subscribeMessagingEvents to get the prior notifications.
            if (
                hasMessage &&
                !conversation.subscribedMs &&
                change.result.lastContentEventNotification.sequence > 0) {
                agentConnection.subscribeMessagingEvents({dialogId: conversationId}, (e) => {
                    if (e) {
                        console.error(e);
                    }
                });
                conversation.subscribedMs = true;
            }
        }
    }
}
```


## Method 2: Messages Without Joining the Conversation

The [cqm.ExConversationChangeNotification](https://github.com/LivePersonInc/node-agent-sdk#cqmexconversationchangenotification)
has a lastContentEventNotification attribute that contains the last content event (if one exists) and in example #1 it was shown how it can be used to verify that there is at least one messaging event available.

In this method, the bot is not required to join a conversation as a participant, as all messages are received through conversation notifications and through calling subscribeMessagingEvents to get older messages. This is useful in situations where the bot does not need to perform other actions on the conversation.

As we
will see in an example below, this attribute can be used in conjunction with [subscribeMessagingEvents](https://github.com/LivePersonInc/node-agent-sdk#subscribemessagingevents)
to avoid missing message notifications.

#### Example 2 - waiting to query available messages until there is at least one available
```javascript
const conversations = {};
// connect agent
agentConnection = new Agent(config);

// Listen for conversation notification events
agentConnection.on('cqm.ExConversationChangeNotification', onConversationChangeNotification.bind(this));

// Listen for messaging events
agentConnection.on('ms.MessagingEventNotification', onMsNotification.bind(this));

function onConversationChangeNotification(body) {
    for (let i = 0; i < body.changes.length; i++) {
        const change = body.changes[i];
        const conversationId = change.result.convId;
        const lastContentEventNotification = change.result.lastContentEventNotification;
        const hasMessage = Boolean(lastContentEventNotification);
        if (!conversations.hasOwnProperty(conversationId)) {
            conversations[conversationId] = {
                seenMessageSequences: [],
                queryMessagesCalled: false
            }
        }
        const conversation = conversations[conversationId];

        // determine the last message sequence that was processed
        const maxProcessedMessageSequence = conversation.seenMessageSequences.length - 1;

        // If there are no messages at the moment, no need to do anything.
        if (hasMessage) {
            // If we have missed any notifications (lastContentEvent sequence is greater than the
            // last seen message sequence by more than 1), we need to query messages to process
            // the missing ones.

            if (lastContentEventNotification.sequence - maxProcessedMessageSequence > 1
                && !conversation.queryMessagesCalled) {

                conversation.queryMessagesCalled = true; // make sure we don't query twice

                // We've missed one.  Query for all messages.
                // results to this this request will return through 'ms.MessagingEventNotification' event
                agentConnection.subscribeMessagingEvents({dialogId: conversationId}, (e) => {
                    if (e) {
                        console.error(e);
                    }
                });
            }

            else if (lastContentEventNotification.sequence > maxProcessedMessageSequence) {
                // This is simply the next message.  Process it.
                processSingleMessage(lastContentEventNotification, conversation);
            } 
        }
    }
}

/*
    Process a single message.  This can come from the last content event or,
    if some messages were missed, from subscribeMessagingEvents.
 */
function processSingleMessage(messageBody, conversation) {
    // Don't process the message if we've already handled it. 
    if (!conversation.seenMessageSequences[messageBody.sequence]) {
        conversation.seenMessageSequences[messageBody.sequence] = true;

        // process the message
        console.log(`Handling message ${messageBody.sequence} on conversation ${messageBody.conversationId}`);
        // --- INSERT CUSTOM BOT CODE TO HANDLE MESSAGES HERE ---
    }
}

/*
     subscribeMessaging events causes this method to trigger.  The message
     can contain 1 to many message notifications.  
 */
function onMsNotification(body) {
    const conversationId = body.dialogId;
    const conversation = conversations[conversationId];
    for (let i = 0; i < body.changes.length; i++) {
        processSingleMessage(body.changes[i], conversation);
    }
}
```




