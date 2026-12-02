# Custom MIDI DJ Controller

A custom USB MIDI DJ controller inspired by the Pioneer DDJ-FLX2, designed to interface with Rekordbox using an Arduino Micro. The project includes embedded firmware, digital and analog input expansion, and a custom PCB designed in KiCad.

## Project Objectives

- Develop a two-deck USB MIDI controller compatible with Rekordbox.
- Expand microcontroller I/O to accommodate buttons, performance pads, potentiometers, faders, and rotary encoders.
- Design a custom PCB integrating the controller's digital and analog circuitry.
- Implement MIDI messages for playback, mixing, effects, and track navigation.

## Hardware Architecture

| Component | Function |
|---|---|
| Arduino Micro (ATmega32U4) | Microcontroller and native USB MIDI interface |
| MCP23017 (2x) | I2C digital GPIO expansion |
| 74HC4067 (2x) | Analog input multiplexing |
| Bourns ECW0J | Jog wheel rotary encoders |
| Bourns PEC11R | Track browsing and selection |
| 10 k linear potentiometers | EQ, volume, and mixing controls |
| Mechanical switches | Playback controls and performance pads |

## System Design

The controller uses two MCP23017 GPIO expanders connected through a shared I2C bus to read digital inputs. Two 16-channel analog multiplexers allow the Arduino to sample multiple potentiometers and faders using a limited number of ADC inputs.

The Arduino processes these inputs and translates them into USB MIDI messages for Rekordbox.

## PCB Design

The PCB is designed in KiCad using hierarchical schematics to separate the analog inputs, digital inputs, rotary encoders, LEDs, and microcontroller connections.

Custom footprints were developed for components without suitable existing KiCad footprints using manufacturer mechanical drawings.

## Software

- Arduino C/C++
- MIDIUSB library
- I2C communication
- Digital input debouncing
- Analog input sampling
- Rotary encoder decoding
- MIDI control mapping

## Tools

KiCad, Arduino IDE, Rekordbox, Git

## Author

Harrison Lin