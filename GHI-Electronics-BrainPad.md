The GHI Electronics BrainPad is sold here : https://www.ghielectronics.com/catalog/product/536

GHI Electronics maintains a support and curriculum page here : https://www.ghielectronics.com/support/brainpad

And there is a very helpful community of users on their forum for education : https://www.ghielectronics.com/community/forum/board?id=37

The current BrainPad software loaded onto the board by GHI Electronics does not support using the Debug/Deploy port for serial communication, and Scratch requires a serial connection to the board.  For that reason, you must either purchase a USB-to-Serial expansion board like this one : http://www.mikroe.com/click/ftdi/ or use an FTDI 'octopus' cable or create a custom cable for a Gadgeteer USB adapter. The Mikro Click adapter is the easiest to use, but if you use an FTDI 'octopus' cable, you should only connect the GND, RX and TX connections to the BrainPad. Be sure to use a 3.3v FTDI cable.

Note that when using a USB adapter of any kind, you still need to leave the debug/deploy port connected to your computer (or USB power supply) because this is where the BrainPad gets it's power.

We are hopeful that GHI will update their firmware to support dual use of the main USB port in the near future, which will make working with Scratch much easier.

