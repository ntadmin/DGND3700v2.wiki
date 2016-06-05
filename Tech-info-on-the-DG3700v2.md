This page contains a collection of information about the device.

## Links ##
* [OpenWRT page on the DGND3700v2](https://wiki.openwrt.org/toh/netgear/dgnd3700v2)

## More things we know about it ##

### Boot sequence calls of rc_xxxxx 'scripts' ###
This has been extracted from the boot sequence logged on the openWRT page (see above for the link).

    rcd: [run] deQ =/usr/sbin/rc_app/rc_start
    rcd: [run] deQ =/usr/sbin/rc_app/rc_syslogd start
    rcd: [run] deQ =/usr/sbin/rc_app/rc_upnp start
    rcd: [run] deQ =/usr/sbin/rc_app/rc_lan init
    rcd: [run] deQ =/usr/sbin/rc_app/rc_firewall init
    rcd: [run] deQ =/usr/sbin/rc_app/rc_vlan start
    rcd: [run] deQ =/usr/sbin/rc_app/rc_lan start
    rcd: [run] deQ =/usr/sbin/rc_app/rc_lan reset_switch
    rcd: [run] deQ =/usr/sbin/rc_app/rc_wlan start
    rcd: [run] deQ =/usr/sbin/rc_app/rc_wifi_isolation start
    rcd: [run] deQ =/usr/sbin/rc_app/rc_timezone start
    rcd: [run] deQ =/usr/sbin/rc_app/rc_sip_alg start
    rcd: [run] deQ =/usr/sbin/rc_app/rc_dnrd start
    rcd: [run] deQ =/usr/sbin/rc_app/rc_httpd start
    rcd: [run] deQ =/usr/sbin/rc_app/rc_printk start
    rcd: [run] deQ =/usr/sbin/rc_app/rc_ddns init
    rcd: [run] deQ =/usr/sbin/rc_app/rc_check_conn start
    rcd: [run] deQ =/usr/sbin/rc_app/rc_wan init
    rcd: [run] deQ =/usr/sbin/rc_app/rc_route start
    rcd: [run] deQ =/usr/sbin/rc_app/rc_ripd start
    rcd: [run] deQ =/usr/sbin/rc_app/rc_potcounter start
    rcd: [run] deQ =/usr/sbin/rc_app/rc_lltd start
    rcd: [run] deQ =/usr/sbin/rc_app/rc_upnp start
    rcd: [run] deQ =/usr/sbin/rc_app/rc_schedule start
    rcd: [run] deQ =/usr/sbin/rc_app/rc_usb_service init
    rcd: [run] deQ =/usr/sbin/rc_app/rc_start finished
    rcd: [run] deQ =/usr/sbin/rc_app/rc_schedule restart
