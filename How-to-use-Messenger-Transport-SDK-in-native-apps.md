The following sections document the various features of Messenger Transport and how to use them in native iOS and Android applications.

# Getting started with Messenger Transport Mobile SDK

## Installation

To import and install the Messenger Transport SDK in an app, follow the instructions below for the appropriate platform.

### Install Messenger Transport SDK on Android

Messenger Transport supports versions of Android 21 and up.

Add the following dependency to the `dependencies` section of your app's `build.gradle` file.
```
implementation 'cloud.genesys:messenger-transport-mobile-sdk:<version>' 
```

### Install Messenger Transport SDK on iOS

Messenger Transport SDK supports versions of iOS 11.0 and up.

#### Installation with CocoaPods

To install the Messenger Transport SDK in your app with CocoaPods, follow this guidance.

In your `Podfile`, configure your target to include the `GenesysCloudMessengerTransport` pod  dependency and specify the use of frameworks instead of static libraries.

```
target 'TargetNameInYourXcodeProject' do
  use_frameworks!
  pod 'GenesysCloudMessengerTransport'
end
```

In a Terminal window, navigate to the project directory with your Podfile and Xcode project and run the CocoaPods install command:

```
$ pod install
```

CocoaPods will download and install the MessengerTransport pod and any necessary dependencies.

The `MessengerTransport` module may now be imported and used in your project.

# Connect and configure a Web Messaging session

## Introduction:

Messenger Transport provides APIs that allow native apps to initiate a secure session with the Web Messaging service over a WebSocket. Every new session will be configured with a unique token generated and stored internally by Messenger Transport, so that any previous session can be restored. If the previous session has expired, Messenger Transport will take care of establishing a new one upon invocation of the `MessagingClient.configureSession()` method.

### Initiating a new Web Messaging session

The basic steps for initiating a session are as follows:

1. Instantiate `MessagingClient`.
1. Subscribe to `MessagingClient.stateListener` to start observing changes in `MessagingClient` states.
1. Call `MessagingClient.connect()`. This will transition `MessagingClient` into: `State.Connecting`.
1. As soon as the a connection is established with the Web Messaging service `MessageClient` state will be updated to: `State.Connected`.
1. Call `MessagingClient.configure()`. This will execute a `ConfigureSession` request, using an internally generated token and the `deploymentId` from your Web Messaging deployment dashboard.
1. Once the `stateListener` receives the `State.Configured` a connection with an Agent has been established. 

    NOTE:  `connect()` and `configure()` might throw an `IllegalStateException` when calling these functions while `MessagingClient` is in inappropriate state. See Messaging Client States to learn more about it.

#### Android

Here is an Android example of establishing new session. 

```
// Instantiate MessagingClient
val client = MobileMessenger.createMessagingClient(context, configuration).also {
            it.stateListener =  { state -> // Subscribe to socket states listener.
                when(state) {
                   State.Connecting -> // Establishing a secure connection via WebSocket.
                   State.Connected -> {
                        try {
                            it.configureSession() // WebSocket is open. Instruct MessagingClient to configure a session.
                        } catch(t: Throwable) {
                            // Handle IllegalStateException here.
                        }
                   is State.Configured -> // Session was configured.
               }
            }
        }
try {
    client.connect() // Instruct MessagingClient to connect to a WebSocket.
} catch(t: Throwable) {
    // Handle IllegalStateException here.
}
```

#### iOS

Here is an iOS example of establishing new session with a positive outcome. 

```
// Instantiate MessagingClient
let client = MobileMessenger.shared.createMessagingClient(configuration: config)
client.stateListener = { state in // Subscribe to socket states listener.
    switch state {
        case _ as MessagingClientState.Connecting: // Establishing a secure connection via WebSocket.
        case _ as MessagingClientState.Connected:
                do {
                    try client.configureSession() // WebSocket is open. Instruct MessagingClient to configure a session.
                } catch {
                    // Handle IllegalStateException here.
                }           
        case let configured as MessagingClientState.Configured:  // Session was configured.
    }
do {
    try client2.connect()
} catch {
    // Handle IllegalStateException here.
}
```

## The MessagingClient object

