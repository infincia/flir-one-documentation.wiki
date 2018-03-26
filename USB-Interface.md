*note: this page is very incomplete*

The FLIR One uses USB for the interface between the dongle and the phone.

There are 3 USB endpoints, which FLIR refers to as `fileio`, `config`, and `frame`.

## FileIO

This is likely for uploading new firmware to the device, but may also be used to pull the configuration file from the device as well.

## Config

Likely used for low bandwidth configuration and status information, such as the
remaining battery life, charge state, and for manually activating the shutter.

## Frame

Likely a high bandwidth channel for frame data from both the Lepton module and
visible light camera.
