# # Phase 1 - Tooling, basic bringup
The goal of Phase 1 is to be able to reliably execute software on the FPS, and get the results back out.

Tooling work to be done:
* * A Data General Eclipse assembler
* * A resident monitor, written for an Eclipse, to drive the FPS
* * An FPS assembler
* * An FPS floating point format transcoder

Tests to be run:
?

Exit criteria:
Use the tooling we develop to run a Fast Fourier Transform, to prove out the tooling, and validate the math hardware of the FPS is working.

# # Phase 2 - 4219 DMA
During Phase 2, we will bring up the DMA interface.

Tooling work to be done:
* * A loader for the Data General Eclipse (may be standalone)
* * (optional at this stage, but helpful) Augment the FPS assembler to output linkable units, and write a linker

Tests to be run:
?

Exit criteria:
Repeat the FFT test from above, but using the loader to DMA both code and data into the AP, as opposed to loading byte-by-byte using the front panel.

* * Phase 3 - Formatter
Exit criteria:
Repeat the FFT test from above, but use the formatter to convert the output into Data General native floats.

* * Phase 4 - Burst mode controller
Exit criteria:
Repeat the FFT test from above, but use the BMC to push the data to the AP.

* * Phase 5 - Page Selection
Exit criteria:
A more advanced test shall be developed, to make use of the additional memory.

* * Phase 6 - RDCP DMA
Exit criteria:
Repeat the DMA test, but using the RDCP boardset.

* * Phase 7 - XP22
Exit criteria:
Code can run on the XP22.

* * Phase 8 - Fortran
Tooling work to be done:
* * A Fortran compiler for the AP

Exit critera:
We can run a whetstone performance test.

* * Phase 9 - OS
Exit criteria:
SUPER-100 runs, and we can interact with it.