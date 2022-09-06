### [[Change port to 8008|https://www.tecmint.com/change-apache-port-in-linux/]]
* Edit /etc/httpd/conf/httpd.conf
* Replace 'Listen 80' with 'Listen 8008'
* `systemctl restart httpd`
### Change firewall
* `firewall-cmd --permanent --add-port=8008/tcp`
* `firewall-cmd --permanent --remove-port=80/tcp`
* `firewall-cmd --reload`