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

### Memory Map (incomplete)
|Start Address|End Address|Name|
|-------------|-----------|----|
|0x08000000|0x0801FFFF|Flash|
|0x08080000|0x080807FF|EEPROM (unused?)|
|0x1FF00000|0x1FF00FFF|System (e.g. STM bootloader)|
|0x20000000|0x200027FF|RAM|

### Mapping the Firmware Image into the address space

The DK2 firmware needs to be mapped into the address range `0x08004000`-`0x0801FFFF`.
It contains an standard ARM interrupt vector table in `0x08004000`-`0x080040F3` directly followed by code (and data).

Since the interrupt vector table must reside at `0x08000000` (aliased to `0x00000000`) at power-up there must be 
another interrupt vector table and code in the lower part of the flash memory (`0x08000000`-`0x08003FFF`).
This memory range is however not included in the firmware file and is **probably** some factory pre-loaded USB bootloader that jumps to the address stored in `0x08004004` (reset interrupt).
The firmware code then corrects the interrupt vector table offset register of the ARM core to point to `0x08004000`.

The interrupt vectors have their first bit set to 1 to signal that the handler function uses the "Thumb" instruction set. If your disassembler doesn't handle this you will need to subtract 1 from all non-zero interrupt vectors.
The first 4 bytes are not an interrupt vector! They are the initial value of the stack pointer (top of stack).