Step 1. Install host packages based on Ubuntu 14.04
```
sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath  socat  libsdl1.2-dev
sudo apt-get install libsdl1.2-dev xterm  sed cvs subversion coreutils texi2html docbook-utils python-pysqlite2 help2man make gcc g++ desktop-file-utils libgl1-mesa-dev libglu1-mesa-dev mercurial autoconf automake groff curl lzop asciidoc
sudo apt-get install u-boot-tools
```
Step 2. Setting up the repo utility
```
$ mkdir ~/bin (this step may not be needed if the bin folder already exists)
$ curl http://commondatastorage.googleapis.com/git-repo-downloads/repo  > ~/bin/repo
$ chmod a+x ~/bin/repo
```
Step 3. Yocto Project Setup 
```
$ git config --global user.name "Your Name"
$ git config --global user.email "Your Email"
$ git config --list

$ mkdir fsl-release-bsp
$ cd fsl-release-bsp 
$ repo init -u git://git.freescale.com/imx/fsl-arm-yocto-bsp.git -b imx-4.1-krogoth -m imx-4.1.15-2.0.0.xml 
$ repo sync
```
Step 4. Build Image
```
$ DISTRO=fsl-imx-wayland MACHINE=imx6qsabresd source fsl-setup-release.sh -b build-wayland
$ bitbake fsl-image-qt5
```
Step 4-1. Restarting a build environment
```
$ source setup-environment build-wayland
```
Step 5: Flashing an SD card image
```
$ cd tmp/deploy/images/imx6qsabresd
$ sudo dd if=fsl-image-qt5-imx6qsabresd-20170619031848.rootfs.sdcard of=/dev/sdc bs=1M && sync
```
