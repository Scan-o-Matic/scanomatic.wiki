Scan-o-Matic uses SANE to perform the actual scans. Have your scanner connected and turned on.

# Default installation of SANE

First try to install sane using the [default installation](https://help.ubuntu.com/community/sane), the first step of the instructions only needed. If you are having issues getting everything to work you should consider compiling the [latest version of SANE](https://help.ubuntu.com/community/CompileSaneFromSource). Note that if you only use Epson V700 and V800 scanners with the computer you can limit the back-ends to 'epson2' to save time (see relevant part of instructions).

## (1) Verify that scanner works

Make sure `scan-o-matic_server` and `scan-o-matic` aren't running. Then plug in and power up all scanners.

Verify that SANE detects your scanner by first typing

`sane-find-scanner`

This outputs a whole lot of stuff, but if you find a row looking like:

`found USB scanner (vendor=0x04b8, product=0x0151) at libusb:001:003`

Then that's your Epson (vendor=0x04b8) scanner. Product version and the libusb-thing may vary.

If `sane-find-scanner` seems to not have permissions, you can try `sudo sane-find-scanner`.

Second try:

`scanimage -L`

Which should output something like:

```
device `epson2:libusb:001:003' is a Epson GT-X980 flatbed scanner
```

Again details may vary depending on what model of scanner you use and what usb it got assigned to.
If you got such output SANE is now working.

If it doesn't try `sudo scanimage -L` and see if that works

Next, when the scanner gets correctly listed with `scanimage -L` validate that the installed version of SANE can use the scanner correctly. This applies to Epson scanners V700 and V800 among others. Run `scanimage --help | grep -e"--source"` which should output something like:

    --source Flatbed|Transparency Unit|TPU8x10 [Flatbed]

It is important that there are two TPU-modes as above. The name of the second mode may vary, but in recent versions of SANE it is called TPU8x10. If the second TPU-mode doesn't appear, go through the steps below on scanner not scanning the entire image area.

## (2) Fixing SANE problems
### (2.1) Preparations

Make sure you know the vendor and product id, if you don't then run `sudo sane-find-scanner` when the scanner is plugged in and powered up.

You need to add a udev rule. 

If your folder `lib/udev/rules.d/` folder contains a file called `40-libsane.rules`, check that subsection else or if that doesn't do the trick you can manually hack your own file:

#### (2.2a) Hack your own udev rules file

First run `sudo sane-fine-scanners` and take note of the vendor and product id.

We'll add a new file by: `sudo gedit /lib/udev/rules.d/10-local.rules` and add the following (or your own) depending on your need:

##### Epson V800

    SUBSYSTEMS=="usb", ATTRS{idVendor}=="04b8", ATTRS{idProduct}=="0151", GROUP="scanner2", MODE="0666"

Note that `scanner2` is the name of the current user and should be updated to the user you are logged in as.

#### (2.2b) Updating `60-libsane.rules`

`sudo gedit /lib/udev/rules.d/60-libsane.rules`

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
### (2.3) Load the updated udev rules

When you are done you should run `sudo udevadm control --reload` and reconnect the scanner(s).

Try `scanimage -L` again, if everything is fine great!

### (2.4) Making scanner sane.d

In our example we use the epson2-backend. You know the name of the backend by running `sudo scanimage -L` and it will output something about the scanner similar to `epson2:libusb:001:003`. The first thing there is the backend.

Now for `epson2` we need to edit the file `/etc/sane.d/epson2.conf`. In case you have another backend, there should be a file with the relevant name in the same folder.

A bit down there's a line with only `usb` and below that a couple of commented lines:

    # For libusb support for unknown scanners use the following command
    # usb <product ID> <device ID>
    # e.g.:
    # usb 0x4b8 0x110

Below that we add the line:

    usb 0x4b8 0x151

Where, as the comment says we added the product and device ID.

Unplug and plug in scanners.

Try `scanimage -L` again, if everything is fine great!

If it doesn't try rebooting and see if it works then. Else continue to the next section.

### (2.5) `scanimage` wont list the scanner no matter what I do.

Try updating to the most recent version of SANE following [the instruction about compiling SANE from source](https://help.ubuntu.com/community/CompileSaneFromSource). You only need the `epson2` back-end for the purpose of Scan-o-Matic.

You might still need to fix the udev-rules according the the previous instructions once installed.

When you've installed a new version you should make sure that you don't have a mismatch in your install by running `scanimage -V`. The versions should be identical for both components and should match the one you just installed.
If you have problems, the look at [the question and answer here](https://askubuntu.com/questions/203560/building-sane-from-git-source-produce-backend-missmatch-on-12-04-even-if-built-l).

### (2.6) The scanner doesn't scan the full area.

_This step only describes the problem with the hidden secondary TPU-mode present on some Epson scanners._
_Make sure this applies to your scanner model before attempting these instructions._
_Erroneously applying them to a model, that doesn't support this will probably **destroy** the scanner._
_Do this at your own risk:_

For this step you need to have a downloaded version of the sane-backends source code as well as know the ID of the
scanner model that sane uses internally.

Open the file `backends/epson2-ops.c`. In version 1.0.26 of SANE, the code that needs changing appears
on line 738. There should be a comment row `/* TPU2 */` before it. If you have another version of
SANE and line 738 seems wrong, then do a search for `TPU2`.

The line may look like:

    if (e2_model(s, "GT-X800") || e2_model(s, "GT-X900") ) {

And in the case of the Epson V800, which has the name `GT-X980` you would need to change the line to:

    if (e2_model(s, "GT-X800") || e2_model(s, "GT-X900") || e2_model(s, "GT-X980")) {

### Compiling your own version of SANE.

__Note that this is really hard and you shouldn't have to. There's a great risk that you'll make SANE incompatible with itself and will need to reinstall everything...__

First we need libusb to be installed

    sudo apt-get install libusb-dev

Then you need to get the latest versions of epson2-backend SANE drivers (if full area
support isn't yet implemented, you may have a new scanner,
you have a version that you can download and build. 

    git clone git://git.debian.org/sane/sane-backends.git SANE
    cd SANE

The following explains the hack that added the secondary TPU-mode for the epson V7000.
The original diff of the changes that were applied, note that line number may not
coincide anymore, upper lines are the goood ones. 

__IF YOU GIVE INSTRUCTIONS THAT YOUR SCANNER CAN'T HANDLE, IT CAN DESTROY THE SCANNER.
YOU ARE RESPONSIBLE FOR ENSURING THAT THE CHANGES ARE SOUND__

    epson2-ops.c:
    673c673
    <         if (e2_model(s, "GT-X800") || e2_model(s, "GT-X900")) {
    ---
    >         if (e2_model(s, "GT-X800")) {
    1223c1223
    <     if (s->lcount < 3 && (e2_model(s, "GT-X800") || e2_model(s, "GT-X900"))) {
    ---
    >     if (s->lcount < 3 && e2_model(s, "GT-X800")) { 

Just go to the folder you extracted the files in and:

    sudo ./configure
    sudo make
    sudo make install

Afterwards run:

    scanimage -V

The output should look something like `scanimage (sane-backends) 1.0.25git; backend version 1.0.25` and for things to work, both version numbers must be identical. If they don't [this post](https://askubuntu.com/questions/203560/building-sane-from-git-source-produce-backend-missmatch-on-12-04-even-if-built-l) may help.

## Configuring Scan-o-Matic


Scan-o-Matic will by default assume all scanner to be Epson V700.

*Instructions on how to configure Scan-o-Matic for different scanner models comming soon*

## Hacking EU-scanners

Due to regulations in some parts of the world, electronic appliances won't boot to ready-mode when given power. Since Scan-o-Matic actively manages the power and relies on the scanner being accessible right after given power, this needs to be fixed.

### Diagnostics

To see if you need hacking the scanner, plug in the scanner and see if the light right above the power button is lit right away _without_ having to press the power-button.

### Hacking

*NOTE that these are only instructions how we fixed our scanners. You must make sure you follow laws and have appropriate qualifications to perform the following steps*

*Take customary safety measures such as anti-static bracelets.*

![Preparations](https://github.com/local-minimum/scanomatic/blob/master/doc/images/scanner_hack/01_preparations.jpg)

Remove all connections (Power, USB, Lid cable).
 
![Remove Lid](https://github.com/local-minimum/scanomatic/blob/master/doc/images/scanner_hack/02_remove_lid.jpg)

Remove the lid completely and carefully and put it to the side.

![Expose Screws](https://github.com/local-minimum/scanomatic/blob/master/doc/images/scanner_hack/03_expose_screws.jpg)

Expose the screws that hold the cover of the unit (4 screws), with some small pointed thing like a pin.

![Unscrew](https://github.com/local-minimum/scanomatic/blob/master/doc/images/scanner_hack/04_unscrew.jpg)

Unscrew the screws.

![Bend loose cover](https://github.com/local-minimum/scanomatic/blob/master/doc/images/scanner_hack/05_bend_loose.jpg)

Carefully take a flat screw driver and bend loose the cover.

![Insert wedge](https://github.com/local-minimum/scanomatic/blob/master/doc/images/scanner_hack/06_insert_wedge.jpg)

Construct a suitable wedge (we used some paper and tape) and insert it as shown between the plastic outer part of the power button and the inner part of the button. _Make sure the wedge doesn't extend further up than the original button did._ The effect being that the power button according to the scanner is always pushed in.

Afterwards put the lid back on, screw tight the four screws and attach the plastic covers. Place the top part of the scanner in its appropriate position and then connect the scanner again to power etc.


The below should work, but did not in test:
echo "-1" > $(find /sys/devices/pci0000\:00/ -name manufacturer | xargs grep -l Epson | sed -e 's/manufacturer//g')/power/autosuspend_delay_ms

Instead polling the scanner with `scanimage -L` seems to give the wanted result.