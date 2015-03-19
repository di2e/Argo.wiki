The motto of Argo is: _"to boldly go where hundreds have gone before!"_

The idea of a Service Location Protocol (SLP) is not new.  Argo isn't inventing some new kind of internet awesomeness that hasn't been seen before.  However, Argo is providing a new SLP that is trying to solve a couple of issues other protocols don't.  Argo wasn't build just for grins as creating a new protocol in a saturated area, let alone an open source project, is a massive amount of work - it should be worth it.

The first thing to understand is that Argo is _not a central service registry_.  Software like jUDDI, IBM's Web Service Registry/Repository (WSRR - pronounced "wizzer"), ebXML, etc., are not in the same class.  So if you were expecting a comparison to central repositories, you won't find it here.  To see why Argo avoids the central repository, click here for comprehensive explanation of the problem Argo is trying to solve.

Fundamentally, Argo, like the rest of the protocols discussed here, is based in IP Multicast.  Specifically, multicast is used to send a query out on the network to ask for a set of matching services (i.e. client configuration information).  For the bulk of the existing SLPs, the similarity ends there.

For Argo, it's architecture and implementation is geared toward the following things (and by implication, other SLPs don't do these things):

_You can click on the links to dive into the detail_

* **Open Source** - "None of us is a smart as all of us."  Plus free helps adoption ... just sayin'.
* **Long-range** (wide-area network routable) - Avoid protocol-specific gateways if at all possible.
* **Staged adoption** - Don't ask apps to write code right away.
* **Flexible topological location of the Responder** for service advertisement
* **Flexible topological location of the Response Listener** for SLP clients
* **Network efficient** - Argo is unreliable and slow ... and that's a good thing ... especially for a long-range protocol.
* **Service Query payloads as simple as possible** - Provide the ability to query for any application protocols
* **Service Description payloads as simple as possible** - Provide wide adoption potential for the universe of application protocols
* **Expandable** - Just because Argo is awesome out-of-the-box, your version of discovery awesomeness should be able to be plugged in right away.
* and ... **Security** - It's hard to understate this one - Argo was built for Cyber-war.


There are a number of "standard" Service Location Protocols.  These include:

* **mDNS and DNS-SD** (aka Apple Bonjour, AirPrint and Android Network Service Discovery (NSD))
* **WS-Discovery** - a WS-* standard that uses SOAP over UDP.  Not as common as mDNS, but a very good protocol. 
* **SSLP** - Simple Service Discovery Protocol.  This is very common on local networks and is the basis for Universal Plug-n-Play (UPnP).
* **AllJoyn** - a consortium-driven "Internet of Things" protocol for local devices.

There are actually many, many more "discovery" protocols.  Some are more complex, some use a registry and some are more application-specific rather than general purpose.  

## Responders

These, like Argo, are all multicast based protocols.  All of these protocols have a "responder" in their architecture.  Argo is no exception.  The Responder is the program that listens for the actual multicast packet and then do something with it.  For example SSDP on Windows has a process called "SSDPSRV" and all iOS and MacOS devices have a process called "discoveryd" (before Yosemite it used to be called mDNSResponder - kind of a obvious).

Each Responder is a "registry" of sorts.  This is a good thing, actually.  What this means is that a service discovery ecosystem is an extremely distributed "registry", where each host has it's little registry that keeps track of it's local services.  However, with mDNS (Bonjour, Android NSD, AirPrint, etc.), SSPD, AllJoyn, etc., your application has to write some code to "register" it's discovery record to the local registry.

The Argo Responder has a plug-in design that allows implementers to de