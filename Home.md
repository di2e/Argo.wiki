**What is Runtime Service Discovery?**

The Plugfest Runtime Service Discovery is a simple and robust protocol for the discovery and location of services on a wide-area network without the use of a central or federated registry.  The primary use-case is to communicate configuration information – such as IP Address and Port – to service consumers.  This service discovery protocol has been released as an open source project called Argo.  The technology and architecture behind Argo is not novel and has been in common use for decades (such as Bonjour and WS-Discovery).

Argo is extremely easy to use.  To have your services participate in the discovery ecosystem, simply install the Argo Responder according to the instructions and start the Responder.  This takes about 5-6 minutes.  There are no changes required to any code to advertise services.

**Where do I get the Service Discovery software?**

The main release for Plugfest is the Argo Responder (argo.zip).  There are detailed instruction in installation and configuration (which is very simple) in the zip file or located here.
If you want to build a client then you can use the pre-built Probe Generator jar.  Detailed instruction on how to integrate Argo client code into your software can be found here.
If you just want to have your own test client which will probe the entire network for all service you can download the Argo Browser.  Detailed instruction on how to install the Argo Browser can be found here.



