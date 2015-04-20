# Argo Flexible Architecture

There are a couple of operational components in the Argo architecture. These are similar to other components that you'll find in other service location protocols. However, with Argo, you have a trmendous amount of flexibility in the implementaion, deployment and operation of these components depending on the needs of your application.

##Argo Components

The full Argo architecture can be found here.  For review, there are just 3 operational Argo components:

* Probe Generator
* Responder
* Asynchronous Response Listener

Each of these components can be employed in a number of different and flexible ways.  Firstly, the componets can be deployed in a flexible manner.  Depending on the needs of your application (scalabiliy, security, deployment, etc.) you can employ the Argo components to suit your needs.  The two aspects regarding architecture flexibility is deployment and scaling requirements.

## Deployment Models

In classic service discovery models, the probe responder (or service location query processor) is deployed on each host.  Conversely, registry based service discovery models have a single centralized (or perhaps federated) model where there is a well-known URL for discovery queries.

The default or generic deployment for Argo is per host.  Where each host has its own Responder daemon process running and services probes for services that live on that host.  This classic model is, in fact, the most resilient model.  If a particular host goes down, then only that host's services are affected from a service discovery perspective.  Further, it prevents exposing a large-grained point of failure to cyber-attacks.

Argo gives you the flexibility to deploy a Responder anywhere along this spectrum that suits your application's needs.

### A single Responder for 



## Scaling up the Listener