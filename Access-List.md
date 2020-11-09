Standard ACL

config mode - ip access-list standard net1

deny host 10.157.33.36 - deny specific ip

deny 10.157.33.0 0.0.0.255 - deny specific network

permit any

Apply to the interface

From config `int eth 1/1 `

ipa ccess-group Net1 in

Extended ACL

ip access-list extended MYACL

deny tcp host 10.0.0.2 host 10.0.1.2 eq 80

deny tcp 10.0.0.0 0.0.0.255 10.0.01.0 0.0.0.255 eq 23 (meaning: _permit/deny protocol source_ip wc_mask dst_ip wc_mask (port)_)

permit ip any any

Apply

interface fastEthernet0/0 

ip acess-group MYACL in

### Notes on ACL

If there is no match for a statement in an access list, it will drop a packet. It defaults to deny ALL. So you need to permit any if you want that not to happen. MAKE SURE ITS IN ORDER