FLIR provides an official app for the FLIR One, available for both iOS and Android. 

The app supports live preview using different color palettes, and allows the user to take images and videos.

Recent versions of the app do not allow [[MSX]] to be disabled, unless the [[Pro|FLIR-One-Pro]] hardware is being used. This means plain thermal images cannot be obtained without using a 3rd party application.

Thermal data is still embedded in any images taken by the user.

### Cropping on second generation hardware

The FLIR One app crops the thermal image on second generation hardware, making it effectively 120x90 rather than 160x120. 

This appears to be an attempt to correctly align the thermal image with the visible light camera for [[MSX]] and eliminate the [[lens|Lenses]] distortion that appears around the edges.

3rd party apps using the SDK don't have this limitation, the full thermal image is available.