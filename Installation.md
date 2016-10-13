Scan-o-Matic is written as a python-package. It also contains several scripts and a data-folder. The package and the scripts will be installed in accordance with where your operating system installs python-files. The location may also vary if installed globally or for one user.

Because Scan-o-Matic runs as a server, it is our strong recommendation that a dedicated Linux computer be installed with Scan-o-Matic. This can be the same computer as the computer that actually performs the scanning-operation (i.e. a single install), or the more robust setup where one or more dedicated analysis server computers are setup. Once a Linux server is setup, the users can use their web-browsers irrespective of their operating systems to access the user interface without the need for any user install.

## A note on data and network security, please read carefully!

The current installment of Scan-o-Matic does not employ any credential's authentication for accessing the UI nor filter requests on IP. A running instance of Scan-o-Matic comprise of two servers. A web-server that by default serves the port 5000 and an rpc-server that serves port 12451 by default. The latter has a very light-weight security measure, the former has non. __So, it is vital that Scan-o-Matic is run behind firewalls that doesn't allow access to these ports from the outside__. It is in other words the responsibility of the user to ensure data security. If `scan-o-matic` is launched with the flag `--local` or configured to default to the local setting, the newest experimental versions will refuse connections coming from outside the LAN. Note that this is still a very limited level of security!

## Setting up the scanning computer

The laboratory computer that controls the scanners uses the same software as those concerned with analysis. There's no strict division, however, while the analysis aspects can be installed and run on any computer, control of peripherals such as needed by Scan-o-Matic to operate the scanners, is a Linux-only deal. It may be possible to port the functionality to other operating systems, and should you succeed, please consider letting us know how and do a pull request on your code changes.

# Python version

Scan-o-Matic is written for python 2.7.x and will only run on such installations.

# Default installation (Debian-based Linux)

_(For installation on Mac and Windows look further down)_

