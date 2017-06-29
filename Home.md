Welcome to the my-study wiki!
* [[Yocto project for Freescale i.MX6|Yocto project for Freescale i.MX6]]
* [[Useful Docker Commands|Useful Docker Commands]]
* [[Development Environment|Development Environment]]
* [[Basic systemd Commands|Basic systemd Commands]]
* How can I renew or release an IP in Linux for eth0?
```
$ sudo dhclient -r eth0
$ sudo dhclient eth0
```
```
### Other options in Linux to renew dhcp ###
$ ifdown eth0
$ ifup eth0
### RHEL/CentOS/Fedora specific command ###
$ /etc/init.d/network restart
### Debian / Ubuntu Linux specific command ###
$ /etc/init.d/networking restart
```
```
### nmcli command (NetworkManager) to renew IP address in Linux ###
nmcli con
nmcli con down id 'nixcraft_5G'
nmcli con up id 'nixcraft_5G'
```