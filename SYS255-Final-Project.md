### Setup
* Create server blog01-eitan, to be backed up
* Create server backup-eitan, to back up to
### Setup SSH
* (on blog01-eitan)
* `ssh-keygen`
* `ssh-copy-id eitan@backup-eitan`
* use no passphrase so it can be done automatically
### Test rsync
* `rsync -av -e ssh /var/www/html eitan@backup-eitan:/home/eitan/backup/wordpress`
  * `-a` for archive
  * `-v` for verbose
  * `-e ssh` to use ssh