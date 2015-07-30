This firmware image is intended for the GHI Electronics BrainPad board.

# Operation
The current BrainPad .Net Micro Framework binaries from GHI do not support the use of the USB port as a serial port.  For that reason, you must use a serial adapter (preferably USB based) plugged into the BrainPad's expansion port. GHI has indicated that a future version of their binaries for the BrainPad will support using the main USB port. See the "Using Secondary Serial Port" section below for more information.

## Deploying New Firmware

When you reset your board, you will see a five second countdown. If you press the LEFT direction button during that countdown, the board will stay in "Deploy" mode and you can deploy new firmware to the board.  Because not all BrainPad boards support using the main USB port for Scratch, after the 5 second countdown, you will see one of two messages:

### "Using USB. Reset to deploy."
The BrainPad is using the main USB port on the BrainPad board to connect to the computer. You must press the reset button in the center of the directional buttons to reset the board, and then press the LEFT direction button during the five second countdown. When you see the message "Debug/Deploy Mode enabled", then you can use the Scratch Gateway to deploy new firmware.

### "Using secondary serial port"
The BrainPad firmware has failed to initialize the main USB port as a serial port. This is normal for the current GHI software for the BrainPad. The Scratch firmware for the BrainPad will fail over to using the secondary serial port located on the BrainPad's expansion port. You must attach a USB-to-serial adapter on the expansion port. You can use a Gadgeteer USB serial adapter and create your own cable, or purchase an FTDI click board : http://www.mikroe.com/click/ftdi/

You must leave the main USB cable plugged into your computer, because this is where the BrainPad gets its power supply. When running in this mode, you can deploy new firmware at any time, because the BrainPad's Debug/Deploy port remains active even while the Scratch firmware is running.

# Firmware Versions

[Version 1.2](#v12)

[Version 1.1](#v11)

# Version 1.2<a name="v12"></a>
## Known issues
none

# Version 1.1<a name="v11"></a>
## Known Issues
* Only button inputs are functional - this is a proof-of-concept image.  v1.2 will be fully functional.