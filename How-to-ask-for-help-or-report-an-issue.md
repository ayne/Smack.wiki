Always include:
- The Smack version (e.g. obtained via `SmackConfiguration.getVersion()`)
- The exception and the full stacktrace
- A trace of the exchanged stream elements between client and server, which can be obtained by setting `SmackConfiguration.DEBUG` to `true`.
- The **relevant** code parts (please do not post whole source files!)

Note that the stacktrace and the element trace may contain sensible information that you may want to obfuscate.


Smack is open source and XMPP (RFC 6120, RFC 6121, XEPs) is an open standard. Try to read into the code and the standard to get an idea what could be wrong.