Either make a VLAN and set the port to be that VLAN, or do the no switchport command and then set the ip address and subnet mask of the interface as if it were an interface on a router.




# Configure default routes on the border routers to send traffic to ISP router


ip route 0.0.0.0 0.0.0.0 _ip address of isp router on same network_