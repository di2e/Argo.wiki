# Multicast Plan

The Argo protocol requires that UDP multicast packets traverse the network.  All of the other major multicast-based discovery mechanisms limit their



## Using the VPN Multicast Gateway as part of the Multicast Plan

Sometimes, there are parts of the network that you're just not going to get multicast traffic to traverse.  This could be for a number of reasons - usually, because your organization does not have administrative control over that domain (like parts of the open internet), you can't convince the network administrators to get around to it (there are ways to fix that) or, the most likely (and my experience), you can't get the network admins to correctly configure the network to traverse the Argo protocol multicast packets.

In these circumstances, you may need to use a bridge to get multicast to traverse across the section of network.  This is where the VPN Multicast Gateway comes in.

It's not hard to use and instructions can be found [here](https://github.com/di2e/Argo/wiki/VPN-Multicast-Gateway).

However, you really don't want this if you can help it.