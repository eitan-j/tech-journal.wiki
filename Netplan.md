### Configure netplan
* edit /etc/netplan/00-installer-config.yaml
```
network:
  version: 2
  renderer: networkd
  ethernets:
    {devicename}:
      dhcp4: no
      addresses:
        - {address}/{cidr}
      nameservers:
        addresses: [{dnsaddress}]
      routes:
        - to: default
          via: {gatewayaddress}
        - to: {otherroute}/{cidr}
          via: {othergateway}
```

* `netplan apply`