# Welcome to the raspmon wiki!

Just putting stuff here so I don't forget about it!

## Useful Links:
kweb support forum thread:
https://www.raspberrypi.org/forums/viewtopic.php?f=66&t=40860

kweb has built-in functions to interact with the browser with scripts… build applications etc..:
http://steinerdatenbank.de/software/kweb_manual.pdf

xdotool is used to send commands to the X screens from the console… yes, through ssh you can send a keystroke to refresh the browser, etc ;) 
http://www.semicomplete.com/projects/xdotool/

Dashing seems like a nice front end for dashboards
http://shopify.github.io/dashing/

## Install script (/install/install.sh):
should install everything needed properly

set_overscan (in ~/src — from a git repo), this is used to configure the screen to display as much as possible (overscan is what controls the black bars on the screen)


reboot cron that sends me the ip + mac address of the pi
    `crontab -e`
and add:
     `@reboot python /home/pi/bin/startup_mailer.py &`
We just need to edit this script to configure the proper SMTP server as well as our addresses

created 3 different start scripts for the browsers that I want to test with (bin/*_start)



