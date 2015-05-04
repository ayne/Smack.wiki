Welcome to the Smack wiki!

# Connecting to Chat Service
Step 1: Bind your base activity to ChatService

```java

private ChatService chatService;

 @Override
    protected void onCreate(Bundle savedInstanceState) {
        startService(new Intent(this, ChatService.class));
        bindService(new Intent(this, ChatService.class),
                mServiceConnection, BIND_AUTO_CREATE);
    }

```

Step 2: Establish XMPP connection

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

#Implementing ChatReceivedListener

To be able to authenticate and receive messages, you need to create a BroadcastReceiver that implements the ChatReceivedListener interface class, which provides callbacks to important events like onConnected(), onAuthenticated(), onP2PMessage().

1. Login at onConnected() and be notified either at onAuthenticated() or onAuthenticationFailed()
``` java
public class BabbleChatReceivedListener implements ChatReceivedListener {

    private ChatService chatService;

    public BabbleChatReceivedListener(ChatService chatService) {
        this.chatService= chatService;
    }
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
}

```