MessagingClient is is the primary interface into Messenger Transport. It exposes the public API used to interact with the Web Messaging service. It requires a configuration to be passed in which has the following structure. Note, that list of all available domains can be found here: https://developer.genesys.cloud/platform/api/ 

```
data class Configuration(
    val deploymentId: String, // deploymentId the ID of the deployment containing configuration and routing information.
    private val domain: String, // the regional base domain address for a Genesys Cloud Web Messaging service. For example, "mypurecloud.com".
    val tokenStoreKey: String, // the key to access local storage. For example: "com.genesys.cloud.messenger"
    val logging: Boolean = false // indicates if logging should be enabled.
)
```

### Android sample

```
val client = MobileMessenger.createMessagingClient(context, configuration).also {
    it.stateListener = {
        // Handle state change events here.
    }
    it.messageListener = {
        // Handle message events here.
    }
}
```

### iOS samples

#### Swift
```
let client = MobileMessenger.shared.createMessagingClient(configuration: config)
client.stateListener = { [weak self] state in
    // Handle state change events here.
}
client.messageListener = { [weak self] event in
    // Handle message events here.
}
```

#### Objective-C

```
id<GCMMessagingClient> client = [[GCMMobileMessenger mobileMessenger] createMessagingClientConfiguration: configuration];
client.stateListener = ^(GCMMessagingClientState * _Nonnull state) {
    // Handle state change events here.
};
client.messageListener = ^(GCMMessageEvent * _Nonnull event) {
    // Handle message events here.
};
```

## Fetching the centralized configuration

The purpose of Centralized Configurations is to allow business admins to easily change the Mobile Messenger branding and behavior without having to re-deploy their mobile app. These configurations are managed in the Admin panel and Messenger Transport exposes an API to fetch them. 

NOTE: When configurations within the Admin Panel are changed it might take a few minutes to see the update on the Messenger Transport side. 

### Prerequisites

* Centralized Configuration are configured for particular deploymentId in Admin panel.
* Messenger Transport Configuration object contains matching DEPLOYMENT_DOMAIN and DEPLOYMENT_ID

### Schema of the config.json object

```
{
  "id": "SOME_ID",
  "version": "3",
  "languages": [
    "en-us"
  ],
  "defaultLanguage": "en-us",
  "apiEndpoint": "API_ENDPOINT",
  "messenger": {
    "enabled": true,
    "apps": {
      "conversations": {
        "messagingEndpoint": "MESSAGING_ENDPOINT"
      }
    },
    "styles": {
      "primaryColor": "#ff0000"
    },
    "launcherButton": {
      "visibility": "On"
    },
    "fileUpload": {
      "modes": [
        {
          "fileTypes": [
            "image/png",
            "image/jpeg",
            "image/gif"
          ],
          "maxFileSizeKB": 10000
        }
      ]
    }
  },
  "journeyEvents": {
    "enabled": true
  },
  "status": "Active"
}
```

### Fetch the current deployment configuration object 

This function will execute an asynchronous network request using `DEPLOYMENT_DOMAIN` and `DEPLOYMENT_ID` provided during `MessagingClient` instantiation. It will return a `DeploymentConfig` object containing information previously set up in Admin panel. Exceptions that occur (e.g. `ResponseException`, `SerializationException`, `IOException`, etc) will be forwarded.

```
/**
 *  Fetch deployment configuration based on deployment id.
 *
 *  @throws Exception
 */
@Throws(Exception::class)
suspend fun fetchDeploymentConfig(): DeploymentConfig
```

#### Android sample

```
// Asynchronously fetch DeploymentConfig data object.
try {
    val deploymentConfig = MobileMessenger.fetchDeploymentConfig(domain, deploymentId)
    // consume deploymentConfig here.
} catch (t: Throwable) {
    //Handle exception
    }
}
```

#### iOS sample
```
// Asynchronously fetch DeploymentConfig data object.
MobileMessenger.shared.fetchDeploymentConfig(domain: domain,
                                             deploymentId: deploymentId,
                                             logging: false) { deploymentConfig, error in
    if let error = error {
        //Handle exception
    }
    // consume deploymentConfig here.
}
```

## DeploymentConfig object

