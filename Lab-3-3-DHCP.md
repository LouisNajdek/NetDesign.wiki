### Create Pools

In DHCP tab, create a pool with the configuration information for the VLAN the pool is for, such as the router IP address, correct subnet mask, configure maximum users. For now leave everything else as is.

**serverPool** is the default pool and cannot be removed. In the lab the pool was used for VLAN 1.

### DHCP Relay

On the multi layer switch/router, configure DHCP relay by entering configuration for the desired VLAN (commands described in [Lab 2-1](https://github.com/LouisNajdek/NetDesign/wiki/Lab-2-1)) and then inputting the command `ip helper-address` followed by the IP address of the DHCP server. In the case of the lab, the command looked like `ip helper-address 10.4.10.2`