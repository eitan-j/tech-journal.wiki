### How to configure
```
configure
{commands}
commit
save
exit
```

### Network commands
* `set system host-name {hostname}` to set system hostname
* `delete interfaces ethernet {device} address {address}` to clear ethernet device
* `set interfaces ethernet {device} description {description}` to give description to ethernet device
* `set interfaces ethernet {device} address {address}/{cidr}` to give IP address and netmask to ethernet device
* `set protocols static route 0.0.0.0/0 next-hop {gateway}` to set default gateway
* `set system name-server {name-server}` to set DNS server

### NAT
```
set nat source rule 10 description "{description}"
set nat source rule 10 outbound-interface {device}
set nat source rule 10 source address {address}/{cidr}
set nat source rule 10 translation address masquerade
```

### DNS Forwarding
```
set service dns forwarding listen-address {address}
set service dns forwarding allow-from {addressblock}/{cidr}
set service dns forwarding system
```