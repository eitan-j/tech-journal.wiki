### Steps to create a certificate authority and issue a certificate to a webserver
* Certificate Authority (CA) and webserver each create private keys
* CA creates a self signed certificate
* Webserver creates certificate request (CR)
* Webserver sends CR to CA
* CA creates certificate for webservers CR
* CA sends certificate to webserver