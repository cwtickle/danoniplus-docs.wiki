**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/Audio)** 

| [< Local storage specification](./LocalStorage) | **Audio Specification** | [Velocity change &amp; Motions >](./SpeedChange) |

# Audio Specification
- Sound playback in *Dancing Onigiri* "CW Edition" uses Web Audio API as much as possible to minimize sound playback delay. 
However, there are cases where the Web Audio API specification does not allow for this. HTML Audio elements are used in some cases.

## Patterns that support Web Audio API
- :heavy_check_mark: supported / :x: unsupported (Substitute with HTML Audio)
- To reduce playback delay both locally and remotely, it is faster to encode the music data in base64.

* js, txt format (with encoding) is the data encoded with the music data.   
[the Dan-Oni-Js music data conversion tool](https://github.com/suzme/danoni-base64) can create text data encoded with music files.

|    |mp3, ogg format|js, txt format (with encoding)|
|----|----|----|
|Local file (How to open html directly)|:x:|:heavy_check_mark:|
|Local server ([How to set up a server using Xampp](HowToLocalPlay))|:heavy_check_mark:|:heavy_check_mark:|
|Remote server (Uploaded and published on the Web)|:heavy_check_mark:|:heavy_check_mark:|

## Limitations when using the Audio element in HTML
- HTML Audio is more limited in functionality than the Web Audio API.

- :heavy_check_mark: No issue / :warning: Some functions not available / :x: Not available

||Web Audio API|HTML Audio|
|----|----|----|
|Displacement of chart position due to fade-in|:heavy_check_mark:<br>No misalignment|:warning:<br>May be shifted depending on the sound source|
|Volume setting|:heavy_check_mark:<br>No issue|:heavy_check_mark: (Windows) No issue<br>:x: (Mac / iPad) Always 100%|
|Fade-in volume|:heavy_check_mark:<br>No issue|:heavy_check_mark: (Windows) No issue<br>:x: (Mac / iPad) No fade-in|
|Fade-out volume|:heavy_check_mark:<br>No issue|:heavy_check_mark: (Windows) No issue<br>:x: (Mac / iPad) No fade-out|
|Decimal Adjustment|:heavy_check_mark:<br>valid|:x:<br>invalid|

## Differences in how to start playing on iOS
- In the case of iOS, it is not possible to automatically play a music without user operation. For this reason, a start confirmation button is added just before the start only for iOS.

| [< Local storage specification](./LocalStorage) | **Audio Specification** | [Velocity change &amp; Motions >](./SpeedChange) |
