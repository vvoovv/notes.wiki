### Links
* [Blender Video Editing 2.8X series](https://www.youtube.com/playlist?list=PLjyuVPBuorqJb1AwUu-wh61cLWMBVWS3N) by Mikeycal Meyers
* [Beginner Video Editing Tutorial Using Blender 2.8](https://www.youtube.com/watch?v=bvr54FtfYl4) by Thilakanathan Studios
* [Blender as a Video Editor](https://www.youtube.com/playlist?list=PLxdnSsBqCrrG9vYaQMDE0A16c4M52b7vJ) by Christopher Lum
* [Blender Frenzy](https://www.youtube.com/channel/UC51VdYf0JdsZc6GlTWyzrBg/videos) channel
* [Blender 2.8 Video Editing](https://www.youtube.com/playlist?list=PLlXsqAWo0V6IiiThMKxaezET2sdO7grjQ) by [Waylight Creations](https://www.youtube.com/channel/UC38CQXaEkI4k_sQCIZOJJ0Q)

### Setting up the environment
* File -> New -> Video Editing

Settings in the _Output Properties_ of the _Properties_ editor type:
* File Format: FFmpeg video
* Container (in _Encoding_): MPEG-4
* Output Quality: Perceptually lossless
* Audio Codec: AAC

To display wave form for a sound strip:
* Select the sound strip. Check _Display Waveform_ on the right side bar

To preview low resolution video (also called proxy) for faster and smoother editing:
* Select the video strip
* Select _Proxy and Cache_ on the right side bar
* Check _Strip Proxy & Timecode_
* Check the option _25%_
* Press the button _Rebuild Proxy and Timecode Indices_
* Activate the right side bar on the preview window by pressing the `N` key
* Set _Proxy Render Size_ to _Proxy size 25%_

### Editing
To set a marker:
* Set the cursor to a desired frame
* Press the `M` key or _Marker_ -> _Add Marker_

To split a strip:
* Select the strip
* Set the cursor to a desired frame
* To set the cursor to the next or previous marker: _Marker_ -> _Jump to Next Marker_ or _Jump to Previous Marker_
* Press the `K` key

### Transition between strips
* Select the preceding strip (it must be selected first!)
* Select the following strip
* _Add_ -> _Transition_ -> _Cross_

### Useful shortcuts
* `PgUp` or `PgDn` move the cursor to the end or to the beginning of the active strip


### Preparation
An imported video may have a different frame rate thane the frame rate in Blender.This results in different lenght of video and audio strips.

* Check the frame rate of the imported video. For Windows: `RMB` -> Properties -> Details
* Set the Blender frame rate to the video's one: **Properties** area -> **Render** tab
* Set sync mode to AV-sync to syncronize video and audio strips: **Timeline** area -> Header -> set **Sync Mode** to **AV-sync**


It's impossible to import strips of varying frame rates. All videos must be converted to the same frame rate before importing them to Blender. Blender, ffmpeg, avidemux can be used for that task


`ALT` + `A` <br>
Play animation

`CTRL` + `MMB` <br>
Continuous zoom

`K` <br>
Soft cut

`SHIFT` + `K` <br>
Hard cut

`P` <br>
Interactively define frame range for a preview

`ALT` + `P` <br>
Clear the frame range for the preview set with `P`

`I` <br>
Insert a key frame for a property from the **Properties** panel. The cursor must be atop the property in question.

#### For Timeline area
`S` <br>
Set the start frame to the current cursor position

`E` <br>
Set the end frame to the current cursor position