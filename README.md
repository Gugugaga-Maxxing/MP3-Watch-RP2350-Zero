# MP3-Watch-RP2350-Zero

A digital watch that plays music from a microSD card, built around the RP2350 Zero Microcontroller and a custom PCB in KiCad 10.

#Status

Work in progress — schematic capture (nearly complete).

The core schematic blocks—microcontroller, audio DAC, real-time clock, microSD card interface, and single-cell lithium battery charging and protection—are in place. switches are the remaining schematic block before moving to PCB layout and Gerber generation. This repository is not yet ready for final build review.

#Hardware Overview

• Microcontroller: RP2350-Zero

• Audio DAC: TI PCM5102A (32-bit I2S DAC, internal PLL mode, stereo line-level output filter to a 3.5 mm jack)

• Real-Time Clock: NXP PCF8563T with a 32.768 kHz crystal and backup power path

• Storage: Bare microSD socket wired on hardware SPI1

• Power & Charging: 1S lithium battery charging and protection using TP4056, DW01A, and FS8205A over USB-C (5.1 kΩ CC pull-downs), regulated down to 3.3 V for logic and audio

• Display: SPI TFT display

• Inputs: Control switches (in progress)

#Plan/Goals for the project

Part 1 - Hardware:

  • [Y] Core schematic sheets (RP2350-Zero, PCM5102A, PCF8563T, microSD, TP4056/DW01A/FS8205A power stage)
  
  • [ ] Add control switches to schematic and pass KiCad ERC
  
  • [ ] Assign footprints and complete PCB layout (pass KiCad DRC)
  
  • [ ] Export schematic PDF, BOM, and Gerber fabrication files
  
Part 2 - Software:

  • [ ] Code the basic functions such as audio playback , file browsing, displaying time ect.
  
  • [ ] Add the gui features such as home screen , playback menu, sleep menu/standby menu.
  
  • [ ] Simulate and test the final firmware code
  

#Opening the Design Files

1. Install KiCad 10.
   
2. Open the project file (.kicad_pro) inside hardware/kicad/ to browse the schematic sheets.
