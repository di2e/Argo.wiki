Argo is not that difficult to get installed an running in its simplest configuration.

***NOTE:  The 0.4.x release has a RPM package for easy installation***

There are two ways to install Argo.  The first, and easiest, is to use the RPM packages and use `rpm` or `yum` to install.  The second method uses a `zip` file or `tar.gz` tarball file.  This second method requires some manual changes to the installed files to get them working. 

This page provides the steps to get an Argo Responder up and running in 5 minutes.  In order to see what this freshly installed Responder is advertising (and to make sure it's actually working), you'll need to install the Argo command-line client as well.  However, this is where to get started.

There are two parts of Argo to install, depending on what you are doing.  The first step is to install the Argo Responder.  The second step, if required, is to install the Argo command-line client.  This page walks you through both.

##Argo Responder

> * [Click here for RPM Package Installation](#rpm-package-installation)  
> * [Click here for `.zip` or `.tar.gz` Package Installation](#zip-or-targz-package-installation)

---


###RPM Package Installation

Installing the Responder is actaully pretty easy.  In a nutshell, the steps are:

* Download the RPM package from argo.ws.
* Install the RPM package on the target host.
* Edit the `.sh` or `.bat` files (only for installation from zip or tar.gz).
* Edit the Service List configuration file.
* Start the Argo Responder daemon.

####Installing the Responder RPM package

Assuming you have downloaded the RPM package from the Argo Github release page, you should have a file called `argo-responder-0.4.0-BETA_1.noarch.rpm` (or something close to that with the latest version).  Make sure that you are logged in with an account that has privileges to execute the installation command.  Then execute the following command:

```
yum localinstall argo-responder-0.4.0-BETA_1.noarch.rpm
```
This will install the Argo Responder into `/opt/argo/responder` on linux-based systems.  Ok, installation complete.  Now do a little configuration to get going.  [Click here](#basic-responder-configuration) to jump to the configuration section.

---


###`.zip` or `.tar.gz` Package Installation
On some operating system, like Windows and MAC OS, rpm and yum are not avaialble.  Pity.

In a nutshell, the steps are:

* Download the Argo Responder zip file (or tar.gz) from the argo.ws web site
* Unzip in a directory of your choosing (e.g. /opt/argo or C:\argo)
* `set` or `export` the ARGO_HOME environment variable
* Modify a couple of the configuration files (more on that in a minute - and you have to do this)
* Edit the Service List configuration file.
* Start the Argo Responder daemon with the appropriate `startup` shell script for your OS.

However, to just get up and running, you can leave the editing of the `configFileProbeHandlerServiceList.xml` till later and just leave the notional services configured.

#### Responder Zip Structure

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
  +- Responder Configuration.md
```

#### Modify Configuration Files

There are some configuration files that need to be manually edited to point to the installation directory of Argo.  This includes the `responderConfig.prop` and the `configFileProbeHandlerConfig.prop` files.

In each file replace the `@INSTALL_DIR@` text with the path of the Argo install directory.  Sorry about this.  The RPM install is easier as it makes an assumption about installation location.  I can’t do that in Windows with a zip file.



<a name=“basic_config”></a>
####Basic Responder Configuration

The Responder can be a complex animal when you get into all of the potential functionality that is provided by its [plugin architecture](https://github.com/di2e/Argo/wiki/Argo-plugin-architecture).  However, for this tutorial, we’ll keep things simple.

The Argo Responder uses two different sets of plugins for its operation - the *Transport Plugins* and the *Probe Handler Plugins.*

The Argo Responder uses things called *Transport Plugins* to listen for probes (Argo protocol probe messages) that come in across publish/substribe channels.  The default Transport Plugin is the Multicast Transport.  This plugin will listen for probes on a particular multicast group address and port.  The default Argo multicast address is 230.0.0.1:4003.  This is configurable, of course.  Don’t worry about this for now, we have no need to change any of this for the moment.

The Argo Responder also uses things called *Probe Handler Plugins.*  When a probe is picked up by one of its configured *Transport Plugins*, it’s handed off to be processed by all of the configured probe handlers.  The default Probe Handler Plugin is the Configuration File handler.  This handler has a configuration file that has all of the services that it will respond with listed in that file.  There are several other Probe Handler plugins, but for how all we need to worry about is this handler.  Which means we need to worry about the configuration file it uses.

The Configuration File handler keeps its configuration file in `/opt/argo/responder/config`.  The default service list file is the obviously named `configFileProbeHandlerServiceList.xml`.  This is the file we’ll be editing.

####Editing the Service List file

The Configuration File Probe Handler Plugins reads this XML file to load up the services that it will use to respond to a probe.  The Service List file should capture the list of service metadata that you want to advertise to Argo clients who are probing for a file.  As a matter of convention the host that the Responder in running on should also host any services in this file (but that is not strictly true - but let’s not digress).

First, let’s take a quick look at the structure of the file before we start hacking away at it.

```xml
<servicesConfiguration>
<!-- 
  <resolveIP name="internalIP" type="ni"></resolveIP>
  <resolveIP name="externalIP" type="uri"></resolveIP>
 -->
  <service id="YOUR SERVICE ID HERE" contractID="YOUR CONTRACT ID HERE">
    … service meta data here …
  </service>
  … perhaps many other services listed …
  <service id="YOUR SERVICE ID HERE n” contractID="YOUR CONTRACT ID HERE n”>
    … service meta data here …
  </service>
</servicesConfiguration>
```
Basically, there are a couple things in the file structurally.  There is a list of `<resolveIP>` items (we’ll get to those [in a minute](#replacement_variables)) and there is a list of `<service>` items.  You can have as many services as you like in the file - the limit is purely practical.

There are two attribures of the `<service>` item that **NEED** to be filled out.  These are `id` and `contractID`.  This is what really drives the Argo protocol.

`service contractId` - this is a globally unique identifier of the **_type_** of service.  It denotes the [service contract](https://en.wikipedia.org/wiki/Service-oriented_architecture#Programmatic_service_contract).  Argo doesn’t care what format you use for the unique ID (e.g. UUID, URI, etc), just make sure it doens’t collide with others types of services.
`service id` - this is the globally unique identifier of the **_instance_** of the service.  Each and every service id will be different and you’ll need to generate one when you edit the service list file.  I usually uses and recommend UUIDs and use [this tool](https://www.uuidgenerator.net/). 

Here are some [service record examples](https://github.com/di2e/Argo/wiki/Service-Record-Examples).

```xml
  <serviceName>Some short human readable name</serviceName>
  <description>Some short human readable description</description>
  <contractDescription>Read description of this field below</contractDescription>
  <consumability>Read description of this field below</consumability>
  <ttl>Read description of this field below</ttl>

  <!-- access points -->
  <accessPoints>
    <accessPoint label=“any label that makes sense - like internal netowrk“>
      <ipAddress></ipAddress>
      <port></port>
      <url></url>
      <data><![CDATA[This is some CDATA text]]></data>
    </accessPoint>
    … more access points if you need them …
    <accessPoint label="external network - NAT address">
      <ipAddress></ipAddress>
      <port></port>
      <url>https://1.1.1.1:443/MyAwesomeService/index.jsp</url>
      <data><![CDATA[This is some CDATA text]]></data>
    </accessPoint>
  </accessPoints>
```
#####A quick description of the fields describing a service:

######Basic Service Metadata

`serviceName` - This is a short name that is expected to be human readable, perhaps for an operator to make a decision to use it or not.

`description ` - This is a short name that is expected to be human readable, perhaps for an operator to make a decision to use it or not.

`contractDescription` - this is a brief description of the *_type_* of services this is.  Again, for use by an operator who would be discovering this service.  This string should be sepcified by the service contract itself.  It could, perhaps, included a link to where the full contract is located (e.g. if its an OpenSearch service you might include http://www.opensearch.org/Specifications/OpenSearch/1.1/Draft_5).  Your full `contractDescription` then might look like:
> ```<contractDescription>OpenSearch 1.1 Service Contract - http://www.opensearch.org/Specifications/OpenSearch/1.1/Draft_5</contractDescription>```

`consumability` - This is an Argo protocol specific consumability indicator.  Its value can be:

* `HUMAN_CONSUMABLE` - meaning that the access points are intende to be consumed by a human and are likely HTTP end points that ca be used by a web browser
* `MACHINE_CONSUMABLE` - meaning that the access points are intended to be consumed by a client programmed specifically to consume this type of service - OpenSearch or Amazon/Facebook/Google services, etc.

`ttl` - this is the “time to live” associated with the service entry.  When a client discovers this service, this number tells the client how long they should expect this service record to be valid.  The unit is in minutes.  Services move or have a finite lifetime and this values captures that scenario.  So, if you ignore that value and the access points no longer work after the “time to live” has expired (from the time you discovered the service in the first place), then you only have yourself to blame.  For example:
> ```<ttl>10</ttl>``` means that this service record is only reasonably valid for 10 minutes.  The service provider may move or end the service after that time.  Either way, you should “rediscover” that service by sending out a probe for that particular service instance to get the freshest service record data.

######Access Points

Access points are where the rubber meets the road, as it where.  This is where you can enter the actual IP address, port, url or whatever to communicate to the client where to find the service.  Now, it doesn’t mean that the client as access to the service.  It just means they know where it is on the network.

`label attribute` - The `label` attribute on the access point is some human-readable label that gives the client a hint about what kind of access point this is.  The meaning should be spelled out in the service contract or in the SOPs and TTPs of your network.

`ipAddress`, `port` and `url` - This get lumped together for explaination.  These values are used at the convenience of the service contract.  If you only have an IP address and the service contract has a well-known port, then you’ll likely only see an IP address in the access point.  If it’s a `HUMAN_CONSUMABLE` service or some REST-based service that only has a URL, then you’ll likely only see an IP address in the access point.

`data` - this is a free-for-all metadata holder.  You can put anything here.  If it’s really complex, then you might want to BASE64 encode it (especially if the response format of the probe is JSON).  But you can do anything here.  In fact,  you might just skip the `ipAddress`, `port` and `url` values and just jam everything in the `data` item.  It’s up to the service contract to figure that out.  The consuming client should know what’s in there and consume accordingly.


<a name="replacement_variables"></a>
##### Notes on replacement variables in Argo XML files
> The XML processing in Argo XML files allows for replacment variables.  For example, if you have an item named `<installDir>/opt/argo</installDir>` defined in the file, if you use the replacement varialbe syntax in the file, the value defined in the item will be inserted.  For example, `<configration>${installDir}/myconfig/config.xml</configuration>` would resolve to `<configration>/opt/argo/myconfig/config.xml</configuration>`.  It’s a well understood and convenient way to parameterize a configuration file.

> The `<resolveIP>` items are a special kind of replacement variable that can be used in the file to help facilitate a configuration that can be used on hosts without direct editing of this configuration file but still get all the IP address and URLs correct in the defined services. There are two types of resolveIP items:
>
>  * ni - meaning a network interface type
>  * uri - meaning a URI type
> 
> A resolveIP item that looks like:
>   `<resolveIP name="internalIP" type="ni">eth0:ipv4</resolveIP>`
> will resolve to the first IPv4 address associated with network interface named `eth0`.  The full syntax and usage can be found [here]().
> A resolveIP item that looks like:
>   `<resolveIP name="internalIP" type=“uri”>https://api.ipify.org</resolveIP>`
> will perform a `HTTP GET` on the URL and use that response as the replacement.  This is particularlly useful for NATed addresses and usage on AWS EC2 instance.  The full usage model can be found [here]().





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