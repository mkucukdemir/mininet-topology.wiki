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
	  ip address 172.30.0.1/24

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

	router ospf
		network 172.30.0.1/24 area 0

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
	  ip address 172.30.0.2/24

	interface r2-eth2
	  ip address 172.30.10.2/24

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
		network 172.30.0.2/24 area 0
		network 172.30.10.2/24 area 10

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
	  ip address 172.30.0.3/24

	interface r3-eth2
	  ip address 172.30.20.3/24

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
		network 172.30.0.3/24 area 0
		network 172.30.20.3/24 area 20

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
	  ip address 172.30.20.4/24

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

	router ospf
		network 172.30.20.4/24 area 20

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
	  ip address 172.30.10.5/24

	log file /tmp/r5.log
## OSPFd
ospfd-r5.conf

	hostname r5
	password en
	enable password en
	log file /tmp/r5.log

	debug ospf event
	debug ospf packet all

	interface r5-eth1

	router ospf
		network 172.30.10.5/24 area 10