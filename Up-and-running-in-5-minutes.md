Argo is not that difficult to get installed an running in its simplest configuration.

***NOTE:  The 0.4.x release has a RPM package for easy installation***

There are two ways to install Argo.  The first, and easiest, is to use the RPM packages and use `rpm` or `yum` to install.  The second method uses a `zip` file or `tar.gz` tarball file.  This second method requires some manual changes to the installed files to get them working. 

This page provides the steps to get an Argo Responder up and running in 5 minutes.  In order to see what this freshly installed Responder is advertising (and to make sure it's actually working), you'll need to install the Argo command-line client as well.  However, this is where to get started.

There are two parts of Argo to install, depending on what you are doing.  The first step is to install the Argo Responder.  The second step, if required, is to install the Argo command-line client.  This page walks you through both.

##Argo Responder

###RPM package Installation

Installing the Responder is actaully pretty easy.  In a nutshell, the steps are:

* Install the RPM package on the target host
* Edit the configuration files
* Start the Argo Responder daemon

####Installing the Responder RPM package

Assuming you have downloaded the RPM package from the Argo Github release page, you should have a file called `argo-responder-0.4.0-BETA_1.noarch.rpm` (or something close to that with the latest version).  Make sure that you are logged in with an account that has privileges to execute the installation command.  Then execute the following command:

```
yum localinstall argo-responder-0.4.0-BETA_1.noarch.rpm
```
This will install the Argo Responder into `/opt/argo/responder` on linux-based systems.  Ok, installation complete.  Now do a little configuration to get going.

####Basic Responder Configuration

The Responder can be a complex animal when you get into all of the potential functionality that is provided by its [plugin architecture](https://github.com/di2e/Argo/wiki/Argo-plugin-architecture).  However, for this tutorial, we’ll keep things simple.

The Argo Responder uses two different sets of plugins for its operation - the *Transport Plugins* and the *Probe Handler Plugins.*

The Argo Responder uses things called *Transport Plugins* to listen for probes (Argo protocol probe messages) that come in across publish/substribe channels.  The default Transport Plugin is the Multicast Transport.  This plugin will listen for probes on a particular multicast group address and port.  The default Argo multicast address is 230.0.0.1:4003.  This is configurable, of course.  Don’t worry about this for now, we have no need to change any of this for the moment.

The Argo Responder also uses things called *Probe Handler Plugins.*  When a probe is picked up by one of its configured *Transport Plugins*, it’s handed off to be processed by all of the configured probe handlers.  The default Probe Handler Plugin is the Configuration File handler.  This handler has a configuration file that has all of the services that it will respond with listed in that file.  There are several other Probe Handler plugins, but for how all we need to worry about is this handler.  Which means we need to worry about the configuration file it uses.

The Configuration File handler keeps its configuration file in `/opt/argo/responder/config`.  The default service list file is the obviously named `configFileProbeHandlerServiceList.xml`.  This is the file we’ll be editing.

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

In each file replace the `@INSTALL_DIR@` text with the path of the Argo install dir.  Sorry about this.  The RPM install is easier as it makes an assumption about installation location.  I can’t do that in Windows with a zip file.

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