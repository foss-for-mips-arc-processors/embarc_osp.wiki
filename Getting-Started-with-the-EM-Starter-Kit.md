- [Supported Hardware](#supported-hardware)
- [Supported Peripheral Modules](#supported-peripheral-modules)
- [Setting Up the ARC EM Starter Kit](#setting-up-the-arc-em-starter-kit)
- [Compatibility Matrix for embARC Examples](#compatibility-matrix-for-embarc-examples)

------------------------------------------------------------------------

### Supported Hardware

The ARC EM Starter Kit is an FPGA-based solution for rapid software development, code porting, software debugging, and profiling, preloaded with images for the ARC EM Family of processors. It can be extended using Digilent® Peripheral Modules (Pmods™).

#### Supported Versions

EMSK 1.1, 2.2 and 2.3 are supported.

For information on how to determine your EM Starter Kit version, see [Setting Up the ARC EM Starter Kit](#hwsetup).

#### Supported Peripheral Modules

The embARC Software includes drivers for the following Pmods for use with the embARC examples.

| PMOD Module Image | Description |
| -------------------- | -------------------- |
| [![PmodWiFi](images/TILE_PmodWiFi_150.jpg)](http://store.digilentinc.com/pmodwifi-wifi-interface-802-11g/) | Digilent® PmodWiFi - 802.11g WiFi Interface <br /> Adds IEEE 802.11G Wi-Fi communication support for embedded applications. |
| [![PmodRF2](images/TILE_PmodRF2_150.jpg)](http://store.digilentinc.com/pmod-rf2-ieee-802-15-rf-transceiver/) | Digilent PmodRF2 - IEEE 802.15.4 RF Transceiver <br /> Adds RF support for applications at data rates of 250kbps (IEEE 802.15) or 625 kbps (Turbo mode).  |
| [![Temperature-Sensor Pmod](images/TILE_PmodTMP_150.jpg)](http://store.digilentinc.com/pmod-tmp2-temperature-sensor/) | PmodTMP - Thermometer/thermostat <br /> Provides temperature measurements and standalone thermostat capability from -55º C to +125º C. |

**Note:** Some Digilent distributors may still ship the older PmodWifi 802.11b module, which is not supported with embARC software (no driver provided). To receive the supported 802.11g module, be sure to order your Pmods from [digilentinc.com](http://store.digilentinc.com/).

------------------------------------------------------------------------

### Setting Up the ARC EM Starter Kit

#### 1. Connect the Pmods

Connect the PmodWiFi, PmodRF2, and PmodTMP2 modules to the EMSK as shown:
 ![Pmod Connections](images/Pmods.png)

*Pmod Connections*

#### 2. Configure the DIP Switches

The EMSK has a bank of DIP switches labeled SW1 that you use for selecting a configuration.

To select ARC EM7D for EM Starter Kit 2.1 systems, set bit 2 to the ON position (down), and the others to OFF (up), as shown: \
 ![DIP Switch Settings for ARC EM7D](images/em6_dip.png)

*DIP Switch Settings for ARC EM7D*

For exact DIP switch settings for various ARC EM Starter Kit versions, refer to EM Starter Kit section in provided embARC documentation. For complete ARC EM Starter Kit information, see the *EM Starter Kit User's Guide* provided with the ARC EM Starter Kit.

#### 3. Connect the EMSK to the Development Host

1.  Connect the USB cable to connector J7 on the EMSK and to a spare USB port on your host. \
    ![Location of J7](images/j7.png)
2.  If using the Ashling Opella-XD for ARC Debug Probe, connect it to the J15 connector.
3.  Connect the power supply to the board and to the power outlet.
4.  Install the Digilent Adept software from [Digilent Adept 2 Website](http://store.digilentinc.com/digilent-adept-2-download-only/).

#### 4. Set Up Serial Terminal Connection to ARC EM Starter Kit

You can use any terminal emulation program to view UART output from the EMSK. The USB connection provides both the debug channel and RS232 transport. The PC chooses an available COM port when the USB cable is connected.

This section provides instructions for the PuTTY application; an open-source alternative is Tera Term.

##### a. Determine Which COM Port the EMSK is Using

- Open the Windows **Control Panel** and select **Device Manager**.
- Expand **Ports (COM and LPT)** in the list and select **USB Serial Port (COM x)**.
- Note the COM port number.
     For example, in the following image, the EMSK is using COM4. \
     ![Determining COM Port Number](images/com_4.png)

##### b. Configure PuTTY

- If it is not already installed, download PuTTY from [http://www.putty.org/](http://www.putty.org).
- Launch PuTTY. The **PuTTY Configuration** window appears.
- Select **Serial** under **Connection type** and enter the appropriate COM port string under **Serial line**.
- Enter `115200` under Speed.
- You can optionally save your settings so they can be easily retrieved every time PuTTY is launched.
- Click **Open** to open the console. \
  ![PuTTY Configuration Dialog](images/putty_config.png)

#### 5. Test the Serial Output

- Press the middle ("R"eset) button above the "ARC" label on the EMSK board to reset the board and run the self-test.
- Confirm that you can see the header and self-test message printed to the console. \
  ![Board Self-Test](images/selftest.png)

------------------------------------------------------------------------

### Compatibility Matrix for embARC Examples

Please see the examples applicable to EMSK in [embARC Compatibility Matrix](http://embarc.org/embarc_osp/doc/embARC_Document/html/page_example_compatibility_matrix.html).