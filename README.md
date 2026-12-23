# Nokia / Alcatel-Lucent G-010S-A / G-010S-P

## Introduction

This repository is meant to gather all available information on the G-010S-A and G-010S-P GPON SFP modules, including known firmware images, hardware information, compatibility issues, and modifications.

Please use authoritative sources and known hashes to verify your firmware. The license associated with this repository does not necessarily represent the licenses of software included in binary firmware files.

## Backup

Before making any changes to your device, it is strongly recommended to [make a backup](docs/BACKUP.md).

Whenever possible, preserve the complete original flash contents, bootloader environment, and device-specific configuration.

Do not publicly distribute unredacted flash backups or EEPROM dumps, as they may contain device-specific GPON authentication credentials.

## Compatibility and Known Issues

<a id="compatibility"></a>

Depending on the SFP host, hardware revision, and installed firmware, various compatibility issues may occur.

### Known issues

* **Pin 6 issue:** With some hosts, the module is not properly recognized as present because pin 6 on the module is not fully grounded.

* **Requires fiber:** Some hosts will only establish an Ethernet link to the module if an optical signal is detected. Without fiber, the module signals LOS, which prevents communication with certain hosts.

* **Dying Gasp issue:** If enabled in the module firmware, Dying Gasp functionality may cause certain hosts to repeatedly reset the module before it becomes fully operational.

* **Physical EEPROM A0 conflict:** On the G-010S-P, some modified OpenWrt firmware builds may enable software EEPROM emulation at I2C address `0x50`, conflicting with the physical EEPROM already present on the module. This can cause corrupted SFP identification data.

* **Missing DDM thresholds:** Some modified firmware builds initialize the diagnostic EEPROM A2 threshold registers with zero values, causing incorrect temperature, voltage, and optical power alarms on managed switches.

### Host compatibility

| SFP Host | Pin 6 Issue | Requires Fiber | Dying Gasp Issue | Notes |
|---|---|---|---|---|
| BCM57810S | Always | No | Unknown | |
| CRS305 | When serial enabled | Yes | Unknown | |
| 10Gtek WG-33-1GX1GT-SFP | Never | No | No | |
| Netgear GS752TPV2 | Never | No | Yes | |
| MC220L | Never | Unknown | Unknown | |
| SolidRun Clearfog | When serial enabled | Yes | Yes | |
| Cisco Catalyst WS-C3560CX-8PC-S | Not observed | No | Not observed | G-010S-P; physical A0 EEPROM and DDM fixes tested |
| Cisco Catalyst 3560X | Not observed during testing | Not independently verified | Not independently verified | G-010S-P; working Ethernet link after applying fixes |

Compatibility depends on the module hardware, firmware, host configuration, and software version.

The Cisco results above were obtained with a G-010S-P running a modified OpenWrt SFP 7.5.3 firmware. They should not automatically be applied to all G-010S-A or G-010S-P firmware versions.

### Fixing the Pin 6 Issue

