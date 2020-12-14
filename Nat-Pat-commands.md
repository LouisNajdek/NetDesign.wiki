# Nat inside/outside

Router(config-if)#ip nat inside

Router(config-if)#exit

Router(config)#int gig0/1

Router(config-if)#ip nat outside

Router(config-if)#exit


# Nat Web server

 Router(config)#ip nat inside source static 172.16.13.8 152.16.10.3

# Pat


Router(config)#ip nat pool final 152.16.10.4 152.16.10.4 netmask 255.255.255.0 

Router(config)#access-list 1 permit 172.16.0.0 255.255.0.0

Router(config)#ip nat inside source list 1 pool final overload
