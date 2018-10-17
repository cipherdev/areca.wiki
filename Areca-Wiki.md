### Areca wiki!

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
```
# dmesg | grep Areca
[   15.838357] Areca RAID Controller6: Model ARC-1883, F/W V1.55 2018-03-23
[   15.839591] scsi host6: Areca SAS/SATA RAID Controller (RAID6 capable)
[   16.414969] scsi 6:0:16:0: Processor         Areca    RAID controller  R001 PQ: 0 ANSI: 0
#
# dmesg | grep scsi | grep Areca
[   15.839591] scsi host6: Areca SAS/SATA RAID Controller (RAID6 capable)
[   16.414969] scsi 6:0:16:0: Processor         Areca    RAID controller  R001 PQ: 0 ANSI: 0
#
# lspci -vv | grep --ignore-case areca --after-context 4
51
50
0002:01:00.0 RAID bus controller: Areca Technology Corp. ARC-188x series PCIe 2.0/3.0 to SAS/SATA 6/12Gb RAID Controller (rev 02)
        Subsystem: Areca Technology Corp. ARC-1883 8/12/16/24 Port PCIe 3.0 to SAS/SATA 12Gb RAID Controller
        Control: I/O+ Mem+ BusMaster+ SpecCycle- MemWINV- VGASnoop- ParErr+ Stepping- SERR- FastB2B- DisINTx+
        Status: Cap+ 66MHz- UDF- FastB2B- ParErr- DEVSEL=fast >TAbort- <TAbort- <MAbort- >SERR- <PERR- INTx-
        Latency: 0, Cache Line Size: 64 bytes
        Interrupt: pin A routed to IRQ 398
        Region 0: I/O ports at 20000 [size=256]
        Region 1: Memory at 1030100000 (64-bit, non-prefetchable) [size=64K]
        Region 3: Memory at 1030000000 (64-bit, non-prefetchable) [size=1M]
        Expansion ROM at 1030110000 [disabled] [size=64K]
        Capabilities: [50] Power Management version 3
                Flags: PMEClk- DSI- D1- D2- AuxCurrent=0mA PME(D0-,D1-,D2-,D3hot-,D3cold-)
                Status: D0 NoSoftRst+ PME-Enable- DSel=0 DScale=0 PME-
        Capabilities: [68] Express (v2) Endpoint, MSI 00
                DevCap: MaxPayload 4096 bytes, PhantFunc 0, Latency L0s <64ns, L1 <1us
                        ExtTag+ AttnBtn- AttnInd- PwrInd- RBE+ FLReset+ SlotPowerLimit 0.000W
                DevCtl: Report errors: Correctable- Non-Fatal- Fatal- Unsupported-
                        RlxdOrd+ ExtTag+ PhantFunc- AuxPwr- NoSnoop+ FLReset-
                        MaxPayload 512 bytes, MaxReadReq 512 bytes
                DevSta: CorrErr- UncorrErr- FatalErr- UnsuppReq- AuxPwr- TransPend-
                LnkCap: Port #0, Speed 8GT/s, Width x8, ASPM not supported, Exit Latency L0s <2us, L1 <4us
                        ClockPM- Surprise- LLActRep- BwNot- ASPMOptComp+
                LnkCtl: ASPM Disabled; RCB 64 bytes Disabled- CommClk+
                        ExtSynch- ClockPM- AutWidDis- BWInt- AutBWInt-
                LnkSta: Speed 8GT/s, Width x8, TrErr- Train- SlotClk+ DLActive- BWMgmt- ABWMgmt-
                DevCap2: Completion Timeout: Range BC, TimeoutDis+, LTR-, OBFF Not Supported
                DevCtl2: Completion Timeout: 260ms to 900ms, TimeoutDis-, LTR-, OBFF Disabled
                LnkCtl2: Target Link Speed: 8GT/s, EnterCompliance- SpeedDis-
                         Transmit Margin: Normal Operating Range, EnterModifiedCompliance- ComplianceSOS-
                         Compliance De-emphasis: -6dB
                LnkSta2: Current De-emphasis Level: -6dB, EqualizationComplete+, EqualizationPhase1+
                         EqualizationPhase2+, EqualizationPhase3+, LinkEqualizationRequest-
        Capabilities: [a8] MSI: Enable- Count=1/1 Maskable+ 64bit+
                Address: 0000000000000000  Data: 0000
                Masking: 00000000  Pending: 00000000
        Capabilities: [c0] MSI-X: Enable+ Count=16 Masked-
                Vector table: BAR=1 offset=0000e000
                PBA: BAR=1 offset=0000f000
        Capabilities: [100 v2] Advanced Error Reporting
                UESta:  DLP- SDES- TLP- FCP- CmpltTO- CmpltAbrt- UnxCmplt- RxOF- MalfTLP- ECRC- UnsupReq- ACSViol-
                UEMsk:  DLP- SDES- TLP- FCP- CmpltTO- CmpltAbrt- UnxCmplt- RxOF- MalfTLP- ECRC- UnsupReq- ACSViol-
                UESvrt: DLP+ SDES+ TLP- FCP+ CmpltTO- CmpltAbrt- UnxCmplt- RxOF+ MalfTLP+ ECRC- UnsupReq- ACSViol-
                CESta:  RxErr- BadTLP- BadDLLP- Rollover- Timeout- NonFatalErr-
                CEMsk:  RxErr- BadTLP- BadDLLP- Rollover- Timeout- NonFatalErr-
                AERCap: First Error Pointer: 00, GenCap- CGenEn- ChkCap+ ChkEn-
        Capabilities: [1e0 v1] #19
        Capabilities: [1c0 v1] Power Budgeting <?>
        Capabilities: [190 v1] #16
        Capabilities: [148 v1] Alternative Routing-ID Interpretation (ARI)
                ARICap: MFVC- ACS-, Next Function: 0
                ARICtl: MFVC- ACS-, Function Group: 0
        Kernel driver in use: arcmsr
#
# lsmod | grep arcmsr
arcmsr                262144  1667592767

```
#Notes:
If you want to enable configure on kernel driver tro build module need to set CONFIG_SCSI_ARCMSR driver on drivers/scsi/arcmsr/Makefile
