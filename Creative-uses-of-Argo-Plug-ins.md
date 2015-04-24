# Creative uses of Argo Plug-ins

## Using with other Service Discovery services

### Link-Local Multicast Service Discovery

*Examples:* `mDNS, SSDP, WS-Discovery, etc.`

### Registry based discovery

*Examples:* `UDDI, OSGi, etc.`

### Cluster Management

*Examples:* `Zookeeper, Curator, etc.`




## Integrate Health Checking

There are some use-cases where you do not want to advertise a service that is down or otherwise compromised.  Therefore, when a service discovery probe comes into a Responder, the Responder should check to see if the service is up before responding with the service.