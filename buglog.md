2016-02-09
TLDR: Locks are important, and polling with indefinite timeout is not a good idea
DMASplitter is stable now!
A few big problems that were fixed: (1) waitInterrupt can have a timeout. Some subtle timing between the FPGA's assertInterrupt and the driver causes the interrupts to not show up at poll() sometimes. (2) locks around writeWord. (Speaking of which, locks around readWord should be added) Without locks, io_wbudget became inconsistent and writes will stall indefinitely