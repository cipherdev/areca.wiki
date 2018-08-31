Welcome to the Areca wiki!

***
1. Install CentOS Linux AltArch 7.5
2. Boot up to CentOS
3. Install Amp OS
***
```
# wget http://den-swweb.amperecomputing.com/apmsw/builds/internal/centos/7.5/180818/amp_sw_centos_7.5-180818.tar.xz
# tar xf amp_sw_centos_7.5-180818.tar.xz
# rpm -ivh --force aarch64/*.rpm
# reboot
```
4. Reboot and boot up to Amp OS
***
5. Download Areca Source
***
```
# git clone https://github.com/cipherdev/areca.git
```
5. Compile Areca source and install
***
```
Determine which $KERNEL_VERSION we are going to build driver for
# ls /lib/modules
Before compile a new driver, you have to install kernel-headers and kernel-devel.
# rpm -ivh kernel-headers-$KERNEL_VERSION.rpm
# rpm -ivh kernel-devel-$KERNEL_VERSION.rpm
To compile arcmsr RAID driver, extract driver source code to a directory.
# make KVER=$KERNEL_VERSION
To install arcmsr RAID driver
# mkdir -p /lib/modules/$KERNEL_VERSION/kernel/drivers/scsi/arcmsr
# cp -f arcmsr.ko /lib/modules/$KERNEL_VERSION/kernel/drivers/scsi/arcmsr/
# depmod -a $KERNEL_VERSION
```
Example:
```
#ls /lib/modules
4.14.0-49.el7.centos.180818+amp.aarch64 4.14.0-49.el7a.aarch64
# make KVER=4.14.0-49.el7.centos.180818+amp.aarch64
# mkdir -p /lib/modules/4.14.0-49.el7.centos.180818+amp.aarch64/kernel/drivers/scsi/arcmsr
# cp -f arcmsr.ko /lib/modules/4.14.0-49.el7.centos.180818+amp.aarch64/kernel/drivers/scsi/arcmsr
# depmod -a 4.14.0-49.el7.centos.180818+amp.aarch64
# reboot
```
6. Check Areca Driver