Returned by `fetchDeploymentConfig()` is an output of successful parsing of [the schema](#schema-of-the-configjson-object). This data structure reflects the messenger configurations applied in Admin console.

```
@Serializable
data class DeploymentConfig(
    val id: String,
    val version: String,
    val languages: List<String>,
    val defaultLanguage: String,
    val apiEndpoint: String,
    val messenger: Messenger,
    val journeyEvents: JourneyEvents,
    val status: String,
)
 
@Serializable
data class Messenger(
    val enabled: Boolean,
    val apps: Apps,
    val styles: Styles,
    val launcherButton: LauncherButton,
    val fileUpload: FileUpload,
)
 
@Serializable
data class Apps(val conversations: Conversations)
 
@Serializable
data class Conversations(val messagingEndpoint: String)
 
@Serializable
data class Styles(val primaryColor: String)
 
@Serializable
data class LauncherButton(val visibility: String)
 
@Serializable
data class FileUpload(val modes: List<Mode>)
 
@Serializable
data class Mode(
    val fileTypes: List<String>,
    val maxFileSizeKB: Long,
)
 
@Serializable
data class JourneyEvents(val enabled: Boolean)
```

# Sending and receiving messages

Messenger Transport provides methods for sending messages from the user and receiving messages from the agent. Sending messages relies on `MessagingClient.sendMessage()` function, while receiving happens via `MessageListener.onEvent(event: MessageEvent)` channel. There are also methods to access pending messages, conversation history, and management of the message store.

    Note that these methods require a configured and connected Web Messaging session.

## Message classes

The following classes are leveraged by Messenger Transport to represent messages.

### Message 

Message is a container class that represents all necessary information required to send and receive messages. 

```
data class Message(
    val id: String = Platform().randomUUID(), // Unique message identifier.
    val direction: Direction = Direction.Inbound, // The direction in which the message was sent. See Message.Direction for more info.
    val state: State = State.Idle, // The current message state. See Message.State for more info.
    val type: String = "Text", // The message type. The default type is "Text".
    val text: String? = null, // The text payload of the message.
    val timeStamp: Long? = null, // The time when the message occurred represented in Unix epoch time, the number of milliseconds since January 1, 1970 UTC.
    val attachments: Map<String, Attachment> = emptyMap(), // a map of files to the message. Empty by default.
)

```

#### Message.Direction

This enum represents a direction in which message was sent. 

```
enum class Direction {
        Inbound, // Message sent by User
        Outbound // Message sent by Agent
}
```

#### Message.State

This is a container to hold all possible Message states.

```
sealed class State {
    object Idle : State() // Message was constructed but not sent.
 
    object Sending : State() // Message was sent, but there were no confirmation of delivery or failure yet.
 
    object Sent : State() // Message was successfully received by the other party.
 
    data class Error(val code: ErrorCode, val message: String?) : State() // Message failed to deliver.
}
```

### Pending Message

`MessagingClient.pendingMessage` is a snapshot of the message ready to be sent. It holds the message text, a list of the attachments added to this message, unique id and other details.

NOTE: The `pendingMessage` has a couple properties with fixed values:  `pendingMessage.state` = `State.Idle` and `pendingMessage.direction` = `Direction.Inbound`.

#### Android
```
val message = client.pendingMessage
```
#### iOS
```
let message = client.pendingMessage
```

## Methods

The following methods are available to interact with messages.

### Conversation

`MessagingClient.conversation` provides access to the list of all messages sent and received during the lifetime of the session. 

* Outgoing messages are added to the conversation list, right after `sendMessage()` call.
* Incoming messages are added immediately after receiving them via WebSocket.
* Messages received from the `MessagingClient.fetchNextPage()` API are filtered to avoid duplication and added to the list as well.

NOTE: Messages in the list are ordered chronologically with most recent message first.

#### Android
```
val conversation = client.conversation
```
#### iOS
```
let conversation = client.conversation
```

### Sending Message

`MessagingClient.sendMessage()` takes the `pendingMessage` and constructs a request based on it. It will also trigger `MessageEvent.Inserted` to inform about successful insertion of the message to the `Conversation` list. 

`Message.State` will remain `State.Sending` until the WebSocket informs about either success or error for delivering the `Message`. After successful delivery to the Agent it will transition to the `State.Sent` or `State.Error` based on delivery result.

Message state changes can be observed with `MessageUpdated` event (see `MessageListener`). 

NOTE: In order to send messages, `MessagingClient` MUST be in `State.Configured` state, otherwise IllegalStateException will be thrown. 

#### Android
```
try {
    client.sendMessage("Hi!")
} catch (t: Throwable) {
    // Handle IllegalStateException here.
}
```
#### iOS
```
do {
    try client.sendMessage("Hi!")
} catch {
    // Handle IllegalStateException here.
}
```

### Receiving Message

Every time Messenger Transport adds a new message to the conversation, it triggers `MessageInserted` event. This event contains a Message data object as a payload. 
It is easy to distinguish between received and sent messages by checking the direction of the Message. Any received message will have a direction value of `Direction.Outbound`.
Above is true for messages obtained from Conversation or via History (fetchNextPage) API.

#### Android
```
client.messageListener = {
            when (it) {
                is MessageEvent.MessageInserted -> {
                    if (it.message.direction ==  Message.Direction.Outbound) {
                        // Message sent by Agent (Received)
                    }
                }
            }
        }
```
#### iOS
```
client.messageListener = { [weak self] event in
            switch event {
            case let inserted as MessageEvent.MessageInserted:
                if(inserted.message.direction == Message.Direction.outbound) {
                    // Message sent by Agent (Received)                   
                }
        }
```

### Message History

In case of asynchronous messaging, it might be useful to fetch message history from the previous sessions. Messenger Transport provides a `fetchNextPage()` function for doing just that.
Calling this function will execute the network request, parse the response, and filter out all messages that are already present in the conversation.
Messages are fetched in a batch of up to 25 messages per request and Messenger Transport maintains responsibility for managing the pagination as well as to inform client when all message history was fetched.

NOTE: `fetchNextPage()` might throw an Exception if a failure occurs during network request/response/parsing.

#### Android
```
// Create MessagingClient instance
val client = MobileMessenger.createMessagingClient(context, configuration).also {
    // Subscribe to receive message events
    it.messageListener = { event ->
        when (event) {
            is MessageEvent.HistoryFetched -> { // History was successfully fetched
                event.messages // List of fetched and filtered messages
                event.startOfConversation // Flag that indicated if all messages in the history were fetched.
            }
        }
    }
}
try {
    client.fetchNextPage() // Fetch history
} catch (t: Throwable) {
    // Handle failure here.
}
```
#### iOS
```
// Create MessagingClient instance
let client = MobileMessenger.shared.createMessagingClient(configuration: config)       
client.messageListener = { [weak self] event in
            switch event {
            case let inserted as MessageEvent.MessageInserted:
                if(inserted.message.direction == Message.Direction.outbound) {
                    // Message sent by Agent (Received)                   
                }
        }
 
         
        // Fetch history
        client.fetchNextPage() {_, error in
            if error != nil {
                // Handle failure here.
            }
        }
```

## MessageListener

Messenger Transport makes use of an event listener to notify on message related events. Below you can find a list of all possible event types.

#### Android
```
// Create MessagingClient instance
val client = MobileMessenger.createMessagingClient(context, configuration).also {
    // Subscribe to receive message events
    it.messageListener = {
        // Handle events here.
        }
    }
```
#### iOS
```
// Create MessagingClient instance
let client = MobileMessenger.shared.createMessagingClient(configuration: config)
client.messageListener = {
        // Handle events here.      
    }
```

### MessageInserted

Dispatched when new message is added to the conversation either by user or agent.

* `message` is the container with message details.

```
class MessageInserted(val message: Message) : MessageEvent()
```

### MessageUpdated

Dispatched when message that is already present in conversation changes it state.

For instance: when backend confirms that message that was sent from the user was successfully delivered.

* message is the container with updated message details

```
class MessageUpdated(val message: Message) : MessageEvent()
```

### AttachmentUpdated

Dispatched when Attachment changes its state.

* attachment is the container that holds an Attachment with its updated state.

```
class AttachmentUpdated(val attachment: Attachment) : MessageEvent()
```

### HistoryFetched

Dispatched when MessagingClient.fetchNextPage returns a successful result.

* messages is a the list of messages returned by the Web Messaging API. Note! Messages that are already present in [MessageStore.activeConversation] will be filtered out, making sure that only unique messages are dispatched.
* startOfConversation is a flag that indicated if user has fetched all messages in the conversation history. When true - no more getMessages requests will be executed.

```
class HistoryFetched(val messages: List<Message>, val startOfConversation: Boolean) : MessageEvent()
```

## Invalidate Conversation Cache

In some cases, like reconnection handling, there is a need to reset conversation history back to initial state. This can be done by using the `invalidateConversationCache` function. 

Calling this function will reset current conversation and history request pagination index. After calling this function, `fetchNextPage` will request the latest available history. 

#### Android
```
client.invalidateConversationCache()
```
#### iOS
```
client.invalidateConversationCache()
```

## Attachments

Messenger Transport provides a set of public API functions that allows attachment of files for both inbound and outbound message.

Normally, every Message object contains an `attachments` dictionary of Attachment objects mapped by its id. This dictionary will be empty if nothing is attached to the Message.

### Limitations

* The maximum file size of an attachment is 10 MB.
* The following attachment formats are supported:
  * jpeg
  * gif
  * png
* The file mime types are supported:
  * image/jpeg
  * image/gif
  * image/png
* Extensions are required on all file attachments.

In case any of these limitations are violated, Messenger Transport will transition this Attachment to `State.Error` with detailed explanation of the cause.

### Attachment.State

Messenger Transport use MessageEvent.AttachmentUpdated event to communicate changes happening to any particular attachment during its lifetime. Below is a detailed description of this states and what they represent.

| State | Description | Payload |
| :-- | :-- | :-- |
| Presigning | Obtaining the presigned url for the attachment. Presigned url is required for secure file upload. | No |
| Uploading | Uploading attachment to the server.| No |
| Uploaded | Attachment was successfully uploaded to the server and is ready to be sent with the message. | `downloadUrl` is a url pointing to uploaded attachment. |
| Sending | Message that holds this attachment was sent, but there were no confirmation of delivery or failure yet. | No |
| Sent | Attachment was sent. | `downloadUrl` is a url pointing to uploaded attachment. |
| Detaching | Attachment was requested to be detached from the message, but there were no confirmation of success or failure yet. | No |
| Detached | Attachment was detached from the Message. | No |
| Error | Attachment process failed. | `errorCode` is an error code representing reason for the failure &nbsp; `errorMessage` is a detailed error message |

### File Attachment

To attach a file to the message use `client.attach()`

#### Android
```
try {
    val attachmentId = client.attach( // returns a unique id this attachment is associated with.
        byteArray, // ByteArray to upload.
        "fileName.png") {  // file name. Must include file extension.      
        progress -> // Optional callback to track attachment upload progress.   
        }
} catch (t: Throwable) {
    // Handle IllegalStateException here.
}
```
#### iOS
```
do {
    let attachmentId = try client.attach( // returns a unique id this attachment is associated with.
        byteArray: kotlinByteArray, // ByteArray to upload.
        fileName: "filename.png", // file name. Must include file extension.
        uploadProgress: { progress in // Optional callback to track attachment upload progress.
    })
} catch {
    // Handle IllegalStateException here.
}
```

### Detaching

Messenger Transport provides a `detach(attachmentId)` function for cases when user have decided to remove attachment from the message. This function can be called during any stage of attachment upload, but note that if attachment was already uploaded (`State.Uploaded`) Messenger Transport will internally take care of deletion of the attached file. In that case attachment will be first transition into `State.Detaching` and after receiving confirmation of successful deletion it will be updated to State.Detached. In cases when attachment is in the middle of the uploading process, call to `detach(attachmentId)` will cancel the process and immediately transition attachment to `State.Detached`.

Note: if attachment was uploaded but never sent with the message - it will be deleted from the server after 72 hours.

#### Android
```
client.detach(attachmentId) // Detach attachment from the message.
```
#### iOS
```
client.detach(attachmentId: attachId) // Detach attachment from the message.
```