The first step is to clone or download a copy of the `master` branch of the scanomatic [repository](https://github.com/local-minimum/scanomatic)

Then `cd` into the unpacked/cloned directory of Scan-o-Matic.

The recommended way to install Scan-o-Matic is to run

`python setup.py install --user`

## Dependencies


**If pip is not installed**

`pip` is a tool for managing and installing python packages that is a convenient way to install the necessary python packages. On Ubunbu, one can install `pip` with `sudo apt-get install python-pip`, however users running Ubuntu 16.04 from a USB has experienced problems with this and might need to do the following: 

    sudo add-apt-repository universe
    sudo apt-get update
    sudo apt install python-pip

**When pip is installed**

If `pip` is already installed on the system you can install all required packages with the following command:

    pip install numpy scipy pandas matplotlib requests xlrd flask enum34 pillow odfpy sh scikit-image uuid setproctitle psutil


**Problems with USB booted Ubuntu**

If using USB booted Ubuntu `pip` might not install all packages correctly (specifically matplotlib), however on Ubuntu you can also install all packages via apt get instead, ex:

    sudo apt-get install python-matplotlib


**Installing power manager searching** 

You may want to include `nmap` to give Scan-o-Matic the ability of searching for the power manager on the LAN. In that case you first have to install the program `nmap` and then its python bindings. On Ubuntu:

    sudo apt-get install nmap
    pip install nmap

### Emailing

For mailing capabilities, an smpt server needs to accessible. This can either be done by giving Scan-o-Matic credentials to an account at your university given that it allows SMTP with or without TLS. The alternative route is to install `sendmail` on the Scan-o-Matic computer and have it send out e-mails from a fake adress.

In the latter case, mails will attempt to send from the reciever's mail address. These may end up in junk folders, so use the settings to send a test mail (*to be implemented*).

### QC Films

The `scanomatic.qc` submodule includes several easy-access film-making functions. To be able to produce films, `matplotlib` will need `ffmpeg` installed. On debian-based linux:

    sudo apt-get install ffmpeg

### Old UI specific dependencies

If you only want the deprecation QC UI, `flask` and `enum34` can be omitted from above list, but add `gtk2 gobject cairo`.

## Scripts

Depending your OS and how Scan-o-Matic was installed, you may have to append your `$PATH` for easy access to the executable scripts. This typically happens when installing for one user. The end of the installation script prompts guidance for how to fix this issue.

All executable Scan-o-Matic scripts starts with `scan-o-matic`.

To start the UI (which will start the server) run `scan-o-matic`.

## Installed data

The data-payload will be copied to `$HOME/.scan-o-matic/`. It consists of the UI-server files, settings, fixtures and global log-files.

Scan-o-Matic attempts at producing human readable files, so feel free to look around.

# Installing on Mac

For following these instructions you must have `homebrew` ([how to install](http://brew.sh/)). You should have `easy_install` if you haven't messed around too much with your Mac some other rainy day.

_If you run into problems with `pip` you might consider updating `python` with `brew install python`_

1. First install `pip`, the package manager for Python: `sudo easy_install pip`
2. Use `pip` to install some of the python dependencies: `pip install numpy scipy pandas matplotlib requests xlrd flask enum34 pillow odfpy sh uuid setproctitle psutil`.
 1. If `matplotlib` causes problems, you may need to set permissions in `/Library/Frameworks` so that you are allowed to write.
3. Install scikit-image with `pip install -U scikit-image`.
4. _Optional_ intalling `nmap`, this is used only for scanner control.
 1. Instructions for the program itself are found [here](https://nmap.org/book/inst-macosx.html)
 2. Install the python-module `pip install python-nmap` 
5. For video compilations install `ffmpeg`: `brew install ffmpeg`
6. Install the version of `scan-o-matic` you wish to have.
 1. Download to somewhere nice
 2. Change to that directory and run `python setup.py install --user`.
 3. There may appear a message at the end of the install about reaching the exectuables. Make sure you follow these instructions.

# Installing on Windows

If possible for you we definitely recommend using the Windows 10 Bash installation method!

## Windows 10 Installation using Anaconda

Download the correct version of [Anaconda](https://www.continuum.io/downloads), it should be for Python 2.7.X.

Install `setproctitle` if it doesn't exist (You can check this in IPython that shipped with Anaconda by typing `import setproctitle` by doing the following (May become outdated in which case you need to used `anaconda search -t conda setproctitle` to find a suitable version and then `anaconda show [package name]` to get install instructions like the one below):

`conda install --channel https://conda.anaconda.org/conda-forge setproctitle`

Open the Anaconda prompt (type 'Anaconda' on the start menu thingie).

Go to where the `scanomatic` repository or release has been downloaded inside this prompt.

Type `python setup.py install --user`

Looking through the output it should say where it did copy the scripts. This should be somewhere like `C:\Users\Username\AppData\Roaming\Python\scripts` replacing `Username` with your user name. Because these are not in the path, you will manually have to launch it in two steps from this folder (you will need two terminals).

First run `python scan-o-matic_server` in the first terminal.

Then run `python scan-o-matic`.

## Windows 10 "Bash on Ubuntu on Window"

These instructions assume basic knowledge of Bash. Running the program doesn't however.

Ensure you are running the correct Windows 10 Build and if not, that you and your computer is compatible with Windows Bash:

[https://msdn.microsoft.com/en-us/commandline/wsl/install_guide](https://msdn.microsoft.com/en-us/commandline/wsl/install_guide)

Before we start, make sure your system is updated:

    sudo apt-get update
    sudo apt-get upgrade


Get a copy of scan-o-matic (explained elsewhere) and download it to your Bash on Ubuntu on Windows-home.
At present some features needed for easy-of-use has yet to be included in the master branch of the scan-o-matic code so we recommend that you clone scan-o-matic using git and install the win10 branch in the code repo.

If you don't have git (skip if you have version of Scan-o-matic downloaded that you want to install):

    sudo apt-get install git

Clone and change to win10 branch (skip if you have version of Scan-o-matic downloaded that you want to install):

    git clone https://github.com/local-minimum/scanomatic.git
    cd scanomatic
    git checkout win10

Installing dependencies in bash:

    sudo apt-get install python-numpy python-scipy python-matplotlib python-pandas python-skimage python-flask python-pip python-requests python-xlrd python-psutil
    sudo pip install enum34 pillow odfpy sh uuid setproctitle

Now change directory to your downloaded scan-o-matic (if you used the git instructions, you are in the right place) and run:

    python setup.py install --user

Once you have you have this installed, the program should be able to launch with entering scan-o-matic in bash. If nothing at all happens, check the linux-instructions for how to change your $PATH. If something happens, but it looks like code is output and it crashes, you probably missed a dependency for some reason. Let us know if we missed something.

If it seems to be running but the web-browser isn't launched, open a web-browser and type in `localhost:5000` as address. 

## Other Windows installations

If you have refused update to Windows 10 and the Anaconda method doesn't work, then it is a matter of installing all the dependencies yourself. But seriously, you shouldn't run old Windows versions.

There's ample information on the Internet on the particulars of installing the various dependencies. Feel free to expand the relevant parts here, should there be a need.

* Alt 1: Get the needed compiled binaries for the dependencies from [Christophe Gohlke](http://www.lfd.uci.edu/~gohlke/pythonlibs/)
* Alt 2: Use [WinPython](https://winpython.github.io/)

# Using Scan-o-Matic as a server (no local install)

The best alternative all around is to consider a dedicated Linux scan-o-matic server. 
If you plan to setup a scanning-computer, you actually already have one. 
In this case you don't need to install Scan-o-Matic on your other computers.
All you have to do is navigate to the 5000-port of said Linux server in your web-browser.

**A NOTE ON SECURITY: This implies that computers running scan-o-matic must be behind firewalls,
else anyone on the net can access and manipulate your data**

# Other programs

Should you be interested in the films that Scan-o-Matic can produce, we recommend that you install (if you haven't already) [VLC](https://www.videolan.org/). There's seriously no alternative when it comes to watching films anyway. It is surprising you haven't already got it. So be kind to yourself and go get it. It is free & open source.