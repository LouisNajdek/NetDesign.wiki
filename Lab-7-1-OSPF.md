OSPF Configurations

You first need to state which ospf set on your router you will be configuring. - `router ospf 1`

You then would add the networks connected to that router, as well as WILDCARD NOTATION subnet mask, and the area - `network 172.16.20.1 0.0.0.255 area 0`

Use `sh ip route` for troubleshooting

