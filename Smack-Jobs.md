This is a list of open Jobs for Smack.
If you are interested in helping open source development by taking one of these Jobs then please contact us in #smack (Freenode, IRC) before you start coding. It's important that we discuss the road-map and design of your project.
Jobs tagged with "GSOC" are potential Google Summer of Code Projects (of course, only if we are accepted).

Create XMPPLLConnection for Serverless Messaging (XEP-174, link-local)
-------------------------------------------------------
**Difficulty**: hard
**Tags**: Java, Non-blocking IO, Android, GSOC

Since 2009 there exists a patchset which adds serverless messaging (link-local) support to Smack. Unfortunately the patch design is no longer compatible with recent Smack versions and thorough examination has shown that it needs major rewriting in order to fulfil the requirements for inclusion in the 'master' branch.
Also Smack's abstraction regarding Connection code, in particular regarding parsing, is not (yet) perfect. It is possible that some code from smack-tcp could be useful for smack-serverless too.
And since serverless messaging means that every participant needs to establish a (TCP) connection to every other entity it wishes to communicate with, smack-serverless should make use of java.nio. Or do you want to create thread for every connection? :)

Serverless Messaging is also a often request feature from users using Smack on Android, so the code has to be Android compatible.

There is already some work done regarding serverless messaging: https://github.com/igniterealtime/Smack/pull/25

**Goals include**:
- Use `java.nio` to manage the connections
- `XMPPConnection` should work as defined in the interface contract
- `XMPPLLConnection` should manage a set of `XMPPLLStreams`
- Multiple `XMPPLLConnection`s should be supported (on the same host)
- Create smack-serverless with an interface for the multi-cast DNS service
- Create smack-serverless-jmdns, using the latest [JmDNS](http://jmdns.sourceforge.net/)
- Create smack-serverless-android, using Android's [NsdManager](http://developer.android.com/reference/android/net/nsd/NsdManager.html), beware of https://code.google.com/p/android/issues/detail?id=35810

**Further resources**:
- http://stackoverflow.com/questions/23805893/android-jmdns-doesnt-discover-devices


Implement Jinge Filetransfer
----------------------------
**Difficulty**: hard
**Tags**: Java, Jingle, GSOC

Jingle Filetransfer provides many advantages over legacy XMPP SI filetransfer.
Especially there is a defined fallback path to IBB.
This should make those filetransfers very reliable.

Note that as much code as possible should be re-used (e.g. from the already existing SOCKS5 and IBB implementation).
The Jingle specification was designed with that in mind.

Create XMPPWebSocketConnection
------------------------------
**Difficulty**: hard
**Tags**: Java, Android, WebSocket, GSOC

See [WebSocket (RFC 7395)](https://www.rfc-editor.org/rfc/rfc7395.txt).

Take care of Smack's BOSH code and jBOSH
----------------------------------------
**Difficulty**: hard
**Tags**: Java, BOSH, GSOC

Smack's BOSH code and the jBOSH library where written ~2009. Development stopped two years later. The code was not written with Android in mind. The aSmack project needed to apply heavy patches to Smack's BOSH code and jBOSH in order to get it running on Android. All patches have now been included into Smack and jBOSH.

The code still has some rough edges. For example jBOSH's unit test's are non-deterministic, they fail occasionally.

Add support for "PKIX over Secure HTTP (POSH)"
----------------------------------------------
**Difficulty**: medium
**Tags**: TLS, Java

Add support for https://datatracker.ietf.org/doc/draft-ietf-xmpp-posh/. See https://igniterealtime.org/issues/browse/SMACK-640

Improve/Rewrite PubSub and PEP implementation
---------------------------------------------
**Difficulty**: hard
**Tags**: Java, PubSub, GSOC

Currently PubSub and PEP don't share any code, as they where written indepently from each other.
But since PEP is a subset of PubSub, it should use Smack's PubSub API ([SMACK-416](https://igniterealtime.org/issues/browse/SMACK-416)).


Resurrect the integration tests
-------------------------------
**Difficulty**: hard
**Tags**: Java, XMPP Server, Integration Test, GSOC

Smack has had integration tests since the beginning. Sadly the state of the integration tests deteriorated over the time, to a point where they had to be "disabled". Their code still exists in the `integration-test` folder, but is likely not compatible with Smack 4.
Your task is to resurrect the integration tests with a sane, possible embedded, test environment. For example Apache Camel uses Vysper, a Java based XMPP server, for their integration tests. But other solutions are conceivable. Prosody is an interesting candidate, because it does support Stream Management (XEP-198). An ideal solution would create an smack-integration-test subproject, that defines test cases are performed against an XMPP server.

Make StreamElements classes and PacketExtensions immutable
----------------------------------------------------------
**Difficulty**: hard
**Tags**: Java, Design Patterns, GSOC

StreamElement classes and PacketExtensions should be immutable.
This allows the XML String representation of such to be cached.
Note that it should be still possible to add/remove PacketExtensions to Packets, which should cause the cache to get invalidated.
Alternatively: Try to be as immutable as possible.

Basically the code would look something like this

```java
// Open question: impact and implications of using volatile
private final volatile CharSequence xmlCache;

protected void invalidateCache() {
    // Open question: Does this optimization, that tries to avoid an unnecessary volatile write by
    // performing a read first , really improve performance?
    if (xmlCache != null) {
        xmlCache = null;
    }
}

public CharSequence toXML() {
   if (xmlCache != null) {
       return xmlCache;
   }
   // Do whatever was done before to create the xml char sequence
   CharSequence xml = ...
   xmlCache = xml;
   return xml;
}

public setFoo(Foo foo) {
    invalidateCache();
    this.foo = foo;
}
```

While the task looks easy at first, there are a bunch of open questions that need to be answered by doing some research and evaluation. Those include:
- volatile or not?
- if volatile, best handling?
- how to avoid changing the instance without invalidating the cache? (perfect solution: builder pattern, but maybe to much effort)
- how to ensure that changing the instance invalidates the cache? (e.g. by using unit tests with reflection?)

Check for changelog entry and snapshot dependencies
---------------------------------------------------
**Difficulty**: easy
**Tags**: Gradle

Gradle should check if a changelog entry exists for release builds.
This should help prevent releases without a changelog entry.
Furthermore release builds should not have dependencies on alpha, beta, snapshot, etc. artifacts.
Maybe Gradle's [Component Selection Rules](http://www.gradle.org/docs/2.2/release-notes#component-selection-rules) can be used for that.


Improve SmackDebugger
------------------------------------------------
**Difficulty**: medium
**Tags**: Java

The SmackDebugger interface consists of many unused legacy methods, that should get removed.
The overall process how a debugger is hooked into a XMPP connection could be possible simplified.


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


Implement XEP-0080: User Location
---------------------------------
**Difficulty**: easy
**Tags**: Java, Android

Implement Packets, Providers and Managers for org.jivesoftware.smackx.geoloc

1. Start with modelling the geloc extension element.
2. Then implement the provide
3. Finally the manager

https://igniterealtime.org/issues/browse/SMACK-610


More Jobs
---------

Have a look at the open issues found in Smack's Bug Tracker JIRA: https://igniterealtime.org/issues/secure/IssueNavigator.jspa?reset=true&mode=hide&jqlQuery=project+%3D+SMACK+AND+resolution+%3D+Unresolved+ORDER+BY+priority+DESC