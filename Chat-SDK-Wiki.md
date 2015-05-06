## Step 0 Declaring Chat SDK as dependency

`compile 'com.voyagerinnovation.chat:chat-sdk:1.0.0'`

## Step 1 Connect to the XMPP Server
Step 1.1: Bind your base activity to ChatService

```java

private ChatService chatService;

 @Override
    protected void onCreate(Bundle savedInstanceState) {
        startService(new Intent(this, ChatService.class));
        bindService(new Intent(this, ChatService.class),
                mServiceConnection, BIND_AUTO_CREATE);
    }

```

Step 1.2: Establish XMPP connection
Connect to the XMPP server using ChatService's **connect()** method.

```java
private ServiceConnection mServiceConnection = new ServiceConnection() {

        @Override
        public void onServiceDisconnected(ComponentName name) {

        }

        @Override
        public void onServiceConnected(ComponentName name, IBinder service) {
            chatService = ((ChatService.LocalBinder) service).getService();
            if (!chatService.isConnected()) {
                chatService.connect();
            }
        }
    };
```

In the example above, you may use ChatService's **isConnected()** to check if you are currently connected to the server. **Note that being connected doesn't mean your'e already authenticated.** 

##Step 2. Authenticate by Logging in to the Server. 

Step 2.1 Implement ChatReceivedListener

To be able to authenticate and receive messages, you need to create a listener class that implements the ChatReceivedListener interface class, which provides callbacks to important events like onConnected(), onAuthenticated(), onP2PMessage().

``` java
public class BabbleChatReceivedListener implements ChatReceivedListener {
    private ChatService chatService;

    public BabbleChatReceivedListener(ChatService chatService) {
        this.chatService= chatService;
    }
//override required methods.
...
}
```

Step 2.2 Set your ChatReceivedListener as your service's **setOnChatReceivedListener()**

```java
@Override
        public void onServiceConnected(ComponentName name, IBinder service) {
            chatService = ((ChatService.LocalBinder) service).getService();
            BabbleChatReceivedListener chatListener = new BabbleChatReceivedListener(chatService);
            chatService.setOnChatReceivedListener(chatListener);
            if (!chatService.isConnected()) {
                chatService.connect();
            }
        }
```

Step 2.3. Login at onConnected() and be notified about authentication status at onAuthenticated() or at onAuthenticationFailed()
``` java

    @Override
    public void onConnected(XMPPConnection xmppConnection) {
        //Once connected, you must start authenticating.
        // Three authentication methods available are:
        //1. Login via SKEY: if has SSO account.
        chatService.loginSkey(String username, String skey)
        //2. Login via X-YAP-TOKEN. If no SSO account and has been authorized via username & password at least once    already
        chatService.loginXyap(String username, String skey)
       //3. Simplest login. Via username and password
       chatService.loginPlain(String username, String password)
    }

 @Override
    public void onAuthenticated(XMPPConnection xmppConnection) {
   // Successful authentication
   }

@Override
    public void onAuthenticationFailed() {
   //Failed authentication
   }
...

```

## Babble Messages

On top of the default messages supported by XMPP, Babble supports vgc, secret, secret_chat, secret_vgc, and info. Below is the full list of messages supported by Babble and their corresponding description:

```java
  /**
     * Represents the type of a message.
     */
    public enum Type {

        /**
         * (Default) a normal text message used in email like interface.
         */
        normal,

        /**
         * Typically short text message used in line-by-line chat interfaces.
         */
        chat,

        /**
         * Chat message sent to a groupchat server for group chats.
         */
        groupchat,

        /**
         * Text message to be displayed in scrolling marquee displays.
         */
        headline,

        /**
         * indicates a messaging error.
         */
        error,

        /**
         * represents a Babble one-to-one anonymous message
         */
        secret_chat,

        /**
         * represents a Babble private group message
         */
        vgc,

        /**
         * represents a Babble anonymous message within a vgc (private) group
         */
        secret_vgc,

        /**
         * represents a Babble one-to-one disappearing message
         */
        secret,

        /**
         * indicates a Babble contact has upgraded to SSO which will trigger update jid of contact
         */
        info;

```

## Step 3 Send Messages

### P2PMessageManager

Use P2PMessageManager to send messages of type chat, secret, and secret_chat. Read this for full documentation [P2PMessageManager Javadoc](https://github.com/ayne/Smack/wiki/P2PMessageManager-Java-Doc)



### VGCMessageManager

Use VGCMessageManager to send messages in a private group: type vgc, secret_vgc, and to create private group, edit group's name, edit group members. Read this for full documentation [VGCMessageManager Javadoc](https://github.com/ayne/Smack/wiki/VGCMessageManager-Javadoc)


### MUCMessageManager

Use MUCMessageManager to send messages in a public chatroom: type groupchat, and to join a chatroom and query chatroom info
