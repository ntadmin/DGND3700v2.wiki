Sometimes a perfectly normal firmware upgrade bricks the router. The upgrade doesn't complete and when you power cycle the machine it just turns the red light on, and nothing else happens. With thanks to [mvmhk](http://forums.whirlpool.net.au/user/124725) [on the whirlpool.net.au forum](http://forums.whirlpool.net.au/archive/2300410), this can often (but no guarantees) be resolved as follows:

## Standard first method to try

1. Get a PC with an ethernet connection.
2. Put a copy of the router the firmware you know works on that PC.
3. Stop every connection that PC has to any netwrok.
4. Configure the PC to set the ethernet connection to have IP 192.168.0.10 and netmask 255.255.255.0
5. Connect the PC, by cable, to the DGND3700v2 (LAN ports)
6. Start a browser and point it to 192.168.0.1

All being well, a very simple web page will come up inviting you to choose a firmware file and upload it. Follow the instructions on the page. When it comes back up, expect it to have the IP it had before it was bricked, which is probably not on 192.168.0.X, so you will probably need to reconfigure the ethernet port to check it's there and running. 

This is quite possible DGND3700v2 specific, it is very probably Netgear specific. Please don't contact me asking how to do this on other routers. I don't know.

## OK, that didn't work, try this

Use the app and follow the instructions [here](https://github.com/jclehner/nmrpflash). Don't ignore the note about WinPcap if you are trying to orchestrate the recovery from a Windows PC.
