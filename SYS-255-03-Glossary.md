+ ### OpnSense
  - OPNsense is an open-sourced firewall and routing system to machines that have two NICs (Network Interface Cards) (for LAN and WAN). It offers actions such as reassigning interfaces, assigning interface IP addresses, and accessing a shell.
  - In LAB01, we used OPNsense to provide routing between the LAN and the WAN from a VSphere environment.
+ ### Interface
  - An Interface is the point of connectivity between devices; typically, it may be used to connect a machine to a public or private network. It may be implemented through software or through a NIC.
  - In LAB01, we connected the machine (using OpnSense) through two interfaces -- em0 and em1 -- to WAN and LAN connections, respectively.
+ ### Upstream Gateway
  - (IPv4) Upstream Gateway tells OpnSense to treat the interface as a WAN and directs traffic to the correct destination. Typically, it is used to connect a router to a different network segment through the same WAN interface.
  - In LAB01, the Upstream Gateway for the WAN was set to 10.0.17.2 to connect the WAN to CYBER domain. The LAN had no Upstream Gateway assigned because the machine being used functioned as the gateway.