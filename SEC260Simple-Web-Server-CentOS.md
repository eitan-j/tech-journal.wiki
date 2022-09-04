### Make CentOS VM in virt-manager QEMU/KWM on Manjaro
* File -> New Virtual Machine -> Forward
* Choose ISO
* Forward -> Forward
* Set disk to 30GB
* Forward
* Check Customize configuration before install
* Finish
* Select NIC
* Set Network source to Bridge Device...
* Find network device name
  * Open terminal
  * `ip link show`
  * somehow choose correct device
* Device name: `virbr0`?
* Press Begin Installation -> Yes