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

1. Get nmrpflash ready to run on your machine. To do this, follow the instructions [here](https://github.com/jclehner/nmrpflash). Don't ignore the note about WinPcap if you are trying to orchestrate the recovery from a Windows PC.
2. Make sure that the machine you are using to send the image file is on 192.168.1.X IP block and isn't 192.168.1.1 or 192.168.1.100.
2. Turn off the router.
3. Connect the WAN ethernet socket to your device. Yes, the WAN socket, not the the other 4 which you normally connect to.
4. Find out the name of the interface on the rescue machine you are using by calling `nmrpflash -L`. ON may machine it was net1, so I'll use that for the example later.
5. Get an image for flashing ready. We'll call in `DGND3700v2.img`
6. In rapid succession, turn on the router and issue the following command, with `net1` and the image file changed to match yours:

    nmrpflash -i net1 -f DGND3700v2.img -a 192.168.1.

That's the theory. In practice it starts the tftp and then stalls. But it should be possible to make this work, I've noted an issue about this [here](https://github.com/jclehner/nmrpflash/issues/2).