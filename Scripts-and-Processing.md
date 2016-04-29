# Introduction
[`install_all.sh`](../blob/master/install_all.sh) attempts to hide the individual steps needed to build a
working SSL RPi image. That said, it's good to know these steps and the
scripts needed for them!

# Running the <sup>Super</sup> Script
`install_all.sh` runs all of the below tasks/scripts for you so that you
don't have to do them manually.

Since it installs the configuration archive, you will also need to have
`SSL_DISPLAYBOARD_ARC_PASS` set. (See below instructions for installing
the archive manually for details, or the README.)

Simply run:

    ./install_all.sh /path/to/mounted/mini/system/partition /path/to/mounted/data/partition

# Steps
## Overview
These steps are usually followed in this order:

 1. [Configuration Installation](#configuration-installation)
 2. [Image Patching](#image-patching)
 3. [Boot Splash Installation](#boot-splash-installation)
 4. [Composite Display Configuration (OPTIONAL)](#composite-display-configuration-optional)
 5. [Composite Display 16:9 Ratio Configuration (OPTIONAL)](#composite-display-169-ratio-configuration-optional)
 6. [Custom Scripts (Video copying, etc.) (OPTIONAL)](#custom-scripts-video-copying-etc-optional)
 7. [Extra Steps (OPTIONAL)](#extra-steps-optional)

## Configuration Installation
Via `install_config_archive.sh DATA_DIR`, this installs the configuration
archive into your data partition.

 * Since the data partition is ext4, it will require root
   permission to install.
 * It will also require the `SSL_DISPLAYBOARD_ARC_PASS` variable
   to be set, since the data archive is encrypted.
 * You will also need internet access to download the latest
   configuration archive.

To install the configuration archive manually:

 1. Mount the data partition.
 2. Set up your `SSL_DISPLAYBOARD_ARC_PASS` environment variable to the
    archive password, e.g.
    
        export SSL_DISPLAYBOARD_ARC_PASS="MyPasswordHere"
    
    (It may be useful to store the above line in your `.bashrc`, or in a
    script that you can easily source.)
 3. Run:
    
        ./install_config_archive.sh /path/to/mounted/data/partition 

## Image Patching
Using [`patch_image.sh`](../blob/master/patch_image.sh), this patches
the system image. The patch consists of:

 * Replacing the default Kodi splash screen with the SSL branding
 * Removing the OpenELEC systemd version service (so no version terminal
   output shows up on boot)

To patch your image manually:

 1. Mount the system partition.
 2. Copy the `SYSTEM` image from the system partition into your current
    directory.
 3. Run:
    
        ./patch_image.sh SYSTEM
 
 4. Now you should have `SYSTEM` and `SYSTEM.backup`. `SYSTEM` is the
    patched image, and `SYSTEM.backup` is the original image.
 5. Copy the new `SYSTEM` image back to your mini system partition.

## Boot Splash Installation
Via [`install_oemsplash.sh SYS_DIR`](../blob/master/install_oemsplash.sh),
this installs the boot splash images into your mini system partition.

This essentially installs `SSL.png` and `oemsplash.png` into the root of
the mini system partition. `oemsplash.png` is used by OpenELEC for the
boot splash, and `SSL.png` is used by Kodi for the display background,
which is also shown briefly at boot.

To install the boot splash manually:

 1. Mount the system partition.
 2. Run:
    
        ./install_oemsplash.sh /path/to/mounted/mini/system/partition

## Composite Display Configuration (OPTIONAL)
Via [`install_display_config_rpi1.sh SYS_DIR`](../blob/master/install_display_config_rpi1.sh),
this installs the composite display configuration into your mini
system partition.

Specifically, it adds the `sdtv_mode=0` (NTSC mode) to the `config.txt`
on the boot partition. This ensures that it will work on North America
TVs. Note that this does NOT force composite mode - if you want to force
composite mode, add the following line to your `config.txt`:

    hdmi_ignore_hotplug=1

To install the composite display configuration manually:

 1. Mount the system partition.
 2. To force composite mode, run:
    
        ./install_display_config_rpi1.sh /path/to/mounted/mini/system/partition
    
## Composite Display 16:9 Ratio Configuration (OPTIONAL)
Via [`install_display_config_rpi1_ratio169.sh SYS_DIR`](../blob/master/install_display_config_rpi1_ratio169.sh),
this installs the composite display configuration into your mini system
partition.

Specifically, it adds the `sdtv_aspect=3` (16:9 ratio) to the `config.txt`
on the boot partition. This forces the composite mode to render in that
aspect ratio.

To install the composite display 16:9 ratio configuration manually:

 1. Mount the system partition.
 2. To force composite mode 16:9 ratio, run:
    
        ./install_display_config_rpi1_ratio169.sh /path/to/mounted/mini/system/partition
    
    Note that you should only run this after you run the composite mode
    installer (above).

## Custom Scripts (Video copying, etc.) (OPTIONAL)
When running [`install_all.sh`](../blob/master/install_all.sh), it
will automatically unmount both partitions before it exits. Before it
does that, it will run [`post_install.sh SYS_DIR DATA_DIR`](../blob/master/post_install.sh),
which will run any custom scripts defined.

### Customization
By default, this script is empty (except for the bootstrap).
You can modify this script to do post-install tasks, such as copying
videos you want to the data partition's `video` folder.

Within the script, `$1` will have the system partition directory, and
`$2` will have the data partition directory.

When editing the script, make sure the section you add your modifications
to is the custom section. Do NOT edit or remove any of the other sections!
The other sections are needed to validate input and set things up for your
custom script!

Finally, by default, the script will ask for root. You can change this
setting within the configuration section:

    # REQUIRE_ROOT - whether we need root to run this script or not.
    # If 1, elevate permissions. If not, don't do anything.
    REQUIRE_ROOT=1

### Manual Usage
To run the post installation tasks manually:

 1. Mount the system and data partition.
 2. Run:
    
        ./post_install.sh /path/to/mounted/mini/system/partition /path/to/mounted/data/partition

## Extra Steps (OPTIONAL)
These are general tasks to do at the end.

 1. Unmount both partitions and eject the SD card.

 2. Plug in and enjoy!
 
 3. (OPTIONAL) If you are using composite mode, you can go into
    `System > Settings > System > Video Output > Video calibration...`
    to adjust the overscan. This would allow all of the contents of the
    screen to be seen.