[This page](https://rsaxvc.net/blog/2020/8/15/Nokia_G-010S-A_Pin_6_Issue.html) describes a hardware modification for the pin 6 issue.

> **WARNING**
>
> Shorting the pin on the module may make the serial console non-functional, preventing recovery through the serial console if the module becomes bricked.

### Fixing the Dying Gasp Issue

The issue is caused by EEPROM 1 having a value of `0x02` at index `0xfc`.

This value is set in `/etc/init.d/sfp_eeprom.sh` using:

```sh
sfp_i2c -i 0x1fc -w 0x02
```

One possible fix is to set the value to `0x00` instead:

```sh
sfp_i2c -i 0x1fc -w 0x00
```

See `extract.sh` and `patch.sh` in this repository for information about creating a patched firmware.

### G-010S-P: Physical EEPROM A0 Conflict

#### Background

Unlike some other Lantiq Falcon-based GPON SFP modules, the Nokia / Alcatel-Lucent G-010S-P contains a physical Microchip 24LC02B EEPROM.

See the [Hack GPON G-010S-P hardware documentation](https://hack-gpon.org/ont-nokia-g-010s-p/).

Some modified OpenWrt firmware builds also enable software EEPROM emulation through the Lantiq Falcon SFP I2C slave driver.

This can result in two devices responding simultaneously to the same I2C address:

| EEPROM | 7-bit I2C Address | Implementation |
|---|---|---|
| Physical A0 | `0x50` | Microchip EEPROM |
| Emulated A0 | `0x50` | Lantiq Falcon software emulation |
| Emulated A2 | `0x51` | Lantiq Falcon software emulation |

Because I2C uses open-drain signaling, simultaneous responses can produce corrupted data consistent with a bitwise AND of both EEPROM contents.

#### Symptoms

The problem was reproduced using a Cisco Catalyst WS-C3560CX-8PC-S running Cisco IOS 15.2(7)E14.

The switch initially identified the SFP module in its inventory:

```text
DESCR: 1000BaseLX SFP
PID: G010SP
```

However, reading the IDPROM while the module firmware was running returned corrupted values:

```text
Vendor Name        : @@B@@A
Vendor Part Number : F
```

At the same time, reading the emulated EEPROM locally on the module returned the default Lantiq identification:

```text
Vendor Name        : LANTIQ
Vendor Part Number : NO_PART_NUMBER__
Vendor Revision    : 0001
```

The corruption was repeatable and could not be explained by an incorrectly configured vendor name alone.

#### Tested firmware and hardware

| Component | Version |
|---|---|
| Module | Nokia / Alcatel-Lucent G-010S-P |
| SoC | Lantiq Falcon rev A22 |
| Flash | 16 MiB |
| OpenWrt | SFP 7.5.3 / 14.07_ltq |
| Firmware ID | 6BA1896SPE2C05 |
| Linux kernel | 3.10.49 |
| SFP I2C slave driver | 2.2.1 |
| sfp_i2c utility | 2.3.0 |
| VPE firmware | sfp_i2c_vpe.bin, 4060 bytes |
| Cisco switch | WS-C3560CX-8PC-S |
| Cisco IOS | 15.2(7)E14 |

The exact upstream origin of the installed modified firmware has not been independently confirmed.

#### Solution

The solution is to disable only the software-emulated A0 EEPROM while preserving the physical A0 EEPROM and software-emulated A2 diagnostics.

Before applying the fix:

```text
A0=0x50
A2=0x51
```

After applying the fix:

```text
A0=0x80
A2=0x51
```

In the tested driver implementation, `0x80` is used to disable the corresponding emulated EEPROM instance.

It is not a valid 7-bit I2C device address.

The standard `sfp_i2c` utility on the tested firmware rejected the following command:

```sh
/opt/lantiq/bin/sfp_i2c -b 0x80
```

With the following error:

```text
Error: Only single EEPROM 0 address allowed!
```

A small MIPS userspace utility was therefore developed to access the corresponding driver ioctl directly and disable the emulated A0 EEPROM.

The resulting configuration is:

| EEPROM | Address | Status |
|---|---|---|
| Physical A0 | `0x50` | Active |
| Emulated A0 | `0x80` | Disabled |
| Emulated A2 | `0x51` | Active |

The physical EEPROM does not need to be rewritten.

#### Applying the fix persistently

On the tested firmware, `/etc/init.d/sfp_eeprom.sh` initializes the emulated EEPROM during startup.

The workaround installs the address-control utility and invokes it after EEPROM initialization, but before enabling I2C processing:

```sh
# Disable emulated A0 to avoid physical EEPROM conflict
if /usr/sbin/sfp-a0-control-mips off; then
    logger -t sfp-eeprom "A0 conflict fix applied"
else
    logger -t sfp-eeprom "A0 conflict fix failed"
fi

sfp_i2c -P enable
```

This modification is stored in the writable filesystem overlay.

No firmware partition or physical EEPROM needs to be reflashed.

The workaround survived a software reboot and physical removal/reinsertion of the module.

> **IMPORTANT**
>
> This workaround is specific to hardware containing a physical A0 EEPROM and to the tested driver ABI.
>
> Do not disable A0 emulation on modules that rely entirely on software EEPROM emulation.
>
> Do not assume the compiled utility is compatible with every Lantiq Falcon firmware version.

#### Results

After applying the workaround, the Cisco switch consistently returned the original factory identification:

```text
Identifier         : 0x03
Connector          : 0x01
Vendor Name        : ALCATELLUCENT
Vendor Part Number : G010SP
Vendor Revision    : 10
```

The Ethernet interface remained operational:

```text
Status     : connected
Duplex     : full
Speed      : 1000
Media Type : 1000BaseLX SFP
```

SSH and LuCI management remained accessible.

The module was also subsequently tested successfully on a Cisco Catalyst 3560X, where a working Ethernet link was established.

No modification of the physical EEPROM identification to impersonate a Cisco GLC-SX-MM or another Cisco transceiver was required.

### G-010S-P: Missing DDM Thresholds

#### Background

A second issue was discovered on the same firmware.

The threshold registers in the emulated A2 EEPROM were initialized with zero values, although live temperature, voltage, and other diagnostic data were available.

This caused the Cisco switch to generate incorrect threshold alarms.

Example:

```text
Temperature high alarm:
Operating value: 46.2 C
Threshold value: 0.0 C

Voltage high alarm:
Operating value: 3.28 V
Threshold value: 0.00 V
```

The module was operating, but the diagnostic threshold configuration was invalid.

#### Diagnosis

The threshold block can be inspected locally:

```sh
dd if=/dev/sfp_eeprom1 bs=40 count=1 | hexdump -C
```

On the affected firmware, all 40 threshold bytes were zero.

The entire first 96 bytes of EEPROM A2 were also zero on the tested module.

#### Solution

A temporary diagnostic threshold block was prepared using the SFF-8472 format and reference values documented for a SourcePhotonics GPON optical transceiver.

The patch updates:

* Temperature alarm and warning thresholds.
* Supply voltage alarm and warning thresholds.
* Laser bias current thresholds.
* Optical transmit power thresholds.
* Optical receive power thresholds.
* The SFF-8472 diagnostic checksum.

Only the first 96 bytes of the emulated A2 EEPROM are updated.

Live diagnostic registers beginning at byte 96 are preserved.

The tested patch is reapplied automatically during module startup.

> **IMPORTANT**
>
> The values used in this experiment are reference values, not independently verified factory calibration limits for every G-010S-P hardware revision.
>
> A permanent upstream implementation should use the correct module-specific specifications and preserve existing valid calibration data.
>
> Do not blindly overwrite a nonzero diagnostic calibration block.

#### Results on Cisco Catalyst

Before the fix, the switch reported zero thresholds and incorrect high alarms.

After the fix and a reboot, the switch correctly interpreted the new temperature and voltage thresholds:

| Parameter | Operating Value | High Alarm | High Warning | Low Warning | Low Alarm |
|---|---:|---:|---:|---:|---:|
| Temperature | 45.3 °C | 95 °C | 90 °C | -45 °C | -50 °C |
| Voltage | 3.28 V | 3.60 V | 3.50 V | 3.10 V | 3.00 V |
| TX optical power | -40.0 dBm | 8.0 dBm | 7.0 dBm | -1.5 dBm | -2.5 dBm |
| RX optical power | -40.0 dBm | -5.0 dBm | -6.0 dBm | -30.0 dBm | -31.0 dBm |

Temperature and voltage alarms were eliminated.

Optical power readings remained at the minimum displayed value during testing without an active GPON optical connection.

Optical power reporting and GPON operation in state O5 require additional validation.

### Cisco Catalyst Configuration

The following configuration was used on the tested Cisco Catalyst 3560CX:

```text
configure terminal

service unsupported-transceiver
no errdisable detect cause gbic-invalid

interface GigabitEthernet0/12
 speed nonegotiate
 no shutdown

end
```

The exact commands available may differ depending on the Cisco hardware and IOS version.

The `speed nonegotiate` command may only become available after the switch detects a supported type of optical transceiver.

The use of third-party transceivers may also affect Cisco support eligibility.

A proprietary Cisco vendor-validation or CRC warning may still appear when the original Alcatel-Lucent identification is used. This is separate from the physical/emulated EEPROM conflict.

#### Verification commands

```text
show inventory
show interfaces GigabitEthernet0/12
show interfaces GigabitEthernet0/12 status
show interfaces GigabitEthernet0/12 capabilities
show interfaces GigabitEthernet0/12 transceiver detail
show idprom interface GigabitEthernet0/12
show logging
```

#### Test summary

| Test | Result |
|---|---|
| Physical EEPROM identification restored | Passed |
| Software A0 emulation disabled | Passed |
| Software A2 diagnostics preserved | Passed |
| Ethernet link at 1 Gbps on Catalyst 3560CX | Passed |
| Ethernet link on Catalyst 3560X | Passed |
| SSH management | Passed |
| LuCI web management | Passed |
| Temperature and voltage threshold reporting | Passed on 3560CX |
| Persistence after software reboot | Passed |
| A0 fix after physical removal/reinsertion | Passed |
| Physical EEPROM rewriting required | No |
| Firmware partition rewriting required | No |
| GPON O5 registration | Not tested |
| End-to-end ISP traffic | Not tested |
| Compatibility with other firmware builds | Not verified |

#### Detailed technical report and utilities

The complete investigation, additional diagnostic output, MIPS utilities, reference source code, diagnostic threshold patch, and installation instructions are available in the corresponding Hack GPON issue:

[Nokia G-010S-P: Physical EEPROM A0 conflict and DDM fix — tested on Cisco Catalyst 3560CX and 3560X](https://github.com/hack-gpon/hack-gpon.github.io/issues?q=is%3Aissue+%22Physical+EEPROM+A0%22)

The experimental package is named:

```text
G-010S-P-Cisco-fix.zip
```

The results were obtained on physical hardware on 23 December 2026.

## Configuration Access

The default IP address is:

```text
192.168.1.10
```

The following credentials are documented for original firmware versions:

| Interface | Username | Password |
|---|---|---|
| SSH | `ONTUSER` | `SUGAR2A041` |
| HTTP | `adminadmin` | `ALC#FGU` |

Modified OpenWrt firmware may instead use the `root` account and the LuCI web interface.

For example:

```sh
ssh root@192.168.1.10
```

Web interface:

```text
https://192.168.1.10/
```

Some modified firmware images initially have no root password configured.

Set a password before connecting the management interface to an untrusted network:

```sh
passwd
```

Modern SSH clients might not be able to negotiate a connection using the algorithms supported by older firmware.

If necessary, the following command may be used for the legacy device:

```sh
ssh \
  -o KexAlgorithms=+diffie-hellman-group1-sha1 \
  -o HostKeyAlgorithms=+ssh-rsa \
  ONTUSER@192.168.1.10
```

Only enable these legacy algorithms for the specific device that requires them.

Unless otherwise specified, the commands below are intended to be executed on the module through SSH.

## 2.5 Gbps

In addition to standard 1 Gbps SGMII, the chipset supports 2.5 Gbps HSGMII.

The module can be configured using the following modes:

| Mode | Speed | Auto Negotiation |
|---|---|---|
| 3 | 1 Gbps | On |
| 4 | 2.5 Gbps | Off |
| 5 | 2.5 Gbps | On |

For example:

```sh
fw_setenv sgmii_mode 5
```

The current link speed can be checked with:

```sh
onu lanpsg 0
```

The `link_status` value indicates the current speed.

The number of host devices supporting 2.5 Gbps HSGMII is limited.

An SFP+ network card based on BCM57810S can be used with a patched Linux or FreeBSD driver:

[Internet Bypassing the HH3K up to 2.5 Gbps using a BCM57810S NIC](https://www.dslreports.com/forum/r32230041-Internet-Bypassing-the-HH3K-up-to-2-5Gbps-using-a-BCM57810S-NIC)

A conventional SFP+ port does not necessarily support 2.5 Gbps HSGMII.

## GPON Configuration

### Connection State

```sh
onu ploamsg
```

The returned `curr_state` shows the current GPON activation state.

| State | Description |
|---|---|
| O1 | Initial state |
| O2 | Standby state |
| O3 | Serial number state |
| O4 | Ranging state |
| O5 | Operation state |
| O6 | POPUP state |
| O7 | Emergency stop state |

For proper operation, the module should reach and remain in state O5.

If the module remains in O1, check the physical optical connection.

In other cases, the ISP may require specific authentication or provisioning parameters.

An operational Ethernet link between the SFP module and the host does not necessarily mean that the GPON connection is operational.

### Serial Number

To check the current GPON serial number:

```sh
onu gtcsng
```

On compatible original firmware, the serial number can be configured using the `ritool` utility.

Example:

```sh
ritool set MfrID ABCD
ritool set G984Serial 01234567
```

Use only the GPON identity assigned to your authorized connection.

Modified firmware may provide different configuration utilities or a dedicated GPON configuration page in LuCI.

### PLOAM Password (SLID)

To check the current password:

```sh
onu gtccg
```

The `password` field contains decimal values representing ASCII characters.

On compatible firmware, the value can also be changed using the web interface.

Do not publish real GPON authentication credentials in diagnostic reports.

## Firmwares

The original firmware images listed below are based on Lantiq OpenWrt 14.07 (7.5.3).

The firmware files are U-Boot legacy uImage images containing the Linux kernel, followed by a SquashFS root filesystem.

The [firmwares directory](firmwares) contains different firmware images.

### Firmware characteristics

* **OMCID:** The firmware contains the Lantiq `omcid` binary, although it is not used. The original firmware uses the ALU/Nokia `omciMgr`.

* **Operator required:** The operator must be set to `0000` before changing the serial number using `ritool`:

  ```sh
  ritool set OperatorID 0000
  ```

* **Dying Gasp:** The firmware enables Dying Gasp by default. This may cause the module to enter a boot loop depending on host behavior. Dying Gasp is enabled by a startup script that writes `0x02` to byte `0xfc` in EEPROM 1 at I2C address `0x51`.

### Original firmware versions

| IMAGEVERSION | SOFTWAREVERSION | BUILDDATE | LATEST_REV | OMCID | Op Req | Dying Gasp |
|---|---|---|---|---|---|---|
| 3FE46398AFGA95 | AFG.A95p02 | 20170328_1144 | 17850 | Y | N? | N |
| 3FE46398BFGA06 | BFG.A06p02 | 20170407_1757 | 18511 | Y | N? | N |
| 3FE46398AFGB89 | AFG.B89p04 | 20170630_0517 | 22216 | N | N? | N |
| 3FE47111AFGB89 | AFG.B89 | 20170711_1243 | 22216 | N | N? | N |
| 3FE47111BFHB32 | BFH.B32p01 | 20180207_1700 | 32678 | N | N | N |
| 3FE46398BFGB18 | BFG.B18p01 | 20180522_1434 | 22148 | N | N | Y |
| 3FE46398BFIB36 | BFI.B36p08 | 20180706_0545 | 46444 | N | Y | Y |
| 3FE46398BGCB22 | BGC.B22p03 | 20191226_2146 | | N | Y | Y |
| 3FE46398BGCB22 | BGC.B22 | 20210125_1451 | | N | Y | Y |

### Modified OpenWrt Firmware

Additional community-modified firmware builds are available for Lantiq Falcon-based GPON SFP modules.

Some of these firmware builds provide:

* LuCI web management.
* SSH root access.
* Additional GPON configuration options.
* Configurable SGMII/HSGMII modes.
* Software SFP EEPROM emulation.
* Digital diagnostic monitoring.
* Additional OMCI interoperability options.

See:

* [Hack GPON — Right.com.cn firmware](https://hack-gpon.org/firmware-right-com-cn/)
* [Original firmware discussion on Right.com.cn](https://www.right.com.cn/forum/thread-8220173-1-1.html)

Firmware compatibility must be verified for the specific hardware model.

In particular, firmware intended for modules without a physical EEPROM may introduce an A0 EEPROM conflict when used on the G-010S-P.

### Upgrade

> **WARNING**
>
> Always create a complete backup before flashing firmware.
>
> Verify hardware compatibility, image integrity, partition layout, and the currently running image.
>
> Never blindly overwrite the active firmware partition.

On compatible original firmware, determine the currently running image using:

```sh
upgradestatus
```

Example output:

```text
***** get current running image *****
current running image is image0 !
```

The other image partition must be flashed.

For example, if the currently running image is `image0` and the verified inactive partition is `image1`:

```sh
mtd write image.bin image1
update_env_flag next_active 1
reboot
```

If the boot is successful, the module should continue booting from the new firmware by setting `commit` to the `next_active` image.

If the initial boot fails, the bootloader should revert to the old firmware and reset `next_active`, provided the firmware and bootloader support this recovery mechanism.

Modified firmware may use different upgrade tools and partition names.

## Unbricking

If the SFP module becomes bricked during an update, see the [unbricking guide](unbricking.md).

Unless the host has a pin 6 compatibility issue, it is highly recommended to follow the [Preparation](unbricking.md#preparation) section before making firmware modifications.

This may allow the bootloader to be unlocked and simplify future recovery.

## Suggested Upstream Improvements

The following improvements would help address the G-010S-P compatibility issues in future modified firmware releases:

1. Detect the hardware model and the presence of a physical A0 EEPROM.
2. Disable software A0 EEPROM emulation when a physical EEPROM is present.
3. Preserve the software-emulated A2 diagnostic EEPROM.
4. Provide a supported method to disable individual EEPROM emulation instances through the `sfp_i2c` utility.
5. Initialize DDM thresholds and calibration data using the correct hardware-specific specifications.
6. Preserve the original manufacturer identification instead of requiring the module to impersonate a different SFP transceiver.
7. Verify behavior after cold boots, software reboots, and physical reinsertion.
8. Document compatibility with managed Ethernet switches, including Cisco Catalyst devices.
9. Document supported firmware versions and recovery procedures.

These improvements should be implemented with hardware-specific detection rather than applied universally to all Lantiq Falcon-based modules.

## Links and References

### GPON documentation

* [Hack GPON](https://hack-gpon.org/)
* [Nokia G-010S-P hardware documentation](https://hack-gpon.org/ont-nokia-g-010s-p/)
* [Community-modified OpenWrt firmware](https://hack-gpon.org/firmware-right-com-cn/)

### Hardware and compatibility

* [Nokia G-010S-A Pin 6 Issue](https://rsaxvc.net/blog/2020/8/15/Nokia_G-010S-A_Pin_6_Issue.html)
* [BCM57810S 2.5 Gbps compatibility](https://www.dslreports.com/forum/r32230041-Internet-Bypassing-the-HH3K-up-to-2-5Gbps-using-a-BCM57810S-NIC)
* [iszo 2.5G SFP Port Transceiver Media Converter — Amazon](https://www.amazon.com/dp/B0C4JKSFW6)

### EEPROM and diagnostics

* [G-010S-P physical EEPROM A0 conflict and DDM fix — Hack GPON issue](https://github.com/hack-gpon/hack-gpon.github.io/issues?q=is%3Aissue+%22Physical+EEPROM+A0%22)
* [SourcePhotonics GPON optical transceiver datasheet — DS-8085 Rev. 02](https://s-f-p.ru/pdf/SPS-34-24T-HP-TDFO.pdf)

### Firmware development

* [Community firmware discussion on Right.com.cn](https://www.right.com.cn/forum/thread-8220173-1-1.html)

## Acknowledgements

Thanks to the original repository maintainers, firmware developers, hardware researchers, and the Hack GPON community for their work on documenting and improving GPON SFP modules.

The G-010S-P EEPROM conflict and DDM investigations were performed on physical Nokia / Alcatel-Lucent hardware using Cisco Catalyst 3560CX and 3560X switches in December 2026.

The goal of sharing these findings is to improve firmware compatibility for the entire community while preserving the original hardware identification and avoiding unnecessary EEPROM or firmware modifications.
