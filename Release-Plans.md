# Latest release
Feature set in this section with respect to the Netgear firmware.

## Beta NEWT16B4 ([here](https://github.com/ntadmin/DGND3700v2/releases/tag/NEWT16B4))
This version is not available because the upgrade to busybox had some unwanted side effects, like bricking the router. The next polanned release will be NEWT16B6 which will have the same feature set but without the bricking!
* DNS, DHCP running (including address reservation)
* ADSL configurable and starting first time
* DDNS working with DNS-O-Matic
* Adblocking
* Port forwarding now allows port change as part of the forward
* ssh access to the router (no need to enable telnet)
* Busybox upgraded to version 1.24.2 (about 8 years of updates)

# Roadmap
* REsolve the busybox issue.
* Other packages replaced by most recent versions
* Enough use to call it stable
* Replace utelnetd with the busybox version. Although more RAM to run, less in the overall package and it is only there for legacy purposes, and will probably never be activated.


However, as per the overall plan, if we can switch to getting openWRT working on it, we will do!

# History ([here](https://github.com/ntadmin/DGND3700v2/releases))
This section for those who like to know how things were added etc, really only academic interest

## Beta NEWT16B4
* Busybox updates
* Some bug fixes

## Beta NEWT16B3
* Adblocking with much fuller list of sites to block and return of "ad blocked" html.
* Ssh access using web page password
* uuencode, uudecode, chpasswd all enabled in busybox.

## Beta NEWT16B2
* Adblocking
* Port forwarding now allows port change as part of the forward
* DHCP address reservation now working

## Beta NEWT16B
* DNS, DHCP running
* ADSL configurable and starting first time
* DDNS working with DNS-O-Matic
