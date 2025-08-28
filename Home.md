Welcome to the ximera-xmr1020-mainboard-by-sporniket wiki!

> DRAFT

**TOC**

```
1. ........General service manual
1.1. ........Introduction
1.2. ........Theroy of operation
1.2.1 .........Main system
1.2.2 .........The "Media" subsystem
1.2.3 .........Orchestration
```

# General service manual

## Introduction

## Theory of operation

### Main system

#### The microprocessing unit

> known as Motorola MC68HC000

#### The "Director" unit

> a CPLD that coordinates all the sub-systems

#### The "Media" unit

> a FPGA module tasked with : "ST-RAM" memory, audio, video, hid, midi, and IDE interface.

#### The Multi-Function Peripheral

> known as Motorola MC68901

#### The "TOS ROM"

> Actually a flash memory hosting the operating system : EmuTOS

#### The "Mega Bus" port

> The extension port of the Atari Mega ST

#### The "Cartridge ROM" port

> a female header meant to host an adapter to plug original cartridges

### The "Media" subsystem

The _Media_ unit manage a handful of peripherals. It is enabled by the _Director_, and it sends back some Interruption ReQuests.

#### The "ST-RAM"

> 6 or 8 MiB of RAM and video RAM

#### The Video processor

> The capabilities to generate HDMI/DVI frames

The Video processor store the actual video frame in the ST-RAM, in a format depending on the video mode.

All the video modes of the STe are availables, (WISH) and some other mode with more capabilities (definitions, color representation and constraints).

The video signal is output through the HDMI looking port.

#### The Audio subsystem

> The PSG and DMA sound

There are 2 audio processors : 

* (WISH) A Programmable Sound Generator (PSG) compatible with the Yamaha YM-2149, and with activable added capabilities.
* (WISH) A Direct Memory Access digital sound rendering at 50/25/12.5/6.25 kHz, mono and stereo

#### The HID subsystem

> either IKBD or USB HID support

#### The MIDI subsystem

> Because what is an Atari ST without hardware MIDI support ?

#### RS-232 control signals

> Because original Atari ST relies on the PSG GPIOs to emit 2 signals to the RS-232 driver...

#### The IDE port

> The only supported mass storage 

### Orchestration

#### Interrupt priorities

##### Microprocessor interrupts

The Interrupt signal bus (`/IPL[0..2]`) of the _MicroProcessing Unit_ is driven by the _Director_. The actual interrupts that it will recieve are the following, in decreasing priority order (on a logic analyzer, the actual priority value will be the bitwise inverted value because the bus is active low, e.g. priority level 7 will be send as NOT(7) = 0)

* 7 : Interrupt level 7 from the Mega Bus extension
* 6 : MFP interrupts
* 5 : Interrupt level 5 from the Mega Bus extension
* 4 : VSYNC interrupts
* 3 : Interrupt level 3 from the Mega Bus extension
* 2 : HSYNC interrupts
* 1 : N/A - RESERVED
* 0 : N/A - RESERVED

##### MFP interrupts

When the MFP emit an interrupt, it is further interpreted between 16 auto-vectored interrupts, and others (non auto-vectored) interrupts.

> explain the process, see profibuch, mfp and mcu datasheets.

> especially, explain the source of a particular interrupt (e.g. how HID and MIDI IRQs from the _Media_ unit are converted into ACIA IRQs sent to the MFP)

###### Auto-vectored interrupts

> todo...

###### Other interrupts

> todo...