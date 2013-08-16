This repository hosts two ports of the [Contiki](http://www.contiki-os.org/) Embedded Operating System.

* [Loughborough University's Sensinode/cc2430 port](http://nets-www.lboro.ac.uk/george/contiki-sensinode/index.htm). This port actively supports N601 NanoRouters and N740 NanoSensors. Support for older models (e.g. N711) is also there but may be bugged.
* A port for the Texas Instruments cc2530 Development Kit. This currently supports SmartRF 05 Eval. Board revision 1.8 with a cc2530 evaluation module and the cc2531 USB dongle.

The port for cc2530 devices would have been impossible without direct support from TI who provided the kit. Many thanks to them.

Both ports boast support for uIPv6 with RPL. All those devices are equipped with TI SoCs. The micros on the cc2430 and cc2530 are both 8051 derivatives, so we use the Small Device C Compiler to build embedded images. Both ports provide solid support for code banking with SDCC, allowing us to build images with a code size of up to 128KB for the sensinodes and 256KB for cc2530s.

If you are doing academic work and you wish to reference our work, [this is the paper](http://www.spd.gr/bibtexbrowser.php?key=Oikonomou-2011-2-pwsn&bib=geo.bib%253Bauthors.bib) to cite:

> George Oikonomou and Iain Phillips, "[Experiences from Porting the Contiki Operating System to a Popular Hardware Platform](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=5982222)," in Proc. 2011 International Conference on Distributed Computing in Sensor Systems and Workshops (DCOSS), Barcelona, Spain, June 2011.

## Branches
This repository hosts the following branches:

 * **master**: This tracks master from the [contiki-os/contiki](https://github.com/contiki-os/contiki).
 * **cc-ports**: Branch hosting all ports for cc2x30-based devices. This includes cc2530 and Sensinode. This is the default branch. 
 * **sensinode**: Sensinode port (Former default branch. Once branch cc-ports goes live, this one will freeze)
 * **cc2530**: cc2530 port (Once branch cc-ports goes live, this one will freeze)

The repository also hosts branches **uip6-mcast** and **mcast-forward**. These branches both host an implementation which extends Contiki's uIPv6 engine to provide multicast support. It's fundamentally the same implementation but one of them is a slightly newer version.

More details can be found in the official [contiki wiki](https://github.com/contiki-os/contiki/wiki/8051-Based-Platforms)