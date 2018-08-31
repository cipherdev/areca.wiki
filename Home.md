Welcome to the Areca wiki!

***
```
make KVER=4.14.0-49.el7.centos.180818+amp.aarch64
mkdir -p /lib/modules/4.14.0-49.el7.centos.180818+amp.aarch64/kernel/drivers/scsi/arcmsr
cp -f arcmsr.ko /lib/modules/4.14.0-49.el7.centos.180818+amp.aarch64/kernel/drivers/scsi/arcmsr
depmod -a 4.14.0-49.el7.centos.180818+amp.aarch64
```