### Setup
* Create server blog01-eitan, to be backed up
* Create server backup-eitan, to back up to
### Setup SSH
* (on blog01-eitan)
* `ssh-keygen`
* `ssh-copy-id eitan@backup-eitan`
* use no passphrase so it can be done automatically
* repeat with sudo also
### Dump database
* `mysqldump --user='wordpressuser' --password='password' wordpress > /var/www/html/database.sql`
  * please don't use 'password' as a password on a production server
### Sync it
* `rsync -aSe ssh --delete /var/www/html eitan@backup-eitan:"/home/eitan/backup/backup-$(date +"%a")"`
  * `-a` for archive
  * `-e ssh` to use ssh
  * `--delete` to delete old files
  * `$(date +"%a")` lets us keep one copy for each day of the week
  * `-S` makes it work [link](https://stackoverflow.com/questions/19821186/rsync-sparse-does-transfer-whole-data)
### Sync the whole system
* `rsync -aAXHSe ssh --delete --exclude "/dev/*" --exclude "/proc/*" --exclude "/sys/*" --exclude "/tmp/*" --exclude "/run/*" --exclude "/mnt/*" --exclude "/media/* --exclude "lost+found" / eitan@backup-eitan:/home/eitan/backup/fullbackup`
  * keep the same filename to overwrite old versions
### Cron
* put in script in /etc/cron.daily (or weekly etc.)