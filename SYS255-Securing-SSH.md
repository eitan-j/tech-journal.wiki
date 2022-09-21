### Disable SSH
* `nano /etc/ssh/sshd_config`
* add `PermitRootLogin no`
* `systemctl restart sshd`
