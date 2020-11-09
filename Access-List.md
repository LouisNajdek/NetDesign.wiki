Standard ACL

config mode - ip access-list standard net1

deny host 10.157.33.36 - deny specific ip

deny host 10.157.33.0 0.0.0.255 - deny specific network

permit any