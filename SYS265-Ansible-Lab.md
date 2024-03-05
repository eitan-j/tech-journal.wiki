* [semuadmin.webmin](https://galaxy.ansible.com/ui/standalone/roles/semuadmin/webmin/) is down
* we will use [oufy.webmin](https://galaxy.ansible.com/ui/standalone/roles/oufy/webmin/)
  * Mofify `roles/oufy.webmin/tasks/webmin.yaml` line 22 to:
    * `when: (ansible_os_family == "RedHat" or ansible_os_family == "CentOS") and (webmin_manage_yum_repo)`