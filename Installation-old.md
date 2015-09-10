# Downloading old versions

*Older versions are extremely hard to get working on OS/X and should therefor only be considered compatible with Linux*

[Version of Scan-o-Matic that can compile projects, run analysis and feature extraction](http://130.241.156.20/scan-o-matic_old_for_anal_extr.tar.gz)
[Version of Scan-o-Matic that handles Quality Control](http://130.241.156.20/scan-o-matic_old_with_qc.tar.gz) *New version pending that will allow simultaneous installation of current Scan-o-Matic and this version*

# Installing

The older versions of Scan-o-matic are not installed as python packages, but rather work as stand-alone. Download the version you need and unpack it in a suitable locations. Within each version, there's an install instruction. As neither is a final realease version of Scan-o-matic, the instructions may not be complete and more dependencies may need installing than is explicitly stated in the `INSTALL` file.

## Dependencies

On Ubuntu 14.04, the following will install the required packages for using the QC-version:

`sudo apt-get install python-numpy python-matplotlib python-scipy python-skimage python-gobject python-cairo python-gtk2 python-imaging nmap python-nmap python-odf python-psutil python-pandas python-pip`

`sudo pip install sh`

# Starting the interface

Within the Scan-o-Matic folder execute the script `./run_scanomatic_qc.py` or `./scanomatic.py`