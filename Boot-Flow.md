## Introduction
Have you ever wondered what's happening when this boots up? This page will tell you what's happening!

## Boot Process
When you first boot up, this is what happens:

 1. Low Level

    a. Raspberry Pi loads GPU firmware.

    b. GPU firmware reads `config.txt`, sets up necessary settings.

    c. GPU firmware boots kernel/initrd.

 2. OpenELEC

    a. OpenELEC's systemd starts system services.
       * This includes mounting the partitions, aka `/flash` and `/storage` for the first and second partitions, respectively. `/flash` stores `config.txt`, the system image `SYSTEM` (and supporting files, including RPi specific stuff), and the override splash screen `oemsplash.png`.
       * This includes the version service, which appears as a version message within OpenELEC's boot. This was removed to keep the boot process nice and clean.
       * This also includes the OpenELEC splash screen, which can be overrided with `/flash/oemsplash.png`, or the file `oemsplash.png` within the first partition. This seems to use some sort of framebuffer image viewer to paint the splash.

    b. Once all of the services dependencies are running, OpenELEC's systemd starts Kodi.
 3. Kodi

    a. Kodi parses its configuration files within the home directory, specifically `~/.kodi`.
    b. Kodi shows the splash screen, if any are defined AND if they are enabled.
       * They may be disabled in `advancedsettings.xml`.
    c. Kodi loads skin configuration and images.
       * Kodi parses and runs the `Startup.xml` skin XML.
       * If it exists, execute `~/.kodi/userdata/autoexec.py`.
