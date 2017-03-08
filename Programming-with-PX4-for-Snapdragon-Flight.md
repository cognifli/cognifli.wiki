# Programming PX4 Firmware with Snapdragon Flight

[Snapdragon Flight<sup>TM<sup>](https://developer.qualcomm.com/hardware/snapdragon-flight/tools) is a combination [Snapdragon 801 SoC](https://www.qualcomm.com/products/snapdragon/processors/801), an array of sensors, and connections for wired or wireless interfacing. Snapdragon 801 SoC is different from a typical ARM CPU in that it contains three different types of processors.
There is a 4-core Qualcomm<sup>®</sup> Krait<sup>TM</sup> 400 CPU. This processor runs [QRLinux](https://wiki.codeaurora.org/xwiki/bin/QR+Linux/), which is based off of Linaro Linux and contains prebuilt packages for Ubuntu 13.04 userspace. As such, it is well-supported by the Linux community. Programming for QRLinux is similar to programming for a Raspberry Pi.
There is a Qualcomm<sup>®</sup> Hexagon<sup>TM</sup> Digital Signals Processor (DSP). This processor runs Qualcomm Real-time OS (QURT). As such, it is not as well-supported. Programming for it is done in C or C++, and it is limited by the C/C++ libraries that Qualcomm<sup>®</sup> has implemented in the proprietary Hexagon-clang compiler.
There is also an Adreno 330 GPU, but I have found no libraries that make this accessible for programming.

## Programming with Snapdragon Flight<sup>TM<sup>
This section explains programming strictly with the Snapdragon Flight<sup>TM</sup>.

The first step to programming with Snapdragon Flight<sup>TM<sup> is understanding how the two different processors interact with each other.

### Setting up development tools

### Snapdragon Flight<sup>TM<sup> development environment
Toolchains for Krait and Hexagon
blsp.config

### Krait processor

### Hexagon processor
I/O for Hexagon side is 

## Programming PX4 Firmware
It is useful to set up a $PX4_FIRMWARE environment variable that points to the .../px4/Firmware directory

### Creating your PX4 module

### Running your PX4 module
$PX4_Firmware/cmake/configs
posix_configs/flight/eagle