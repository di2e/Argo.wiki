The Argo Browser is a sample Argo discovery client.

The Browser is a simple web application (actually 2 web apps) that will list out the services available on the current network.  It's not really intended to be a complete and polished application.  It's intended to show how to build a client that can probe the network for services and get answers back from the network asynchronously.  Argo is not a synchronous protocol, you don't send a request (probe) and wait for a reply like you would with a central registry service.  It can't work that way.  The Browser has a listener service that will asynchronously field responses from probes that reach a Responder that cares to respond.

The code for the browser is available on [Github](https://github.com/di2e/Argo/tree/master/BrowserWeb) 

You can install and use as many Browser applications as you like.

[[ https://cloud.githubusercontent.com/assets/1844785/6732172/4c97a2b8-ce20-11e4-8e92-a4a1ebc9455f.jpeg | height = 400px ]]

