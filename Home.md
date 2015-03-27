## **What is Runtime Service Discovery?**

The Plugfest Runtime Service Discovery is a simple and robust protocol for the discovery and location of services on a wide-area network without the use of a central or federated registry.  The primary use-case is to communicate configuration information – such as IP Address and Port – to service consumers.  This service discovery protocol has been released as an open source project called Argo.  The technology and architecture behind Argo is not novel and has been in common use for decades (such as Bonjour and WS-Discovery).

Argo is extremely easy to use.  To have your services participate in the discovery ecosystem, simply install the Argo Responder according to the instructions and start the Responder.  This takes about 5-6 minutes.  There are no changes required to any code to advertise services.

## What does Argo do?

To see what Argo does and why it does it, please read the [Argo Primary Use-cases](https://github.com/di2e/Argo/wiki/Argo-Primary-Use-cases).

## Why Argo?

There are many service location/discovery protocols to choose from.  If you are wondering "Why Argo?", then you should read [Why Argo and not some other SLP?](https://github.com/di2e/Argo/wiki/Why-Argo-and-not-some-other-SLP%3F)

## Argo Architecture and Protocol

The Argo architecture and Protocol is pretty simple and flexible.  To take a look the details, you should read [Argo Architecture and Protocol](https://github.com/di2e/Argo/wiki/Architecture-and-Protocol)
