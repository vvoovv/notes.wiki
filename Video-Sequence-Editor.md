### Links
* [Blender Beginners Tutorial: Basic Video Editing Using The Video Editor](https://www.youtube.com/watch?v=0Pe_u8zd2e0)
* [Гид по монтажу в Blender](http://multlabs.ru/blog/item/14-gid-po-montazhu-v-blender/14-gid-po-montazhu-v-blender.html)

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