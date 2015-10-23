Scan-o-Matic uses SANE to perform the actual scans. Have your scanner connected and turned on.

# Default installation of SANE

First try to install sane using the [default installation](https://help.ubuntu.com/community/sane), the first step only needed.

## Verify that scanner works

Verify that SANE detects your scanner by first typing

`sane-find-scanner`

This outputs a whole lot of stuff, but if you find a row looking like:

`found USB scanner (vendor=0x04b8, product=0x0151) at libusb:001:003`

Then that's your Epson (vendor=0x04b8) scanner. Product version and the libusb-thing may vary.

Second try:

`scanimage -L`

Which should output something like:

```
device `epson2:libusb:001:003' is a Epson GT-X980 flatbed scanner
```

Again details may vary depending on what model of scanner you use and what usb it got assigned to.
If you got such output SANE is now working.

If it doesn't try `sudo scanimage -L` and see if that works

## Only `sudo scanimage -L` works

You need to add a udev rule

`sudo gedit /lib/udev/rules.d/40-libsane.rules`

Find the lines that say:

```
# Epson V700 | Epson V750 | Epson GT-X900                                                             
# Epson Perfection V700 Photo | Epson Perfection V750 Photo                                           
ATTRS{idVendor}=="04b8", ATTRS{idProduct}=="012c", ENV{libsane_matched}="yes"
```

And after that add

```
# Epson V800 | GT-X980                                                                                
ATTRS{idVendor}=="04b8", ATTRS{idProduct}=="0151", ENV{libsane_matched}="yes"
```

Save and exit. You need to shut down and restart the scanner (and potentially reboot the computer). Then try `scanimage -L` again.

## `scanimage` wont list the scanner no matter what I do.

Try updating to the most recent version of SANE following [the instruction about compiling SANE from source](https://help.ubuntu.com/community/CompileSaneFromSource). You only need the `epson2` back-end for the purpose of Scan-o-Matic.

You might still need to fix the udev-rules according the the previous instructions once installed.


# Configuring Scan-o-Matic


Scan-o-Matic will by default assume all scanner to be Epson V700.

*Instructions on how to configure Scan-o-Matic for different scanner models comming soon*