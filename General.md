# Introduction
All self built DIY projects involving any and all software/Hardware projects are available here

# Raspberry PI

## Raspberry Pico
The Raspberry Pico is extremely versatile for minimalistic projects

- [Raspberry Clock]() 

- [Raspberry Geo-cache game]()

## Raspberry pi - Zero
The Zero is a great step up into Linux based embedded systems. HDMI support is extremely versatile on the small device and can be leveraged for display projects (see magic mirror below)

- [magic mirror]()
- [Robot]()

# ESP32 
ESP32 chips use MicroPython and not CircuitPython.

It is possible to build your own MicroPython image using the WSL installation and from the Windows powershell starting wsl and following the steps here; [MicroPython ESP32](https://github.com/micropython/micropython/tree/master/ports/esp32)

> 'git clone https://github.com/micropython/micropython'

> 'git clone https://github.com/espressif/esp-idf.git'

> '- sudo apt update'
> '- sudo apt upgrade'
> '- sudo apt install python3.10-venv'


The above will produce a generic firmware.bin file without camera support. To add camera support build the camera module from C-sources; 
- [ESP32-camera-steps Method 1](https://lemariva.com/blog/2020/06/micropython-support-cameras-m5camera-esp32-cam-etc)
- [ESP32-camera-steps Method 2](https://lemariva.com/blog/2022/01/micropython-upgraded-support-cameras-m5camera-esp32-cam-etc)

## ESP32 Camera
For the ESP32 Camera module use the [image download .bin](https://micropython.org/download/ESP32_GENERIC/). The boot.py and main.py can be customised to startup any functionality.

To leverage MQTT for the ESP32 Camera use the umqtt package available with MicroPython