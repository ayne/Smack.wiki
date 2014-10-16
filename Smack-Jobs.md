This is a list of open Jobs for Smack.
If you are interested in helping open source development by taking one of these Jobs contact us in #smack (Freenode, IRC).
Jobs tagged with "GSOC" are potential Google Summer of Code Projects (of course, only if we are accepted).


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


Rework ReconnectionManager
--------------------------
**Difficulty**: medium
**Tags**: Java

ReconnectionManager is an essential part of a good XMPP client library.
The current implementation has some flaws.
Are you able to fix them and provide a reliable ReconnectionManager for Smack?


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

Create XMPPWebSocketConnection
------------------------------
**Difficulty**: hard
**Tags**: Java, Android, WebSocket, GSOC

BOSH was yesterday, the future is WebSocket.


Implement SCRAM-SHA1
--------------------
**Difficulty**: medium
**Tags**: Java, Android

SCRAM-SHA1(-PLUS) support is still missing in Smack.
I've heard it much easier to implement correct then DIGEST-MD5, so why not give it a try?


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


Improve DiscoverInfo.Identity handling
--------------------------------------
**Difficulty**: medium
**Tags**: Java, API design

Most APIs in Smack return `List<Identity>` and then iterate over this list in order to find a certain identity. It would to great to have a method like `boolean hasIdentity(String category, String type)` and `List<Identity> getIdentities(String category, string type)` using some sort of fast lookup mechanism.
