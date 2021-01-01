## Web Interface

[ActionPi-UI](https://github.com/andreacioni/actionpi-ui) is the web interface packed inside ActionPi. With this simple UI built using _React.js_ and _React Material_. It provide some useful actions like: 

  - **Download recordings**
  - **WiFi settings**
  - View **live recording preview**
  - **Monitor** board status

Here some screenshots:

<p>
  <img height="240" src="img/ui/home.png"/>
  <img height="240" src="img/ui/settings.png"/>
  <img height="240" src="img/ui/recordings.png"/>
</p>

## Advanced

### How to access ActionPi system
There are many ways available, by default, to get access to ActionPi through command line interface.

 - **SSH**: Secure Shell is available on every network interface, here below the most common and ready-to-use
    - **USB**: USB Host port expose a network interface that allows to connect ActionPi directly using only a simple USB Micro cable
    - **WiFi**: Either if you are using Hotspot or Client mode
 - **Serial**: UART0 (GPIO 14 & 15) is enabled on ActionPi prebuilt image. In order to access serial port you need a Serial-to-USB cable. Serial _boud rate_ is: `115200`.
 - **HDMI + USB Keyboard**: plug a keyboard and the HDMI cable and you can gain the access to the ActionPi CLI. _Desktop NOT available_
