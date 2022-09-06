### [[Make multiple directories|https://markontech.com/linux/create-multiple-directories-in-linux/]]
* `cd /var/www/html`
* `mkdir {about,specials,locations}`
* `mkdir locations/{Montreal,Detroit,Berlin,Burlington}
### Add html page to each dir
* Create base html base.html
* [[Copy files|https://www.linuxshelltips.com/copy-file-to-multiple-directories-linux/]]
* `tee about/about.html specials/specials.html locations/locations.html locations/Montreal/Montreal.html locations/Detroit/Detroit.html locations/Berlin/Berlin.html locations/Burlington/Burlington.html < base.html`
* Add links