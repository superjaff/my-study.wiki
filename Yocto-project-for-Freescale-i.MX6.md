* How to setup HDMI as default display?
```
=> setenv mmcargs 'setenv bootargs console=ttymxc0,115200 root=/dev/mmcblk2p2 rootwait rw video=mxcfb0:dev=hdmi,1920x1080M@60,if=RGB24'
=> saveenv
```
* [[How to build yocto project for i.MX6?|Build yocto project for i.MX6]]
* [[How to build QT5' SDK for i.MX6?|Build QT5' SDK for i.MX6]]
***
Reference List:
* [Setup QT Creator with Yocto Build](https://community.nxp.com/thread/309578)