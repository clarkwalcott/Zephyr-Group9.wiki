##Virtual Devices
Download west and zephyr stuff:
<https://docs.zephyrproject.org>

You might need to run: pip install pyelftools. I think there is currently something wrong with pip install elftools.

In start (zephyr) folder type:
> source bash zephyr-env.sh

In project folder type:
> mkdir build3

> cd build3

> export GNUARMEMB_TOOLCHAIN_PATH='~/opt/gcc-arm-none-eabi-7-2017-q4-major/'

> export ZEPHYR_TOOLCHAIN_VARIANT=gnuarmemb

> cmake -GNinja -DBOARD=qemu_cortex_m3 ..

> ninja

To leave the virtual board type:

> control a

> x


The virtual boards I use only work for a few boards. Other methods of getting virtual boards may work better, and may work differently.

##Networking

There are several networking tips, found here:
<https://docs.zephyrproject.org/latest/subsystems/networking/qemu_setup.html>

Both sides that are communicating have to be set up before an communication can occur. Direct communication with website does not seem to be possible. This means that you need a linux operating system (or virtual operating system) and have to follow the steps in the zephyr website.

For mac, some modifications are necessary to go online:
<https://apple.stackexchange.com/questions/192089/how-can-i-setup-my-mac-os-x-yosemite-as-an-internet-gateway>
