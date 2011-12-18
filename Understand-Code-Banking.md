When building an image without banking, things are very straightforward. If your image is too large (> 64KB), the linker will throw an error.

However, when building images with banking, the linker is somewhat oblivious. It can not detect bank overflows - this is your responsibility. When the build finishes, you will see some informative output, aiming to help you detect image anomalies before programming your device with a potentially broken firmware.

More information about code banking can be found in:

 * The [[SDCC manual|http://sdcc.sourceforge.net/doc/sdccman.pdf]]. Look for the section entitled 'Bankswitching'.
 * Section 2.2.2 'CPU Memory Space' of the 'CC253x/4x User Guide (Rev. B)' (Literature Number: SWRU191B April 2009–Revised September 2010)
 * Section 11.2.2 'CPU Memory Space' of the 'CC2430 Data Sheet (rev. 2.1)' (Literature Number: SWRS036F)


## Code Segment Sizes and memory footprint

The very last output of your build will look something like that:

```console
	Report
	===============
	Code footprint:
	Area                                Addr        Size          Decimal
	----------------------------------  --------    --------      --------
	HOME,CSEG,CONST,XINIT,GS*           00000000    00007FF5 =       32757. bytes (REL,CON,CODE)
	BANK1                               00018000    00007FFC =       32764. bytes (REL,CON,CODE)
	BANK2                               00028000    00007FF9 =       32761. bytes (REL,CON,CODE)
	BANK3                               00038000    0000472C =       18220. bytes (REL,CON,CODE)
	Other memory:
		 Name             Start    End      Size     Max     
		 ---------------- -------- -------- -------- --------
		 PAGED EXT. RAM                         0      256   
		 EXTERNAL RAM     0x0000   0x14a9    5290     7936   
		 ROM/EPROM/FLASH  0x0000   0x3c72b  116502   262144  
```

This makes it possible to spot BANK overflows and other problems at a glance:

 * The value listed under `Decimal` for all code segments must be lower than 32768.
 * For Sensinode devices, the value for BANK3 must be lower than 30720.

## Automatic Bank Allocation

Both ports use an automatic bank allocator. When building images with SDCC banking, the allocator will automatically meet the segment size requirements discussed in the previous section. The only thing you have to make sure is that if you write a new interrupt service routine, you must tell the allocator that it must reside in the HOME bank. There are two ways you can achieve this:

 * Name your file with an intr.c suffix. For example `foo_intr.c` or `bar-intr.c`. When the allocator encounters a filename ending in `intr.c`, it will automatically assign the file to the HOME bank.
 * If you want to give a different name to your file (e.g. `foo.c`) then add a line to the `segment.rules` file in your CPU dir. The line should be: `HOME foo.c`

If you don't write new ISRs then you don't need to worry about anything.

When the allocator runs, it will throw the following output (numbers will obviously vary between builds):

```console
	Bank Allocation
	===============
	python ../../../cpu/cc253x/bank-alloc.py client obj_cc2530dk/segment.rules 
	Total Size = 116502 bytes (101779 bankable, 2664 user-allocated, 12059 const+libs)
	Preallocations: HOME=14723
	Bin-Packing results (target allocation):
	Segment - max - alloc
	  HOME   32768  32757
	  BANK1  32768  32764
	  BANK2  32768  32761
	  BANK3  32768  18220
```

The line starting with `Preallocations` lists the number of bytes that can not or may not be moved around. For example, standard libraries and files containing ISRs must reside in the HOME segment. The lines following `Segment - max - alloc` are of high importance. The last column will list how many bytes should be in each segment after the build is finished. The values listed here MUST be identical to the values reported under `Decimal` at the end of the build output. Compare the target allocation listed above with the final segment sizes at the start of this article and see how the respective values are exact matches.

If you spot any differences, make sure you have followed the instructions on how to build SDCC. If you are confident that your SDCC is patched and you are still getting differences, you are likely looking at a bug in the allocator. Please contact me with details.