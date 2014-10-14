# Oculus Firmware File Format
All numbers are stored in Little-Endian byte order (LSB first).

## Firmware File Structure

|Offset|Type|Description|Value|
|------|----|-----------|-----|
|0x00|char[4]|Signature|"OVRF"|
|0x04|uint32|CRC32 of range [0x08..0x16]||
|0x08|uint8|Unknown (ignored)|0|
|0x09|uint16|USB Vendor ID|10291|
|0x0B|uint16|USB Product ID|33 (DK2)|
|0x0D|uint16|Firmware Version|e.g. 0x0212 for v2.12|
|0x0F|uint32|File Size (bytes)||
|0x13|uint32|Number of Memory Images|1 (DK2)|
|0x17||Memory Images (back to back)||

## Memory Image Structure

|Offset|Type|Description|Value|
|------|----|-----------|-----|
|0x00|uint32|CRC32 of range [0x04..endOfImageData]||
|0x04|uint8|UnknownA|1|
|0x05|uint8|UnknownB|0|
|0x06|uint32|Image Data Length (bytes)||
|0x0A||Image Data||

## DK2 HMD Firmware Infos

### Incomplete Memory Map
|Start Address|End Address|Name|
|-------------|-----------|----|
|0x08000000|0x0801FFFF|Flash|
|0x08080000|0x080807FF|EEPROM (unused?)|
|0x1FF00000|0x1FF00FFF|System (e.g. STM bootloader)|
|0x20000000|0x200027FF|RAM|

### Mapping the Firmware Image into the address space

The DK2 image needs to be mapped into the Flash section:

|Image Start|Image End|Memory Start|Memory End|Description|
|-----------|---------|------------|----------|-----------|
|0x00|0xF3|0x08000000|0x080000F3|Interrupt Vector Table|
|0xF4|0x1BFFF|0x080040F4|0x0801FFFF|Code and Data|

The file format doesn't specify this info for some reason so I had to manually align the interrupt vectors with the corresponding handler functions.

The interrupt vectors have their one bit set to signal that the handler function uses the "Thumb" instruction set. If your disassembler doesn't handle this you will need to subtract 1 from all non-zero interrupt vectors.
The first 4 bytes are not an interrupt vector! They are the initial value of the stack pointer (top of stack).