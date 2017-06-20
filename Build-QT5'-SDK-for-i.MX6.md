Step 1. Generate a development SDK
``` 
$ bitbake meta-toolchain-qt5
```
Step 2. Install the SDK
```
$ cd tmp/deploy/sdk
$ ./fsl-imx-wayland-glibc-x86_64-meta-toolchain-qt5-cortexa9hf-neon-toochain-4.1.15-2.1.0.sh 
```
Step 3. Set the environment with the following command before building
```
$ export CROSS_COMPILE=/opt/fsl-imx-fb/4.1.15/environment-setup-cortexa9hf-vfp-neon-pokylinux-gnueabi
$ export ARCH=arm 
```
Step 4. Build U-Boot & Kernel
```
$ git clone http://git.freescale.com/git/cgit.cgi/imx/ uboot-imx.git -b imx_v2016.03_4.1.15_2.0.0_ga
$ cd uboot-imx 
$ make clean
$ make mx6ull_14x14_evk_defconfig
$ make u-boot.imx 

$ git clone http://git.freescale.com/git/cgit.cgi/imx/ linux-imx.git -b imx_4.1.15_2.0.0_ga
$ cd linux-imx
$ make defconfig
$ make
```