## Getting Started
Follow the next steps in order to setup a new ActionPi board.

### Bill of Material

 1. 1x RaspberryPi Zero/Zero W
 1. 1x SD Card (at least 8 GB)
 1. 1x RaspberryPi Camera Module + Camera flat connector for RPi Zero.
 1. 1x Heatsink (1,5x1,5x0,5)cm
 1. 8x Screw
 1. 1x Nut
 1. 1x Switch Button
 1. 1x 3D-printed case
 
### Write SD Card Image

Although there is the opportunity to setup an ActionPi starting from a pure Raspbian image I've uploaded an handy prebuilt image:
 - [ActionPi-Raspbian](?)

As stated before this is a standard Raspbian image that comes with all the required ActionPi configurations and could be written following the official Raspberry Pi guide from [here](?).

**Note**: prebuilt image has three partitions already configured and mounted by default in the following directories:

  - `/` (EXT3): this is the read-only partition that contains the Raspbian OS data
  - `boot` (FAT-32): contains the boot files needed to launch Raspbian
  - `/media/recordings` (FAT-32): is the partition where the recordings will be written

last directory point to a partition that **must** be extended in order to contain as much recordings as possible. We will see how to do that in the next sections.

### Print 3D Case

You'll find all the required STL files on [Thingiverse](https://www.thingiverse.com/thing:4703198).

### Put Things Together

Once you have done all the steps before you are ready to assemble everything.

#### First Boot

The first thing to do is plug the micro SD card inside Raspberry Pi Zero and power it. RPi green led will start blinking and after 1-2 minutes you will be able to access it. The best way to access ActionPi is by using the default access point (a.k.a._hotspot_) that it's enabled by default (you can read more on how to access ActionPi shell on [Advanced]() section).

Access Point has name: `ActionPi` and default password is: `actionpi` (of course you could change it).

#### Expand Recordings Partition

Once you connected you'll be able to start an SSH session: `ssh pi@actionpi.local` (default password `raspberry`) and run `?` to expand the 'recordings' partition to fill all the available space left on SD card.

#### Adjust configuration

Almost everything of ActionPi is configurable through `actionpi.cfg` file.

##### Recording Settings

By default **recordings are performed in a circular way** and this means that there well be a fixed number of files, each one with a fixed max length, that will be circularly used to optimize the available space and discard only the less recent video.

For instance this is my setup:

   - Available space in `recordings`: 5 GB
   - Rolling video files number: 9
   - Rolling video files size: 500 MB
   - _Total_: (500 MB) * 9 = 4.5 GB (I left some extra space just to be safe)

This parameters have to be adjusted according to your SD card space and personal needs:

```python
ROTATING_VIDEO_COUNT=9
ROTATING_VIDEO_SIZE=500000000 #Bytes
```

##### Camera Settings
```python
WIDTH=1920
HEIGHT=1080
ROTATION=0 #Valid values are 0, 90, 180, and 270.
FRAMERATE=20
BITRATE=1200000
```