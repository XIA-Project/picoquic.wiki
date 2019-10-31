# Setting up XIA network as an overlay on IP

* On each router: Check out the XIA project and switch to xia-v2-overlay branch
* Edit tools/overlay/demo.conf on the router you are going to use as name server
* Make changes to demo.conf so it matches the topology that you have built
* Run tools/overlay/xiaconfighelper.py as **root** on each router
* Run tools/overlay/xiaconfigurator.py on the router running as name server. This configurator must be able to contact all of the other confighelpers running on all routers via their IP addresses as defined in the demo.conf file.

The demo.conf file looks like this:
```nitingup@r1:~/work/git/overlay-xia-core$ cat tools/overlay/demo.conf 
[r1]
ControlAddress = 172.16.148.166
Interfaces     = ens33,ens38
HostInterface  = ens33
NameServer     = true
Route_r2       = ens38 -> ens33:r2

[r2]
ControlAddress = 172.16.252.131
Interfaces     = ens33,ens38
HostInterface  = ens38
Route_r1       = ens33 -> ens38:r1
Xcache         = true
```

Where,
* ControlAddress - the IP address that the configurator will try to connect to. This is the address that the helper will be listening on. Note that even though these addresses are in different subnets, the configurator needs to be able to reach these addresses.
* Interfaces - The interfaces for use in the overlay topology on each router
* HostInterface - The interface on which hosts connect to the router
* Route_r<n>, where <n> is another router that we are defining a route to. In the Route_r1 line for [r2] the interface ens33 on r2 is connected to ens38 on r1
* Xcache - true means that an Xcache instance will run on this router
* Nameserver - true means that this router will also run as a name server. Note: only one name server per network

Also note: r1 and r2 are the hostnames of the two routers and not just some random names picked for them.

If all goes well, you'll have xiaconfighelper.py running as root on each router. It is important that these processes are not killed after the setup is complete. Otherwise, they kill Click which is used by XIA.

The xiaconfigurator.py script will run to completion if all goes well. If it is stuck, look at the output of xiaconfighelper.py on each router to debug the issues.

