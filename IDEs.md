## IDEs used for this project

1. Eclipse
This section will help you to get started with Eclipse IDE, which is a very useful option for C/C++ development.
  * First, download Eclipse CDT from the official [website](https://eclipse.org/), or use this direct [link](https://eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/neon/1a/eclipse-cpp-neon-1a-linux-gtk-x86_64.tar.gz)
  * Untar the archive to *.../cognifli/contrib* folder. It should be named 'eclipse'.
  * Go to the `contrib` folder in a terminal and run: `sudo ./EclipseInsall.py` - this will put the eclipse folder in `/opt` folder, and create a desktop shortcut for you
  * Run the eclipse. If you get an error (especially on Ubuntu 14.04 with latest eclipse), it is possible that your machine is missing *Java*, or the version is not `1.8`. Run `java -version` in terminal to verify. For Ubuntu 14.04, install *Java 1.8* by executing:
   ```
   sudo apt-add-repository ppa:webupd8team/java
   sudo apt-get update
   sudo apt-get install oracle-java8-installer
   ```

