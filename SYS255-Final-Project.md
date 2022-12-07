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
* `rsync -aze ssh /var/www/html eitan@backup-eitan:"/home/eitan/backup/backup-$(date +"%s")"`
  * `-a` for archive
  * `-z` to compress in transit
  * `-e ssh` to use ssh
  * `$(date +"%s")` adds the date to the dir name
### Sync the whole system
* `rsync -aAXHze ssh --delete --exclude "/dev/*" --exclude "/proc/*" --exclude "/sys/*" --exclude "/tmp/*" --exclude "/run/*" --exclude "/mnt/*" --exclude "/media/* --exclude "lost+found" / eitan@backup-eitan:/home/eitan/backup/fullbackup`
* keep the same filename to overwrite old versions
* `--delete` to delete old files
### Cron
* put in script in /etc/cron.hourly (or daily etc.)