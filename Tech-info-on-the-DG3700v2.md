This page contains a collection of information about the device.

## Links ##
* [OpenWRT page on the DGND3700v2](https://wiki.openwrt.org/toh/netgear/dgnd3700v2)

## More things we know about it ##

### Odd behaviours
* A lot of the filesystem is write only by default. Attempting to open or write to files in that FS is obviously daft. More importantly, doing this seems to result in odd behaviour of the programme or script which attempts to do this. Like dying with no trace.
* The /usr/sbin/login code (within busybox) is altered to read the plaintext /etc/htpasswd to provide username and password lists. One might feel that, whilst this makes is simple to have the same single user for both the web pages and the telnet login, this is a bit unusual.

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

Our version, NEWT16A, which logs calls in the format: timestamp [rc_being_run] rc_called arguments reports

    Thu Jan  1 00:00:18 UTC 1970 [rc_apps] /usr/sbin/rc_app/rc_init
    Thu Jan  1 00:00:20 UTC 1970 [rc_apps] /usr/sbin/rc_app/rc_start
    Thu Jan  1 00:00:20 UTC 1970 [rc_apps] /usr/sbin/rc_app/rc_upnp start
    Thu Jan  1 00:00:22 UTC 1970 [rc_apps] /usr/sbin/rc_app/rc_syslogd start
    Thu Jan  1 00:00:22 UTC 1970 [rc_apps] /usr/sbin/rc_app/rc_lan init
    Thu Jan  1 00:00:22 UTC 1970 [rc_apps] /usr/sbin/rc_app/rc_firewall init
    Thu Jan  1 00:00:24 UTC 1970 [rc_apps] /usr/sbin/rc_app/rc_lan start
    Thu Jan  1 00:00:30 UTC 1970 [rc_dnsmasq] /usr/sbin/rc_app/rc_dhcpd start 1
    Thu Jan  1 00:00:32 UTC 1970 [rc_apps] /usr/sbin/rc_app/rc_firewall group 1
    Thu Jan  1 00:00:32 UTC 1970 [rc_apps] /usr/sbin/rc_app/rc_lan reset_switch
    Thu Jan  1 00:00:37 UTC 1970 [rc_apps] /usr/sbin/rc_app/rc_wlan start
    Thu Jan  1 00:00:41 UTC 1970 [rc_apps] /usr/sbin/rc_app/rc_wifi_isolation start
    Thu Jan  1 00:00:41 UTC 1970 [rc_apps] /usr/sbin/rc_app/rc_timezone start
    Thu Jan  1 00:00:41 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_sip_alg start
    Thu Jan  1 00:00:41 GMT 1970 [rc_dnsmasq] /usr/sbin/rc_app/rc_dnrd start
    Thu Jan  1 00:00:41 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_httpd start
    Thu Jan  1 00:00:43 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_printk start
    Thu Jan  1 00:00:43 GMT 1970 [rc_wan_up] /usr/sbin/rc_app/rc_ddns init
    Thu Jan  1 00:00:43 GMT 1970 [rc_adsl] /usr/sbin/rc_app/rc_adsl needs
    Thu Jan  1 00:00:44 GMT 1970 [rc_adsl] /usr/sbin/rc_app/rc_adsl restart
    Thu Jan  1 00:00:44 GMT 1970 [rc_adsl] /usr/sbin/rc_app/rc_adsl stop
    Thu Jan  1 00:00:44 GMT 1970 [rc_adsl] /usr/sbin/rc_app/rc_adsl start
    Thu Jan  1 00:00:44 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_check_conn start
    Thu Jan  1 00:00:44 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_wan init
    Thu Jan  1 00:00:45 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_route start
    Thu Jan  1 00:00:45 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_ripd start
    Thu Jan  1 00:00:45 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_potcounter start
    Thu Jan  1 00:00:45 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_lltd start
    Thu Jan  1 00:00:45 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_upnp start
    Thu Jan  1 00:00:46 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_schedule start
    Thu Jan  1 00:00:46 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_usb_service init
    Thu Jan  1 00:00:46 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_smb event mount
    Thu Jan  1 00:00:47 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_ftpd event mount
    Thu Jan  1 00:00:47 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_smb_http_en_chk event mount
    Thu Jan  1 00:00:47 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_mediaserver event mount
    Thu Jan  1 00:00:48 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_start finished
    Thu Jan  1 00:00:48 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_schedule restart
    Thu Jan  1 00:01:38 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_wan linkup 1
    Thu Jan  1 00:01:38 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_firewall wan 1 init
    Thu Jan  1 00:01:38 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_ipv6 restart
    Thu Jan  1 00:01:38 GMT 1970 [rc_dnsmasq] /usr/sbin/rc_app/rc_dnrd restart
    Thu Jan  1 00:01:38 GMT 1970 [rc_dnsmasq] /usr/sbin/rc_app/rc_dnrd stop
    Thu Jan  1 00:01:39 GMT 1970 [rc_dnsmasq] /usr/sbin/rc_app/rc_dnrd start
    Thu Jan  1 00:01:41 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_wan up 1
    Thu Jan  1 00:01:42 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_ip_assign_chk start
    Thu Jan  1 00:01:42 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_route restart
    Thu Jan  1 00:01:42 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_ripd restart
    Thu Jan  1 00:01:43 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_traffic_meter wan 1 up
    Thu Jan  1 00:01:44 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_firewall wan 1 up
    Thu Jan  1 00:01:44 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_syslogd restart
    Thu Jan  1 00:01:45 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_check_conn wan 1 up
    Thu Jan  1 00:01:45 GMT 1970 [rc_dnsmasq] /usr/sbin/rc_app/rc_dnrd restart 1
    Thu Jan  1 00:01:45 GMT 1970 [rc_dnsmasq] /usr/sbin/rc_app/rc_dnrd stop
    Thu Jan  1 00:01:45 GMT 1970 [rc_dnsmasq] /usr/sbin/rc_app/rc_dnrd start
    Thu Jan  1 00:01:45 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_igmp restart
    Thu Jan  1 00:01:49 GMT 1970 [rc_wan_up] /usr/sbin/rc_app/rc_ddns restart
    Thu Jan  1 00:01:49 GMT 1970 [rc_adsl] /usr/sbin/rc_app/rc_adsl needs
    Thu Jan  1 00:01:50 GMT 1970 [rc_adsl] /usr/sbin/rc_app/rc_adsl restart
    Thu Jan  1 00:01:50 GMT 1970 [rc_adsl] /usr/sbin/rc_app/rc_adsl stop
    Thu Jan  1 00:01:50 GMT 1970 [rc_adsl] /usr/sbin/rc_app/rc_adsl start
    Thu Jan  1 00:01:51 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_qos start
    Thu Jan  1 00:01:51 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_upnp kick
    Thu Jan  1 00:01:51 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_ntp restart
    Thu Jan  1 00:01:51 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_syslogd restart
    Thu Jan  1 00:01:51 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_vpn restart
    Thu Jan  1 00:01:51 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_check_fw start
    Thu Jan  1 00:01:51 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_schedule restart
    Thu Jan  1 00:01:51 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_wan linkdown 1
    Thu Jan  1 00:01:54 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_firewall wan 1 down
    Thu Jan  1 00:01:54 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_check_conn wan 1 down
    Thu Jan  1 00:01:54 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_route restart
    Thu Jan  1 00:01:54 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_ripd restart
    Thu Jan  1 00:01:56 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_qos stop
    Thu Jan  1 00:01:56 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_upnp kick
    Thu Jan  1 00:01:56 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_traffic_meter wan 1 down
    Thu Jan  1 00:01:56 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_firewall wan 1 deinit
    Thu Jan  1 00:01:56 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_ipv6 stop
    Thu Jan  1 00:01:56 GMT 1970 [rc_dnsmasq] /usr/sbin/rc_app/rc_dnrd restart
    Thu Jan  1 00:01:56 GMT 1970 [rc_dnsmasq] /usr/sbin/rc_app/rc_dnrd stop
    Thu Jan  1 00:01:57 GMT 1970 [rc_dnsmasq] /usr/sbin/rc_app/rc_dnrd start
    Thu Jan  1 00:03:07 GMT 1970 [rc_adsl] /usr/sbin/rc_app/rc_adsl needs
    Thu Jan  1 00:03:11 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_wan linkup 1
    Thu Jan  1 00:03:12 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_firewall wan 1 init
    Thu Jan  1 00:03:12 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_ipv6 restart
    Thu Jan  1 00:03:12 GMT 1970 [rc_dnsmasq] /usr/sbin/rc_app/rc_dnrd restart
    Thu Jan  1 00:03:12 GMT 1970 [rc_dnsmasq] /usr/sbin/rc_app/rc_dnrd stop
    Thu Jan  1 00:03:12 GMT 1970 [rc_dnsmasq] /usr/sbin/rc_app/rc_dnrd start
    Thu Jan  1 00:03:15 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_wan up 1
    Thu Jan  1 00:03:15 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_ip_assign_chk start
    Thu Jan  1 00:03:16 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_route restart
    Thu Jan  1 00:03:16 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_ripd restart
    Thu Jan  1 00:03:17 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_traffic_meter wan 1 up
    Thu Jan  1 00:03:18 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_firewall wan 1 up
    Thu Jan  1 00:03:18 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_syslogd restart
    Thu Jan  1 00:03:19 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_check_conn wan 1 up
    Thu Jan  1 00:03:19 GMT 1970 [rc_dnsmasq] /usr/sbin/rc_app/rc_dnrd restart 1
    Thu Jan  1 00:03:19 GMT 1970 [rc_dnsmasq] /usr/sbin/rc_app/rc_dnrd stop
    Thu Jan  1 00:03:19 GMT 1970 [rc_dnsmasq] /usr/sbin/rc_app/rc_dnrd start
    Thu Jan  1 00:03:19 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_igmp restart
    Thu Jan  1 00:03:23 GMT 1970 [rc_wan_up] /usr/sbin/rc_app/rc_ddns restart
    Thu Jan  1 00:03:23 GMT 1970 [rc_adsl] /usr/sbin/rc_app/rc_adsl needs
    Thu Jan  1 00:03:23 GMT 1970 [rc_inadyn-mt] /usr/sbin/rc_app/rc_inadyn-mt start
    Thu Jan  1 00:03:24 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_qos start
    Thu Jan  1 00:03:24 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_upnp kick
    Thu Jan  1 00:03:24 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_ntp restart
    Thu Jan  1 00:03:24 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_syslogd restart
    Thu Jan  1 00:03:24 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_vpn restart
    Thu Jan  1 00:03:24 GMT 1970 [rc_apps] /usr/sbin/rc_app/rc_schedule restart
    Wed Jun  8 08:41:13 BST 2016 [rc_apps] /usr/sbin/rc_app/rc_ntp up
    Wed Jun  8 08:41:13 BST 2016 [rc_apps] /usr/sbin/rc_app/rc_schedule restart
    Wed Jun  8 08:41:14 BST 2016 [rc_apps] /usr/sbin/rc_app/rc_schedule start
