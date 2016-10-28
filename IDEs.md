## IDEs used for this project

### Eclipse
The default Eclipse IDE provided by Ubuntu 14.04 software installer is quite archaic and manual installation of the cutting edge version may prove difficult for an inexperienced user. Here is a step-by-step guide for those who want to install Eclipse by hand.

  1. First, download Eclipse CDT from the official [website](https://eclipse.org/) (you may use this direct [link](https://eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/neon/1a/eclipse-cpp-neon-1a-linux-gtk-x86_64.tar.gz))

  2. Install Eclipse via helper script:
    + Untar the archive to *.../cognifli/contrib* folder. It should be named 'eclipse'.
    ```
    tar -zxvf eclipse-<...>.tar.gz
    mv ./eclipse <...>/cognifli/contrib
    ```
    + Go to the *contrib* folder in a terminal and run: `sudo ./EclipseInsall.py` - this will put the eclipse folder in `/opt` folder, and create a desktop shortcut for you

  3. **OR** install the Eclipse manually
    + Create launcher
      + Open the launcher file
        ```
        gedit ~/.local/share/applications/eclipse.desktop
        ```
      + Copy-paste the following inside:
      ```
      [Desktop Entry]
      Name=Eclipse
      Type=Application
      Exec=/opt/eclipse/eclipse
      Terminal=false
      Icon=/opt/eclipse/icon.xpm
      Comment=Integrated Development Environment
      NoDisplay=false
      Categories=Development;IDE
      Name[en]=Eclipse
      ```
      + Save the file and close gedit
      + Change the file mode:
      ```
      sudo chmod 0775 ~/.local/share/applications/eclipse.desktop
      ```
    + Unpack and copy the downloaded archive in */opt* directory
    ```
    tar -zxvf eclipse-cpp-<...>.tar.gz
    sudo mv eclipse /opt
    ```

  4. For Ubuntu 14.04 it is possible that your machine is missing *Java*, or the version is not `1.8`. Run `java -version` in terminal to verify. For Ubuntu 14.04, install *Java 1.8* by executing:
   ```
   sudo apt-add-repository ppa:webupd8team/java
   sudo apt-get update
   sudo apt-get install oracle-java8-installer
   ```

  5. Configure Java parameters (you might need that for larger projects, or Eclipse will run out of RAM during file indexing)
    + Open config file  
    ```
    gedit /opt/eclipse/eclipse.ini
    ```
    + Change -XX:MaxPermSize,-Xms and -Xmx variables to
    ```
    -XX:MaxPermSize=2048m
    -Xms1024m
    -Xmx2048m
    ```
    (The actual choice depends on the amount of RAM on your PC)
 
  6. Configure the Eclipse
    + Launch the Eclipse via launcher or in a shell (/opt/eclipse/eclipse)
    + Choose the location for your workspace (e.g: /randomstuff/eclipse)
    + Go to Help->Eclipse Marketplace to install additional plugins

  7. Useful plugins:
    + Moonrise UI Theme (it's rather good-looking with proper [config](https://github.com/guari/eclipse-ui-theme))
    + PyDev (Python in Eclipse)
