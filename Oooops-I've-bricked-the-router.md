Sometimes a perfectly normal firmware upgrade bricks the router. The upgrade doesn't complete and when you power cycle the machine it just turns the red light on, and nothing else happens. For all of the following options, please use your discretion and, _**entirely at your risk**_.

All of this information is quite possibly DGND3700v2 specific, it is very probably Netgear specific. Please don't contact me asking how to do this on other routers. I don't know.

## Standard first method to try
With thanks to [mvmhk](http://forums.whirlpool.net.au/user/124725) [on the whirlpool.net.au forum](http://forums.whirlpool.net.au/archive/2300410):

1. Get a PC with an ethernet connection.
2. Put a copy of the router the firmware you know works on that PC.
3. Stop every connection that PC has to any netwrok.
4. Configure the PC to set the ethernet connection to have IP 192.168.0.10 and netmask 255.255.255.0
5. Connect the PC, by cable, to the DGND3700v2 (LAN ports)
6. Start a browser and point it to 192.168.0.1

All being well, a very simple web page will come up inviting you to choose a firmware file and upload it. Follow the instructions on the page. When it comes back up, expect it to have the IP it had before it was bricked, which is probably not on 192.168.0.X, so you will probably need to reconfigure the ethernet port to check it's there and running. 

## OK, that didn't work, try this

I did this from Windows 10. Things you need:

1. tftp ready to run on your machine (seems to be built in to my Windows 10, YMMV)
2. nmrpflash ready to run on your machine. To do this, follow the instructions [here](https://github.com/jclehner/nmrpflash). Don't ignore the note about WinPcap if you are trying to orchestrate the recovery from a Windows PC.
3. An image file that is known to work. Perhaps wise to switch back to an official Netgear one at this stage.

For this we will be giving the router a temporary IP of 192.168.1.100. So if you see that IP address, remember to change it for whatever you are using for it for this process. (This address doesn't stick around afterwards, so just pick one on the same network that you know is unused. I used 192.168.1.100 because it is listed as an IP for the machine very early in the boot sequence, before it switches to 192.168.0.1, which itself is used (see above) before it switches to the one you set for it when you configured it ages ago, some time before you bricked it.)

Make a cup of tea, and steady your nerves. Here goes:

1. Turn off the router.
2. Tell your machine to associate the MAC address of the router with the IP address you want to give it for this operation. On windows, with administrator privileges, the command I used was:
    `netsh interface ip add neighbors Ethernet 192.168.1.100 9c-d3-6d-0b-3c-26` - for this command to work you may need to clear the arp cache: `netsh interface ip delete arpcache`
3. Connect the WAN ethernet socket to your device, or ethernet 4. But not, in my experience, ethernet 1.
4. Find out the name of the interface on the rescue machine you are using by calling `nmrpflash -L`. On my machine it was `net1`, so I'll use that for the example in the next step.
6. In rapid succession, issue the following command, with `net1` and the image file changed to match yours, and then turn on the router:
    `nmrpflash -i net1 -f DGND3700v2.img -a 192.168.100.`
7. Now, in theory that should work. However, (see [here](https://github.com/jclehner/nmrpflash/issues/2)), it doesn't quite close the deal. Leave it running but stalled.
8. Actually make the tftp send:
    `tftp -i 192.168.1.100 PUT DGND3700v2.img`
9. When it tells you that it has completed, stop the nmrpflash process.
10. Remove the static MAC to IP link that we set up earlier
    `arp -d 192.168.1.100`
11. Wait.
12. Your cup of tea needs drinking.
13. Wait. The orange light should start flashing at some point. This may mean something, but the general consensus is that it may not. (See [here](http://www.stevejenkins.com/blog/2014/01/how-to-unbrick-a-netgear-wndr3400-n600-router-after-a-bad-dd-wrt-flash/)).
14. Please don't give in to temptation and turn the router off.
15. Wait.
16. And then some.
27. Seriously, 10 minutes. And then some.
100. Power cycle the router.
101. Bob may, or may not, be the husband of your mother's sister.

Now, it may be that a lot of settings were reset as you sought to bring the router back to life, so it will, quite possibly, be back at 192.168.0.1 ...