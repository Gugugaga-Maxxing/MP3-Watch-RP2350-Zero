# MP3-Watch-RP2350-Zero

A digital watch that plays music from a microSD card, built around the RP2350 Zero Microcontroller and a custom PCB in KiCad 10.

<img width="70%" height="70%" alt="6" src="https://github.com/user-attachments/assets/fd3f865b-299a-4cc6-b2c8-39282b0e7a96" />

# Status
> [!NOTE]
> Work in progress: still deciding between tactile buttons, a rotary encoder, or a thumbwheel potentiometer,(please message me on stack (@Minepro__) or comment you opinion on which is better here
> 

Work in progress — schematic (nearly complete,i have to add an input source).
<img width="1290" height="913" alt="image" src="https://github.com/user-attachments/assets/3640767c-cab1-49aa-8ad3-f7cec5bbc440" />

The core schematic blocks—microcontroller, audio DAC, real-time clock, microSD card interface, and single-cell lithium battery charging and protection—are in place. switches are the remaining schematic block before moving to PCB layout and Gerber generation. This repository is still a work in progress

# Hardware Overview

• Microcontroller: RP2350-Zero

• Audio DAC: PCM5102A (32-bit I2S DAC, internal PLL mode, stereo line-level output filter to a 3.5 mm jack)

• Real-Time Clock: NXP PCF8563T with a 32.768 kHz crystal and backup power path

• Storage: Bare microSD socket wired on hardware SPI

• Power & Charging: 1S lithium battery charging and protection using TP4056, DW01A, and FS8205A over USB-C (5.1 kΩ CC pull-downs), regulated down to 3.3 V for logic and audio

• Display: SPI TFT display

• Inputs: (in progress)

# Plan/Goals for the project

Part 1 - Hardware:

  - [X] Core schematic sheets (RP2350-Zero, PCM5102A, PCF8563T, microSD, TP4056/DW01A/FS8205A power stage)

      <img width="20%" height="20%" alt="image" src="https://github.com/user-attachments/assets/f3240a2c-027d-4e95-ad36-1166db425d18" />
      <img width="20%" height="20%" alt="image" src="https://github.com/user-attachments/assets/b1fb4679-5363-45cc-b924-92cba526dda8" />
      <img width="20%" height="20%" alt="image" src="https://github.com/user-attachments/assets/1cddc41f-16cf-4417-a3f6-5fe5c89b4476" />
      <img width="20%" height="20%" alt="image" src="https://github.com/user-attachments/assets/352a1314-73fc-49e2-b0b8-087b4fed8d6e" />
      <img width="20%" height="20%" alt="image" src="https://github.com/user-attachments/assets/a834a8fb-6a6a-4099-991b-21c7ec6feea1" />

  - [ ] Add inputs
  
  - [ ] Assign footprints
  
  - [ ] PCB layout
  
  - [ ] Export schematic PDF, BOM, and Gerber fabrication files
  
Part 2 - Software:

  - [ ] Code the basic functions such as audio playback , file browsing, displaying time ect.
  
  - [ ] Add the gui features such as home screen , playback menu, sleep menu/standby menu.

  - [ ] Add Input Controls
  
  - [ ] Simulate and test the final firmware code
  
# Opening the Design Files

1. Install KiCad 10.
   
2. Make sure you have the required extra parts installed from hardware/extra_parts
   
3. Open the project file (.kicad_pro) inside hardware/kicad to browse the schematic sheets.
