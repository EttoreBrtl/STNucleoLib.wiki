# Setting up the toolchain
This page provides a short guide on how to setup a toolchain on Linux to cross-compile, flash and debug an application for the STNucleo boards. The setup I'm using is the following:
* Eclipse Mars IDE
* GNU ARM Eclipse plugin
* GCC/GDB compiler/debugger for arm-none-eabi
* OpenOCD on-chip debugger

My environment is the following:
* Linux distribution: Debian 8 amd64
* Linux kernel: 3.16.7 x86_64 GNU/Linux

You can find a complete and very well written guide at [http://gnuarmeclipse.github.io/](http://gnuarmeclipse.github.io/); here I will just include the main installation steps needed to get a Linux toolchain working.

## Installing GCC/GDB for ARM
The first thing we'll need is the cross-compiler and debugger for ARM devices. If you're using a debian-based distro, pull up a terminal and type:

`$> sudo apt-get install gcc-arm-none-eabi`

`$> sudo apt-get install gdb-arm-none-eabi`

Otherwise you'll need to manually download and install the packages. You can get GCC from [https://launchpad.net/gcc-arm-embedded/+download](https://launchpad.net/gcc-arm-embedded/+download) and GDB from [http://packages.ubuntu.com/trusty/amd64/gdb-arm-none-eabi/download](http://packages.ubuntu.com/trusty/amd64/gdb-arm-none-eabi/download)

## Installing Eclipse CDT
You could install Eclipse from the command line, but you need to make sure that the Eclipse version in your repositories is at least Eclipse 4.3 Kepler (CDT 8.3). On my Debian distro (with default repos) this was not the case, so my suggestion is to download the latest Eclipse CDT from the website [https://www.eclipse.org/downloads/](https://www.eclipse.org/downloads/) and download "Eclipse IDE for C/C++ Developers".

Once downloaded, extract the archive in a location you want and, if you like, add the eclipse root directory to your path. To do so, edit your $HOME/.bashrc file with a line like this:

`PATH="$PATH:<path_to_eclipse>"`

## Installing GNU ARM Eclipse plugin
Run the Eclipse version you just downloaded and select Help -> Install new software. In the "Work with" section, click on the "Add" button on the right. Enter a name you like (e.g. "gnu arm eclipse") in the Name section and http://gnuarmeclipse.sourceforge.net/updates in the Location section. Click Ok. Now select the drop-down menu button on the "work with" section and select the repository you just added. Select the whole GNU ARM C/C++ Cross Development Tools category and click next. Install the selected packages.

## Installing OpenOCD
Download an OpenOCD release from [https://github.com/gnuarmeclipse/openocd/releases](https://github.com/gnuarmeclipse/openocd/releases). Unpack the archive and move it to:

`/opt/gnuarmeclipse/openocd/*`

To check if OpenOCD starts and is recent, use:

`$ /opt/gnuarmeclipse/openocd/0.9.0-201505190955/bin/openocd --version`

`GNU ARM Eclipse 64-bits Open On-Chip Debugger 0.9.0-00073-gdd34716-dirty (2015-05-19-09:57)`

Type the following commands:

`$ sudo cp /opt/gnuarmeclipse/openocd/<your_version>/contrib/99-openocd.rules /etc/udev/rules.d/`

`$ sudo udevadm control --reload-rules`

This is used to configure the UDEV rules for JTAG probes implemented as USB devices.

You can test if OpenOCD can connect to the STNucleo board by connecting the board to the PC and run the following command:

`$ /opt/gnuarmeclipse/openocd/<your_version>/bin/openocd -f board/<your_board>.cfg`

If you get information about the device: congratulations! You just completed you toolchain configuration!

## Serial Terminal
STNucleoLib uses the STNucleo UART peripheral to send debug messages to the PC via the USB. Therefore you'll need a serial terminal tool to be able to connect to your STNucleo board and receive its messages. I'm personally using putty, a very simple but complete terminal emulator that supports a wide variety of protocols.

The default UART parameters used in STNucleoLib are:
* Baud rate: 115200
* Word length: 8
* Stop bit: 1
* Parity: None
* HW flow control: None

On my system, the device associated to the STNucleo board UART interface is /dev/ttyACM0. Check that your user has sufficient privileges to access the device, or simply run putty as root if you don't want to bother too much...
