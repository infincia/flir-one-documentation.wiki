The FLIR One hardware is essentially an embedded Linux device with a built-in FLIR Lepton module and a visual light camera.

The hardware inside includes an Atmel AT91SAM9X25 ARM SoC that handles the low level interface to the Lepton module, and provides a USB interface to an iOS or Android device.

Apparently all of the image processing is done by the [[SDK]] running on the phone. The Linux firmware is primarily just shuffling frames between the Lepton and the phone, and allowing the Lepton shutter to be manually cycled.

## Hardware

There are currently 3 (official) hardware generations, with a total of 8 specific hardware models available for different phone connections.

The original iPhone case design only fits the iPhone 5, but newer generations are a dongle instead, allowing them to be used with any recent iOS device and (almost) any Android device that supports USB OTG and can run the app.

| Model            	| Platform    	| Sensor     | Thermal Resolution       | Visible Resolution 	|
|------------------	|-------------	|------------|------------------	|----------------------	|
| [FLIR One][first] 	| iOS         	| Lepton 2   | 80x60   	                | 640x480  	        |
| [FLIR One 2][second]  | Android/iOS 	| Lepton 3   | 160x120 	                | 640x480        	|
| [FLIR One 3][third]   | Android/iOS 	| Lepton 2   | 80x60   	                | 1280x720       	|
| [FLIR One Pro][pro]	| Android/iOS 	| Lepton 3   | 160x120          	| 1280x720       	|

[first]: First-Generation-Hardware
[second]: Second-Generation-Hardware
[third]: Third-Generation-Hardware
[pro]: FLIR-One-Pro