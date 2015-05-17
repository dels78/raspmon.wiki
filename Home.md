# Welcome to the raspmon wiki!

### raspmon is a raspbian machine that starts an LXDE desktop manager and spawns a browser that will fetch a URL
### The idea is that the pi itself will be a dumb client that will get all its intelligence from the server side

Just putting stuff here so I don't forget about it!

## Useful Links:
[kweb forum thread](https://www.raspberrypi.org/forums/viewtopic.php?f=66&t=40860)

kweb has built-in functions to interact with the browser with scripts… build applications etc..
[kweb user manual](http://steinerdatenbank.de/software/kweb_manual.pdf)


[xdotool](http://www.semicomplete.com/projects/xdotool/) is used to send commands to the X screens from the console… yes, through ssh you can send a keystroke to refresh the browser, etc

[Dashing](http://shopify.github.io/dashing/) seems like a nice front end for dashboards

other possibilities:
[atlasboard](http://atlasboard.bitbucket.org)
[freeboard](https://github.com/Freeboard/freeboard)


## Install script (/install/install.sh):
should install everything needed properly

set_overscan (in ~/src — from [here](https://github.com/ukscone/set_overscan.git)) is used to configure the screen to display as much as possible without losing too much space (overscan is what controls the black bars on the screen)
add the export DISPLAY line to the .profile

created 3 different start scripts for the browsers that I want to test with (bin/*_start)
created script to be added to cron to check if browser is running (bin/checkbrowser)

## Manual still
reboot cron that sends me the ip + mac address of the pi
    `crontab -e`
and add:
     `@reboot python /home/pi/bin/startup_mailer.py &`
We just need to edit this script to configure the proper SMTP server as well as our addresses



