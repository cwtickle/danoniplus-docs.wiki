# Audio Specifications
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