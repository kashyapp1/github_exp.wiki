# AXI Protocol Overview:

AMBA (Advanced Microcontroller Bus Architecture) is open standard for communication and management of the functional blocks in SoC, provide different on chip communication protocols like CHI (Coherence Hub Interface), AXI (Advanced eXtensible Interface), ACE (Advanced Coherency Extension), AHB ( Advanced High Performance Bus), APB (Advanced Peripheral Bus) developed by ARM (Advanced RISC Machine ) . Flexibility of AMBA protocols is IP reuse for different SoC designs with different area, power and performance requirements.

As the AMBA protocols are widely used open standards which ensures compatibility between IPs of different suppliers for the SoC , with compatibility it enables low friction integration and reuse of IP which catalyse the faster time to market. The AMBA AXI protocol specification is defined to implement a high frequency, high bandwidth interface across a wide variety of applications in embedded, automotive and cellphones. It does not require complex bridge implementation for different peripheral devices. The AXI protocol includes some new features which extend previous versions and is compatible to complement CHI.

There are 3 types of AXI4-Interfaces (AMBA 4.0):

AXI4 (Full AXI4): For high-performance memory-mapped requirements.  
AXI4-Lite: For simple, low-throughput memory-mapped communication (for example, to and from control and status registers).  
AXI4-Stream: For high-speed streaming data. 

# Why AXI Required?

* Read & write can have variables latencies.
* Write address & data can be sen tat different times.
* Read & Write might not be issuable every cycle  

# AXI Protocol Features:

The key features of the AXI protocol are:
 * separate address/control and data phases
 * support for unaligned data transfers, using byte strobes
 * uses burst-based transactions with only the start address issued
 * separate read and write data channels, that can provide low-cost Direct Memory Access (DMA)
 * support for issuing multiple outstanding addresses
 * support for out-of-order transaction completion
 * permits easy addition of register stages to provide timing closure.






