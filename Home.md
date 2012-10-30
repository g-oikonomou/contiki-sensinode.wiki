This repository hosts two ports of the [Contiki](http://www.contiki-os.org/) Embedded Operating System.

* [Loughborough University's Sensinode/cc2430 port](http://nets-www.lboro.ac.uk/george/contiki-sensinode/index.htm). This port actively supports N601 NanoRouters and N740 NanoSensors. Support for older models (e.g. N711) is also there but may be bugged.
* A port for the Texas Instruments cc2530 Development Kit. This currently supports SmartRF 05 Eval. Board revision 1.8 with a cc2530 evaluation module. Support for cc2531 USB sticks is imminent.

The port for cc2530 devices would have been impossible without direct support from TI who provided the kit. Many thanks to them.

Both ports boast support for uIPv6 with RPL. All those devices are equipped with TI/Chipcon SoCs. The micros on the cc2430 and cc2530 are both 8051 derivatives, so we use the Small Device C Compiler to build embedded images. Both ports provide solid support for code banking with SDCC, allowing us to build images with a code size of up to 128KB for the sensinodes and 256KB for cc2530s.

If you are doing academic work and you wish to reference our work, [this is the paper](http://www.spd.gr/bibtexbrowser.php?key=Oikonomou-2011-2-pwsn&bib=geo.bib%253Bauthors.bib) to cite:

> George Oikonomou and Iain Phillips, "[Experiences from Porting the Contiki Operating System to a Popular Hardware Platform](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=5982222)," in Proc. 2011 International Conference on Distributed Computing in Sensor Systems and Workshops (DCOSS), Barcelona, Spain, June 2011.

## Branches
This repository hosts the following branches:

 * **master**: This tracks master from the [contiki-os/contiki](https://github.com/contiki-os/contiki).
 * **cc-ports**: Branch hosting all ports for cc2x30-based devices. This includes cc2530 and Sensinode. This is the default branch. 
 * **sensinode**: Sensinode port (Former default branch. Once branch cc-ports goes live, this one will freeze)
 * **cc2530**: cc2530 port (Once branch cc-ports goes live, this one will freeze)

The repository also hosts branch **uip6-mcast**. This implementation extends Contiki's uIPv6 engine to provide multicast support.

## Driver Status
The following drivers have been implemented and tested:

### Sensinode

* UART
* cc2430 RF
* LEDs
* Contiki Clock uses the Sleep Timer on the SoC
* Contiki rtimers use Timer 1 on the SoC
* Watchdog timer in watchdog mode
* H/W RNG
* ADC for the builtin sensors: VDD and Temperature

### N740 NanoSensors
* Buttons
* ADC for additional sensors: 3-axis Accelerometer, Light Sensor, Battery Sensor
* Numonyx M25P16 serial flash
 
### cc2530

* UART
* cc2530 RF
* Contiki Clock uses the Sleep Timer on the SoC
* Contiki rtimers use Timer 1 on the SoC
* Watchdog timer in watchdog mode
* H/W RNG
* ADC for the builtin sensors: VDD and Temperature

### SmartRF EB
* Button 1
* LEDs [1-3]

### cc2531 USB Dongle
 * Button 1
 * LEDs 1 & 2

## How you can Help
If you want to contribute to this porting effort, here's a list of things you might want to look into:

* Testing and bug reporting
* cc2530 Drivers:
  * SmartRF LCD
  * SmartRF joystick
  * SmartRF serial flash

The best way to contribute code is by putting it in a public repository, somewhere I can fetch from. Then send me an e-mail with repo and branch details.

[Next: Prepare your system](wiki/Prepare-your-System)
