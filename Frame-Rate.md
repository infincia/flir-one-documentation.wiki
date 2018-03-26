### Frame rate

All FLIR One hardware has a maximum frame rate of ~8.7Hz, controlled by the Lepton module inside. 

The [[microbolometer|https://en.wikipedia.org/wiki/Microbolometer]] sensor *inside* the Lepton is refreshed at a higher frame rate, but the Lepton module will only *output* < 9fps of thermal image data, regardless of the apparent frame rate.

The frame rate *cannot* be changed in software or firmware, it is likely a one-time programmable fuse set during manufacturing to ensure the device cannot be repurposed in a way that would circumvent dual-use technology regulations (e.g. [ITAR](https://en.wikipedia.org/wiki/International_Traffic_in_Arms_Regulations)).

There appears to be a variant of the Lepton module that can provide the full 30Hz frame rate, but they are not available for purchase in small quantities like the 9Hz version.
