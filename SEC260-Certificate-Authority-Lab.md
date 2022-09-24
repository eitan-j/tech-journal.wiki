### Setup VMs
* Create 2 CentOS VMs
* In both:
  * `dhclient`
  * `yum install open-vm-tools`
### Create CA
* Open CA VM
* `cd /etc/pki/CA`
* `touch index.txt`
* `echo 1000 > serial`
  * [[redirect is done by shell, so must be root|https://askubuntu.com/a/230482]]
    * use `sudo -s`
* `openssl genras -des3 -out private/cakey.pem 2048`
* Enter new password
* `openssl req -new -x509 -days 365 -key private/cakey.pem -out cacert.pem`
* Enter password
* `US`, `Vermont`, `Burlington`, `Skiff101` x3, `<ENTER>`
### Make and send CR
* Switch to WS VM
* `openssl req -newkey rsa:2048 -keyout websrv.key -out websrv.csr`
* Make new password
* Enter same data as before
* Skip 'extra' attributes
* `scp webserv.csr eitanca@192.168.7.65:/tmp`
### Create cert
* Switch to CA VM
* `mv /tmp/websrv.csr /etc/pki/CA/`
* `openssl ca -out websrv.crt -infiles websrv.csr`, `y` x2
* `scp websrv.crt eitanws@192.168.7.66:/home/eitanws`
