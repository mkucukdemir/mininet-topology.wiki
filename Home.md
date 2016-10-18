# mininet-topology
In this repository you can find out different topologies written for mininet network emulator. Each python script refers a network topology in which some hosts or controllers manages some services, such as ospfd,bgpd etc.

## OSPF Exercise
Three areas, five routers and one switch...
![](https://s21.postimg.org/izh0uj65z/ospf_Exercise_Topology.jpg)

Each router runs quagga/ospfd service to advertise and share routing tables with their neighbor that makes every node reachable.
In order to run routing services, you need to do some [configurations](https://github.com/mkucukdemir/mininet-topology/wiki/Quagga-Configurations).

After network has been builded and started, you can use telnet protocol to connect ospfd service for management.

	sudo mnexec -a <pid-of-ospfd> telnet localhost ospfd
To find out pid-of-ospfd, you can use following command:

	ps -ef | grep -v "grep" | grep /usr/lib/quagga/ospfd | awk '{print $2" "$10}'

## BGP Exercise
Two autonomous system, five routers...
![](https://s15.postimg.org/prokyynej/bgp_Exercise_Topology.jpg)

In this topology, you can observe iBGP and eBGP conversations between routers. Routers 1,2,3,4 in AS 5500 run quagga/ospfd service. Only r1, r4 and r5 start quagga/bgpd service.

In order to run routing these services, follow [configurations](https://github.com/mkucukdemir/mininet-topology/wiki/Quagga-Configurations).

After network has been builded and started, you can use telnet protocol to connect bgpd and ospfd service for management.

### References
[1] [Quagga Tutorial](https://openmaniak.com/quagga.php)