# Router 1
## Zebra
zebra-r1.conf

	hostname r1
	password en
	enable password en

	!

	interface lo
	  ip address 127.0.0.1/32

	interface r1-eth1
	  ip address 10.1.12.1/24

	interface r1-eth2
	  ip address 10.1.13.1/24

	log file /tmp/r1.log
## OSPFd
ospfd-r1.conf

	hostname r1
	password en
	enable password en
	log file /tmp/r1.log

	debug ospf event
	debug ospf packet all

	interface r1-eth1
	interface r1-eth2

	router ospf
		network 10.1.12.1/24 area 12
		network 10.1.13.1/24 area 13
## BGPd
bgpd-r1.conf

	hostname r1
	password en
	enable password en

	router bgp 5500
	  neighbor 10.1.45.1 remote-as 5500
	  neighbor 10.1.45.1 timers connect 5

	log file /tmp/r1.log

# Router 2
## Zebra
zebra-r2.conf

	hostname r2
	password en
	enable password en

	!

	interface lo
	  ip address 127.0.0.1/32

	interface r2-eth1
	  ip address 10.1.12.2/24

	interface r2-eth2
	  ip address 10.1.24.1/24

	log file /tmp/r2.log
## OSPFd
ospfd-r2.conf

	hostname r2
	password en
	enable password en
	log file /tmp/r2.log

	debug ospf event
	debug ospf packet all

	interface r2-eth1
	interface r2-eth2

	router ospf
		network 10.1.12.2/24 area 12
		network 10.1.24.1/24 area 24

# Router 3
## Zebra
zebra-r3.conf

	hostname r3
	password en
	enable password en

	!

	interface lo
	  ip address 127.0.0.1/32

	interface r3-eth1
	  ip address 10.1.13.2/24

	interface r3-eth2
	  ip address 10.1.34.1/24

	log file /tmp/r3.log
## OSPFd
ospfd-r3.conf

	hostname r3
	password en
	enable password en
	log file /tmp/r3.log

	debug ospf event
	debug ospf packet all

	interface r3-eth1
	interface r3-eth2

	router ospf
		network 10.1.13.2/24 area 13
		network 10.1.34.1/24 area 34

# Router 4
## Zebra
zebra-r4.conf

	hostname r4
	password en
	enable password en

	!

	interface lo
	  ip address 127.0.0.1/32

	interface r4-eth1
	  ip address 10.1.24.2/24

	interface r4-eth2
	  ip address 10.1.34.2/24

	interface r4-eth3
	  ip address 10.1.45.1/24

	log file /tmp/r4.log
## OSPFd
ospfd-r4.conf

	hostname r4
	password en
	enable password en
	log file /tmp/r4.log

	debug ospf event
	debug ospf packet all

	interface r4-eth1
	interface r4-eth2

	router ospf
		redistribute connected metric 200
		redistribute bgp metric 200
		network 10.1.24.2/24 area 24
		network 10.1.34.2/24 area 34
## BGPd
bgpd-r4.conf

	hostname r4
	password en
	enable password en

	router bgp 5500
	  redistribute connected
	  redistribute ospf
	  neighbor 10.1.45.2 remote-as 6500
	  neighbor 10.1.45.2 timers connect 5

	log file /tmp/r4.log

# Router 5
## Zebra
zebra-r5.conf

	hostname r5
	password en
	enable password en

	!

	interface lo
	  ip address 127.0.0.1/32

	interface r5-eth1
	  ip address 10.1.45.2/24

	log file /tmp/r5.log
## BGPd
bgpd-r5.conf

	hostname r5
	password en
	enable password en

	router bgp 6500
	  neighbor 10.1.45.1 remote-as 5500
	  neighbor 10.1.45.1 timers connect 5

	log file /tmp/r5.log