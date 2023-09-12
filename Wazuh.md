### Install Wazuh
* `curl -sO https://packages.wazuh.com/4.5/wazuh-install.sh`
  * Replace 4.5 with the latest version
* `sudo bash ./wazuh-install.sh -a -i`
  * `-a` to install Wazuh server, indexer, and dashboard
  * `-i` to ignore system requirements
  * **Write down the password**