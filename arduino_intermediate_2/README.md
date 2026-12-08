---
title: 'Arduino Intermediate Activity: Sound & Synthesizers'
---

# Welcome to the Synthesizer & Sound Physics Workshop!

This intermediate workshop bridges digital audio theory with embedded microcontroller programming. You will first explore how frequency, amplitude, wave interference, and envelopes shape sound in Audacity, and then program a Seeeduino Nano synthesizer PCB to play multi-note melodies and custom sequences.

# Required Materials

- 1x Seeeduino Nano
- 1x Custom Synthesizer PCB
- 1x USB-C to USB-A Cable
- 1x Speaker Cabinet
- Audacity installed
- Arduino IDE installed

*See below for Audacity installation instructions and Arduino IDE configuration instructions*

# Audacity Installation

[Audacity](https://www.audacityteam.org/download/) is a free and open-source DAW (digital audio workstation) which you will be using to explore the mathematics of sound waves. Click on the hyperlink to download the software from Audacity's website. Ensure that you are downloading the correct version for your operating system. **Choose the “Download without Muse Hub “option**.

# Arduino IDE Configuration

Since we will be using an Arduino compatible board rather than one directly from the manufacturer there will be a few extra configuration steps required. Ensure that you have the latest version of Arduino IDE downloaded. You can refer to [arduino_setup](../arduino_setup/README.md) for installation instructions.

Once installed open Arduino IDE and go to Files/Preferences. Alternatively you can use the shortcut Ctrl + , on windows or Cmd + , on Mac. 

Once the menu opens, look towards the bottom for the “Additional boards manager URLs” heading. Then, paste the following link in the field beside it: https://raw.githubusercontent.com/Seeed-Studio/Seeed_Platform/master/package_legacy_seeeduino_boards_index.json.

You can now press the “OK” button which will close the Preferences Menu. Wait for Arduino IDE to download the information from the link that you entered then restart the IDE.

Once you reopen Arduino IDE open the Boards Manager Pannel which can be found on the left-hand side of the IDE. Alternatively, use the shortcut Ctrl + Shift + B on Windows or Cmd + Shift + B on MacOS. Paste the following into the Boards Manager search bar: Seeeduino AVR. Now select “Install”. Once the installation is complete select the Seeeduino Nano by clicking Tools/Boards/Seeeduino AVR/Seeduino Nano at the top of the IDE.

Next, we must install the Mozzi library. Go to the library manager in Arduino IDE by clicking on the Library Icon on the left-hand menu in Arduino IDE. Alternativey, use the shortcut Ctrl + Shift + I on Windows or Cmd + Shift + I on MacOS. Type Mozzi Into the search bar and select install. This should default to the latest version of Mozzi but please make sure that version 1.1.0 is selected.

**The Arduino IDE will later ask you to update all the libraries, Do not update or this will alter the changes in the library you made.**

Since you will be dealing with a pre-designed printed circuit board (PCB) that has been made to work with Mozzi’s HiFi (high fidelity) mode we need to edit one of the files that’s part of the Mozzi Library. **If this step is not taken, then your synthesizer will not work properly**. These instructions will be the same for all operating systems, but the file location may be a little different. Currently for both MacOS and Windows 10/11 you will need to find the Arduino folder that by default is in your Documents folder regardless of operating system.

Open the following folder with the folder path: Documents/Arduino/libraries/Mozzi. Inside of the Mozzi Folder find the file named “mozzi_config.h”. Right click the file and select "open with". On windows select Notepad and on MacOS select TextEditor. Once in the file look for the highlighted code in the picture below.

![Mozzi_config.h block](assets/mozzi_config_block.png)

This code is a header file for Arduino C. The change we will need to make to the section is to edit the highlighted block to read as follows:

![Mozzi_config.h new block](assets/mozzi_config_new_block.png)

All we are doing is commenting out the previous mode which was STANDARD_PLUS, and uncommenting the HIFI mode which will allow our Mozzi program to behave correctly with the PCB you will be using. Save the change to the mozzi_config.h file and close the text editor that you used on your respective operating system.

# Table of Contents

This workshop is broken up into four core exercises and a final sequencer challenge.

1. [Synthesizer Architecture & Overview](00_overview.ipynb)
2. [Exercise 1: Sound Waves – Pitch, Amplitude & Beats](exercises/01_acoustic_physics/tutorial.ipynb)
3. [Exercise 2: Additive Synthesis & Envelopes](exercises/02_waveform_synthesis/tutorial.ipynb)
4. [Exercise 3: Hardware Diagnostics & Connection Check](exercises/03_hardware_assembly/tutorial.ipynb)
5. [Exercise 4: Programming Polyphony in SYNTH_BASE](exercises/04_synthizer_programming/tutorial.ipynb)
6. [Final Challenge: Custom Song Sequencer](song_sequencer/instructions.ipynb)

---
Next: [Synthesizer Architecture & Overview](00_overview.ipynb)