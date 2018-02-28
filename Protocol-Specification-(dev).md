General Information:
====================

THIS DOCUMENTATION IS NOT RELEVANT FOR STANDARD USERS OF PCIleech and PCILeech-FPGA

The documentation is only meaningful for developers of PCILeech and PCILeech FPGA.

Protocol Overview:
==================
PCILeech and PCILeech-FPGA uses the FTDI FT601 chip to communicate between PCILeech and the FPGA over USB3 (or lower).

For more information about FT601 please check out the [documentation at ftdichip.com](http://www.ftdichip.com/Products/ICs/FT600.html).

The communication is done in FT245 mode. The FT600 mode is not used.

Transmission between the FT601 and the FPGA is done in 32-bit chunks (DWORDs). Partial transmission of DWORDs are supported by the FT601 but not by PCILeech.

Data, transmitted and received, is defined as (4) different types in software, both when transmitting and receiving. For more information about how this is used please consult the Transmit Data and Receive Data sections below.

Data Types:
```
Binary   Hex   Description
  0000   0x0   PCIe TLP
  0001   0x1   PCIe CFG access
  0010   0x2   LOOPBACK
  0011   0x3   CMD to FPGA
```
In addition to the Data Type the two highest bits may be set for some Data Types. Please note special cases below:
```
Binary   Hex   Description
  0000   0x0   PCIe TLP DWORD DATA (not last DWORD in PCIe TLP)
  0100   0x4   PCIe TLP DWORD DATA (last DWORD in PCIe TLP)
  1111   0xf   No Data / Dummy DWORD DATA
```


Commands when using the CMD (0x3) data type:
```
Hex    Version   Description
0x01   1.0-      Request/Receive Device Bitstream MAJOR VERSION
0x02   1.0-      Request/Receive Device STATUS:
       1.0-1.0   bit 16 = PCIe Link Up
       2.0-      bit 17 = PCIe Reset
       2.1-      bit 18 = FTDI transfer strategy
0x03   2.0-      Request/Receive Device ID:
                 00 = SP605/FT601
                 01 = PCIeScreamer
                 02 = AC701/FT601
0x04   2.1-      Set FTDI transfer strategy:
                 0x00000000 = prioritize FT601 TX on FPGA (default)
                 0x00000001 = prioritize FT601 RX on FPGA
0x05   2.1-      Request/Receive Device Bitstream MINOR VERSION
```

Valid commands when using the CFG (0x1) data type:
```
Hex    Version   Description
TBD
```

Transmit Data (from PCILeech to FPGA):
======================================
Transmission, from PCILeech to FPGA, is done in 64-bit words (2 DWORD chunks), in which the 1st DWORD is the payload data and the 2nd DWORD is metadata.

Example:
`DD DD DD DD   NN ZZ UT MM` where: \
`DD DD DD DD` = DWORD payload data \
`MM` = MAGIC Value (0x77) always. \
`T` = Type of data, as described in general section. \
`U` = CFG number (if CFG type), otherwise no meaning. \
`NN` = CMD number (if CMD type), CFG additional data (if CFG type), otherwise no meaning. \
`ZZ` = CFG additional data (if CFG type), otherwise no meaning.

Receive Data (from FPGA to PCILeech):
=====================================

Receiving data, from the FPGA, is done in 256-bit words (8 DWORD chunks), in which the 1st DWORD is metadata/status and the following 7 DWORDs are data.

In addition to the standard 256-bit words dummy "keepalive" data may also be transmitted from the FPGA in single DWORDS. Dummy data is always transmitted at the beginning of a transmission and may never break up the standard 256-bit words received.

Example:
`SS SS SS ES DD DD DD DD  DD DD DD DD  DD DD DD DD  DD DD DD DD  DD DD DD DD  DD DD DD DD  DD DD DD DD` where: \
`DD DD DD DD` = DATA DWORD. \
`E` = Filler (0xE). \
`S` = 4-bit status corresponding to each data DWORD. Contains the TYPE of the data received. Examples: 0 = TLP, 4 = TLP LAST, 2 = LOOPBACK DATA, F = INVALID DATA. \
Please note that `SS SS SS ES` will load into a DWORD as `0xESSSSSSS` due to endianess.
