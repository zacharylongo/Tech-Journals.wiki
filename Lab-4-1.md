# 4-1: Console Access Mini-lab

To access a Cisco Switch's console, there are several requirements:

* Serial cable
* PuTTy or a similar terminal emulation program.


***
Once booted, you should be able to plug the serial cable into the switch and PC. After this, boot your desired terminal emulator.
* Set connection type to Serial
* Set the COM port to the correct port according to your device manager

**To clear a config...**
* Elevate to privileged EXEC mode
* Type: write **erase**
* Do not save any prior configuration
* After the command successfully runs, type ****reload****