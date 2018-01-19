- [Supported Hardware](#supported-hardware)
- [Supported Peripheral Modules](#supported-peripheral-modules)
- [Setting Up the ARC HS Development Kit](#setting-up-the-arc-hs-development-kit)
- [Compatibility Matrix for embARC Examples](#compatibility-matrix-for-embarc-examples)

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

#### 3. Configure DIP Switches

The HSDK boot switches are shown below. There are multiple configurations, such as boot mirror, boot image location, boot start mode, core selection and multi-core mode. For example, the configurations in the following picture are boot image location: 0x1 (internal ROM), boot start mode: generate cpu_start autonomously after reset, core selection: 0x0 (HS38X4_0), and multi-core mode: 0x0 (signal-core). For complete HSDK information, see the *HS Development Kit User's Guide* provided with the HSDK.
![ARC HSDK DIP Switch Settings](images/hsdk_dip_settings.png)

*ARC HSDK DIP Switch Settings*

#### 4. Connect HSDK to Development Host

1. Connect USB cable to the HSDK mini-USB connector and to the USB port on your development host. If using the Ashling Opella-XD for ARC Debug Probe or Digilent JTAG-HS2 Probe, connect it to the right connector. 
2. Connect the power supply to the board and to the power outlet.
3. Install the Digilent Adept software from [Digilent Adept 2 Website](http://store.digilentinc.com/digilent-adept-2-download-only/).
![ARC HSDK Debug Interface](images/hsdk_debug_interface.png)

*ARC HSDK Debug Interface*

#### 5. Set Up Serial Terminal Connection to HSDK

You can use any terminal emulation program to view UART output from the EMSK. The USB connection provides both the debug channel and RS232 transport. The PC chooses an available COM port when the USB cable is connected.

This section provides instructions for [Tera Term](http://ttssh2.osdn.jp/index.html.en). An alternative is [PuTTY](http://www.putty.org).

##### a. Determine Which COM Port the HSDK Is Using

- Open the Windows **Control Panel** and select **Device Manager**.
- Expand **Ports (COM and LPT)** in the list and select **USB Serial Port (COM x)**.
- Note the COM port number.
     For example, in the following image, the HSDK is using COM4. \
     ![Determining COM Port Number](images/com_4.png)

##### b. Configure Tera Term

- If it is not already installed, download [Tera Term](http://ttssh2.osdn.jp/index.html.en).
- Launch Tera Term. Select **Serial** in **Setup**. Choose the appropriate COM port string in **Port** and `115200` in **Baud rate**. Click **OK** to set the port configuration.
- Enter `115200` under Speed.
- You can optionally save your settings so they can be easily retrieved.
- Select **New connection** in **File** and choose the appropriate COM in **Serial**. 
  ![Tera Term Configuration](images/teraterm_config.png)

#### 6. Test the Serial Output

- Press the "RESET" button on the HSDK board to reset the board.
- Confirm that you can see the header and self-test message printed to the console. \
  ![Board Self-Test](images/hsdk_selftest.png)

------------------------------------------------------------------------

### Compatibility Matrix for embARC Examples

Please see the examples applicable to HSDK in [embARC Compatibility Matrix](http://embarc.org/embarc_osp/doc/embARC_Document/html/page_example_compatibility_matrix.html).