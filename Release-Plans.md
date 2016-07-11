# Latest release
Feature set in this section with respect to the Netgear firmware.

## Beta NEWT16B3 ([here](https://github.com/ntadmin/DGND3700v2/releases/tag/NEWT16B3))
* DNS, DHCP running (including address reservation)
* ADSL configurable and starting first time
* DDNS working with DNS-O-Matic
* Adblocking
* Port forwarding now allows port change as part of the forward
* Ssh access to the router (no need to enable telnet)

# Roadmap
* Busybox commands added: uuencode, uudecode, chpasswd (done)
* Improved adblocking list and processing speed (done)
* ssh login (dropbear, done)
* sync web access password int /etc/passwd to give user login control for ssh and web pages
* Other packages replaced by most recent versions
* Enough use to call it stable
* I would like to move busybox to the latest version. But see the notes on that issue.


However, as per the overall plan, if we can switch to getting openWRT working on it, we will do!

# History ([here](https://github.com/ntadmin/DGND3700v2/releases))
This section for those who like to know how things were added etc, really only academic interest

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
