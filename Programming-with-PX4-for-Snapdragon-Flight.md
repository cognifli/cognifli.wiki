# Programming PX4 Firmware with Snapdragon Flight<sup>TM</sup>

[Snapdragon Flight<sup>TM<sup>](https://developer.qualcomm.com/hardware/snapdragon-flight/tools) [(and here)](https://dev.px4.io/hardware-snapdragon.html) is a combination [Snapdragon 801 SoC](https://www.qualcomm.com/products/snapdragon/processors/801), an array of sensors, and connections for wired or wireless interfacing. Snapdragon 801 SoC is different from a typical ARM CPU in that it contains three different types of processors.
<br><br>
There is a 4-core Qualcomm<sup>®</sup> Krait<sup>TM</sup> 400 CPU. This processor runs [QRLinux](https://wiki.codeaurora.org/xwiki/bin/QR+Linux/), which is based off of Linaro Linux and contains prebuilt packages for Ubuntu 13.04 userspace. As such, it is well-supported by the Linux community. Programming for QRLinux is similar to programming for a Raspberry Pi.
There is a Qualcomm<sup>®</sup> Hexagon<sup>TM</sup> Digital Signals Processor (DSP). This processor runs Qualcomm Real-time OS (QURT). As such, it is not as well-supported. Programming for it is done in C or C++, and it is limited by the C/C++ libraries that Qualcomm<sup>®</sup> has implemented in the proprietary Hexagon-clang compiler.
<br><br>
There is also an Adreno 330 GPU, but I have found no libraries that make this accessible for programming.

## Programming with Snapdragon Flight<sup>TM</sup>
This section explains programming strictly with the Snapdragon Flight<sup>TM</sup>.

### Setting up development tools
Much of this is documented in the following documentation provided by ATLFlight and the following packages on Intrinsyc (if you don't have access to Intrinsyc Snapdragon Flight<sup>TM</sup>, let me know, but there are ways around it):

You should be ok to set up your development environment to follow just the first three links.
[Useful for Snapdragon Flight setup and debugging](https://dev.px4.io/advanced-snapdragon.html)

[Intrinsyc Support](support.intrinsyc.com/snapdragon-flight/files)

[Getting Started with DSP](https://github.com/ATLFlight/ATLFlightDocs/blob/master/GettingStarted.md)

[Getting Started with CPU](https://github.com/ATLFlight/ATLFlightDocs/blob/master/AppsGettingStarted.md)

[Snapdragon Flight User Guide](https://github.com/ATLFlight/ATLFlightDocs/blob/master/UserGuide.md) 

### Snapdragon Flight<sup>TM</sup> ancillary files
Refer to the `Useful for Snapdragon Flight setup and debugging` link for setup of DSP firmware loading (`q6-admin.sh`), UART (`blsp.config`), and WiFi (`wpa_supplicant.conf`, `/usr/local/qr-linux/wificonfig.sh`).

### Krait processor
TODO

### Hexagon processor
TODO
I/O for Hexagon side

### Snapdragon 801 SoC inter-process communication
An important step to programming with Snapdragon Flight<sup>TM</sup> is understanding how the two different processors interact with each other. There is Package on package (PoP) RAM on top of the Snapdragon 801 SoC. This means that RAM sits on top of the computer units and signals can be routed efficiently between the computers and RAM. RAM is split up into 3 portions: Linux-addressable, QURT-addressable, and shared. Shared memory allows the two types of processors to communicate with each other.
<br><br>
The programmatic way that these processors interact with each other is called inter-process communication (IPC). This is facilitated by two parts: the interface description language (IDL) and the Qualcomm<sup>®</sup> interface compiler (QAIC). The interface description language is similar to C with a few quirks. Some naming conventions are different, and variables must be declared to be `in`, or `rout`.
<br><br>
Below are some resources useful to learn how IPC is done.
[Snapdragon Flight HelloWorld](https://github.com/ATLFlight/ATLFlightDocs/blob/master/HelloWorld.md) from ATLFlight. 
[HelloWorld example_interface.idl](https://github.com/ATLFlight/HelloWorld/blob/master/common/example_interface.idl)
There is good documentation for QAIC IDL. You can find this in the Hexagon_SDK/3.0/docs directory, in the section `QAIC IDL Reference`.
<br><br>
Using QAIC IDL, you are able to define an interface (essentially a header file of functions) to call functions from the QRLinux side to the QURT side. One common way to use this is to define an interface function that, when called, starts a program on the QURT side.


## Programming PX4 Firmware
TODO
It is useful to set up a $PX4_FIRMWARE environment variable that points to the .../px4/Firmware directory

### Creating your PX4 module
TODO

### Running your PX4 module
TODO
$PX4_Firmware/cmake/configs
posix_configs/flight/eagle
mixer_config.mix