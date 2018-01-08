- [Supported Hardware](#supported-hardware)
- [Supported Peripheral Modules](#supported-peripheral-modules)
- [Setting Up the ARC HS Development Kit](#setting-up-the-arc-hs-development-kit)

------------------------------------------------------------------------

### Supported Hardware

The ARC HS Development Kit (HSDK) features an SoC from Synopsys featuring a quad-core ARC HS Processor (HS38x4) and integrated support for a rich set of peripherals including Ethernet, WiFi, Bluetooth, USB, I2C, SPI and UART. It is supported with tools and software necessary for Linux, RTOS and bare-metal applications development. Linux distributions can be built for the platform using standard build systems (buildroot, Yocto/OE, OpenWrt) while RTOS & bare metal applications can be developed using the embARC Open Software Platform (OSP).  I/O functionality can be extended using Digilent® Peripheral Modules (Pmods™), as well as Arduino Shields and mikrobus modules. 

#### Supported Peripheral Modules

The embARC OSP software includes drivers for the following Pmods for use with the embARC examples.

| PMOD Module Image | Description |
| -------------------- | -------------------- |
| [![PmodWiFi](images/TILE_PmodWiFi_150.jpg)](http://store.digilentinc.com/pmodwifi-wifi-interface-802-11g/) | Digilent® PmodWiFi - 802.11g WiFi Interface <br /> Adds IEEE 802.11G Wi-Fi communication support for embedded applications. |
| [![PmodRF2](images/TILE_PmodRF2_150.jpg)](http://store.digilentinc.com/pmod-rf2-ieee-802-15-rf-transceiver/) | Digilent PmodRF2 - IEEE 802.15.4 RF Transceiver <br /> Adds RF support for applications at data rates of 250kbps (IEEE 802.15) or 625 kbps (Turbo mode).  |
| [![Temperature-Sensor Pmod](images/TILE_PmodTMP_150.jpg)](http://store.digilentinc.com/pmod-tmp2-temperature-sensor/) | PmodTMP - Thermometer/thermostat <br /> Provides temperature measurements and standalone thermostat capability from -55º C to +125º C. |

**Note:** Some Digilent distributors may still ship the older PmodWifi 802.11b module, which is not supported with embARC software (no driver provided). To receive the supported 802.11g module, be sure to order your Pmods from [digilentinc.com](http://store.digilentinc.com/).

------------------------------------------------------------------------

### Setting Up the ARC HS Development Kit

#### 1. ARC HSDK components

The below figures show the placement of various components on HSDK.
 ![ARC HSDK components - Top](images/hsdk_components_top.png)

*ARC HSDK components - Top*

![ARC HSDK components - Bottom](images/hsdk_components_bottom.png)

*ARC HSDK components - Bottom*

#### 2. Connect Pmods

Connect the PmodWiFi and PmodRF2 as shown below.
![ARC HSDK Pmod Connections](images/hsdk_pmod_connection.png)

*ARC HSDK Pmod Connections*
