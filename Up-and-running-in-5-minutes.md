Argo is not that difficult to get installed an running in its simplest configuration.

***NOTE:  We're working to get a yum and gem installer for v1.0.x

This page provides the steps to get an Argo Responder up and running in 5 minutes.  In order to see what this freshly installed Responder is advertising (and to make sure it's actually working), you'll need to use an Argo client (like the out-of-the-box [Argo Browser](https://github.com/di2e/Argo/wiki/Argo-Browser-Client-Application#argo-browser-installation)).  However, this is where to get started.

In a nutshell, the steps are:
* Download the Argo Responder zip file (or tar.gz) from the argo.ws web site
* Unzip in a directory of your choosing (e.g. /opt/argo or C:\argo)
* `set` or `export` the ARGO_HOME environment variable
* Modify a couple of the configuration files (more on that in a minute - and you have to do this)
* Edit the `configFileProbeHandlerServiceList.xml` file with the service configurations you desire
* Start the Responder with the appropriate `startup` shell script for your OS.

However, to just get up and running, you can leave the editing of the `configFileProbeHandlerServiceList.xml` till later and just leave the notional services configured.

### Responder Zip Structure

```java
bin
  +- startup.sh
  +- startup.bat
config
  +- configFileProbeHandlerConfig.prop
  +- configFileProbeHandlerServiceList.xml
  +- responderConfig.prop
lib
  +- Responder-<version>.jar
doc
  +- Responder Configuration.txt
```

### Modify Configuration Files

There are some configuration files that need to be manually edited to point to the installation directory of Argo.  This includes the `responderConfig.prop` and the `configFileProbeHandlerConfig.prop` files.
In each file replace the `<install dir>` text with the path of the Argo install dir.

### Modify the Service Configuration file

Modify the `configFileProbeHandlerServiceList.xml` to reflect the actual services that this responder will respond with.  The sample xml file comes with 2 examples.

* **NOTE:** the service should provide information that is specified by as per the service contract.  For example, not all ipAddress and port tags need to be filled out, and perhaps they MUST report the URL.
* **NOTE:** Any CDATA in the data tag is per service contract.
* **NOTE:** The description tag should be informative for human consumption.
* **NOTE:** The consumability tag should ONLY have `HUMAN_CONSUMABLE` or `MACHINE_CONSUMABLE`.  The url tag in `HUMAN_CONSUMABLE` service SHOULD take the human user to a web page where they can access the discovered application.

### Start the Responder

Once these changes are made you can start the Responder by using the OS appropriate
startup command in the `$ARGO_HOME/bin` directory.

	`Responder started on 230.0.0.1:4003`

A control-c will cleanly exit the Responder and is the preferred method for terminating the Responder.
The only errors you might see could be from errors reading the XML file for the services.
Also, if the responder does not seem to be responding to probes, try rebooting the host.

That's it.  You should be up and running and now your services are discoverable.  

### Responder Plug-ins

The Argo Responder has a plug-in architecture and there are a couple of other plug-ins available with the regular release of Argo.  There is the mDNS plugin (which will adapt local area services such as printers, Apple TV, Chromecast, AFP and SMB file servers, etc).  This is also the UDDI plugin for making UDDI registered services discoverable via Argo.  Using the mDNS plugin is trivial, the UDDI plugin is not trivial.  