With SDCC in place, you can now start using Contiki for your devices.

### Clone this repo
`git clone git://github.com/g-oikonomou/contiki-sensinode.git`

### Switch to the correct branch
Make sure you have switched to the correct branch:
`git checkout cc-ports`

### Build an example
Some existing examples can be found in `examples/sensinode` and in `examples/cc2530dk`. cd into the directory of your choice and run `make`.

### Flash your hardware
The build will produce a bunch of firmware images in intel hex format (.ihx, .hex, .sensinode or .cc2530dk). They can be used to program your devices:

* If you are using the sensinode nano USB programmer, use the file with a .ihx extension. You should only use NanoUSB on windows or Cygwin! On Linux, NanoUSB does not support fast mode and it will take ages to upload the image.
* If you are using TI's Flash Programmer, use the file with a .hex extension
* If you are using Elprotronic FlashPro-CC (or GangPro-CC), use the .hex. You may have to tick the `32KB Bank Placement Code`

[[Next: Understand Code Banking|Understand-Code-Banking]]