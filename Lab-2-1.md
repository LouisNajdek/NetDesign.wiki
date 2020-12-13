### Using the Cisco CLI

You can tell which mode you are in based off the prompt.

If the prompt reads `Example>`, you are in user mode. To elevate to privileged mode, enter the `enable` command. Your prompt will change to `Example#`

To make configurations, you will need to enter the `configure terminal` command, changing your prompt to `Example(config)#`

To configure specific interfaces on a router or switch, inputting `interface` from config mode followed by the interface you want to configure. 

If you want to configure multiple interfaces, you would input `interface range` followed by the desired ports. A full command could look like `Example(config)# interface range FastEthernet 0/1-10`, which would allow configurations for the 1-10 range of ports. 

This will put you into a `(config-if-range)` prompt, allowing you to make configurations for the interfaces in the range selected. 


### Enabling Routing on Multilayer Switches

From config mode, turning on routing is performed with the command `ip routing`.



### VLAN Configurations

Creating a VLAN is done from config mode with the command  `vlan ` followed by the number or range you wish to use. It can also be done through the GUI on packet tracer.

To set a range of interfaces to a VLAN as access ports, you would use `switchport access vlan` followed by the vlan you'd want to use. Such as `switchport access vlan 100`. Similarly, the `switchport mode trunk` command can set a switchport to trunk. 

Making interface configurations for VLANs is done with the command `interface vlan (vlan number)`. An example would look like `interface vlan 100`. 


To set the ip address of a VLAN interface that would act as the VLAN's gateway, you would need to first go into interface configuration mode for a VLAN as is described above. 

You would then input the command `ip address` followed by the IP address you intend to use and the subnet mask. An example could be `ip address 10.4.6.1 255.255.255.0`


# Helpful commands

sh ip int br (show ip interface brief) will show all VLANs on a layer 3 switch
