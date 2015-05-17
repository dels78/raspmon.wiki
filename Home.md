Welcome to the raspmon wiki!

Just putting stuff here so I don't forget about it!

Useful Links:
kweb support forum thread:
https://www.raspberrypi.org/forums/viewtopic.php?f=66&t=40860

kweb has built-in functions to interact with the browser with scripts… build applications etc..:
http://steinerdatenbank.de/software/kweb_manual.pdf

xdotool is used to send commands to the X screens from the console… yes, through ssh you can send a keystroke to refresh the browser, etc ;) 
http://www.semicomplete.com/projects/xdotool/

Dashing seems like a nice front end for dashboards
http://shopify.github.io/dashing/

Things I did:
I installed set_overscan (in ~/src — git repo), this is used to configure the screen to display as much as possible (overscan is what controls the black bars on the screen)

I enabled a @reboot cron that sends me the ip + mac address of the pi
@reboot python /home/pi/bin/startup_mailer.py &
We just need to edit this to put the proper SMTP server as well as our addresses

I created a script called kwebstart (in ~/bin) that is called at boot to start kweb in kiosk mode with all the needed parameters, we just need to edit this file to put the actual home page we want it to hit






