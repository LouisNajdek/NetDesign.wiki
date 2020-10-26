BGP Configurations

You want to first start configuring BGP with its AS number. - ` router bgp 2054 `

You then want to configure all connected networks on that router. - `network 192.168.1.2 mask 255.255.255.252` (used an example ip and subnet mask)

You will need to configure the router BGP neighbors as well - `neighbor 192.168.4.2 remote-as 5132` (used example neighbor IPs and AS numbers)

You can view your ip routes with `sh ip route`





