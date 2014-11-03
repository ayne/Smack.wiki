This is a list of open Jobs for Smack.
If you are interested in helping open source development by taking one of these Jobs contact us in #smack (Freenode, IRC).
Jobs tagged with "GSOC" are potential Google Summer of Code Projects (of course, only if we are accepted).

Create XMPPWebSocketConnection
------------------------------
**Difficulty**: hard
**Tags**: Java, Android, WebSocket, GSOC

BOSH was yesterday, the future is [WebSocket (RFC 7395)](https://www.rfc-editor.org/rfc/rfc7395.txt).


Improve/Rewrite PubSub and PEP implementation
---------------------------------------------
**Difficulty**: hard
**Tags**: Java, PubSub, GSOC

Currently PubSub and PEP don't share any code, as they where written indepently from each other.
But since PEP is a subset of PubSub, it should use Smack's PubSub API ([SMACK-416](https://igniterealtime.org/issues/browse/SMACK-416)).


Make StreamElements classes and PacketExtensions immutable
----------------------------------------------------------
**Difficulty**: hard
**Tags**: Java, Design Patterns, GSOC

StreamElement classes and PacketExtensions should be immutable.
This allows the XML String representation of such to be cached.
Note that it should be still possible to add/remove PacketExtensions to Packets, which should cause the cache to get invalidated.


Check for changelog entry
-------------------------
**Difficulty**: easy
**Tags**: Gradle

Gradle should check if a changelog entry exists for release builds.
This should help prevent releases without a changelog entry.


Apply Builder Pattern to ConnectionConfiguration
------------------------------------------------
**Difficulty**: easy
**Tags**: Java, Design Patterns

Once constructed ConnectionConfiguration should be immutable.
The Builder Pattern, which is already used in BOSHConnectionConfiguration achieves that.


Implement Jinge Filetransfer
----------------------------
**Difficulty**: hard
**Tags**: Java, Jingle, GSOC

Jingle Filetransfer provides many advantages over legacy XMPP SI filetransfer.
Especially there is a defined fallback path to IBB.
This should make those filetransfers very reliable.

Note that as much code as possible should be re-used (e.g. from the already existing SOCKS5 and IBB implementation).
The Jingle specificiation was designed with that in mind.


Change API to use TimeUnit instead of long
------------------------------------------
**Difficulty**: easy
**Tags**: Java


Make EntityCapsManager evaluate the server's reported caps node
---------------------------------------------------------------
**Difficulty**: easy
**Tags**: Java


Create sample Android App
-------------------------
**Difficulty**: medium
**Tags**: Java, Android

Smack 4.1 runs native on Android.
Create a sample Android App to show how Smack can be used on Android.


Create minimal libidn alternative
---------------------------------
**Difficulty**: medium
**Tags**: Java, Android

libidn provides XMPP profile for stringprep and nameprep.
But sadly its usage of `Arrays.binarySearch()` make it not suitable for Android API < 9.
Provide a XMPP focused alternative to libidn that runs on Android 8 (Smacks minimal Android API level).


Implement a java.util.log (JUL) Smack Debugger
----------------------------------------------
**Difficulty**: easy
**Tags**: Java, Android

We could drop the AndroidDebugger, if Smack would provide a java.util.log debugger.
As further plus the JUL debugger would be useable on nearly every standard Java runtime.


Implement XEP-0080: User Location
---------------------------------
**Difficulty**: easy
**Tags**: Java, Android

Implement Packets, Providers and Managers for org.jivesoftware.smackx.geoloc

https://igniterealtime.org/issues/browse/SMACK-610
