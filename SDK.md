The FLIR One SDK is a closed-source framework that allows iOS/Android applications to connect to the FLIR ONE hardware.

The SDK provides a high level callback interface, and handles all of the low level details of communicating with the hardware.

### Features

Thermal images, visible images, and battery status are provided automatically through callbacks. The SDK also allows manual cycling of the Lepton shutter.

### Dependencies

The SDK depends on OpenCV 2, which appears to be used for edge detection and perhaps other image processing.

### Output Image Formats

The SDK provides access to streams of frames in several formats, some of which can be used simultaneously while others cannot.

#### Blended MSX RGBA 8888

Data is 480x640, RGBA 32-bit, row major, according to FLIR.

Provides a 480x640 upscaled image containing both colorized thermal data and visual light edges.

Inside the SDK, the visual light camera stream is fed to OpenCV 2 for edge detection, then aligned and overlaid on the thermal image. FLIR calls this [[MSX]], it can be useful as it allows physical edges to be seen even when the thermal image is unable to provide anything but a flat image. It can also add noise in some cases, and is effectively useless in low light or at night time.

#### Thermal RGBA 8888

Same as "Blended MSX RGBA 8888", but without the edges from the visual light camera.

#### 14-Bit Linear Flux

Data is 120x160, row major, little endian.

Like most of the other thermal image formats, this will automatically adjust span/gain to ensure that the image shows the hottest and coldest objects *in view* as the hottest/coldest objects in the image.

For example, if you point the camera at a wall with a mostly uniform temperature, you may see minor differences in the temperature of the wall surface (and probably a lot of noise). This makes it easy to highlight minor temperature differences, such as the studs behind a wall causing the wall surface over each stud to remain slightly colder or hotter than the rest of the wall.

If you then move your hand into view, the image will rapidly adjust to reflect the new hottest object in view, and the wall will look flatter instead.

#### Radiometric Kelvin x 100

Data is 120x160, row major, little endian.

Similar to 14-Bit Linear Flux, but the values are in `Kelvin * 100`.

This is the only format that can be used to get absolute temperature values, all of the others provide temperature data that is *relative* to other objects in view.

Temperature can be obtained by dividing the value of a pixel by 100, this gives you the absolute temperature in Kelvin.

To get Celsius from Kelvin, subtract `273.15`.

To get Fahrenheit from Celsius, multiply by `1.8` and add 32.

#### Visual JPEG

A compressed image from the visual light camera, not adjusted to align with the thermal sensor image. 

FLIR says they plan to remove this format from the SDK at some point.

#### Visual YCbCr

An image from the visual light camera, adjusted to align with the thermal sensor image.

### Application Approval

FLIR requires applications built with their SDK to be approved by FLIR before being published. This appears to be primarily a way for FLIR to retain control of the brand, but may also serve as a way to ensure that applications don't enable the hardware to be used in violation of dual-use technology regulations.
