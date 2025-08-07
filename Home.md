# Stop Motion OBJ Wiki
### Updated for version 2.3.0 (Blender 4.0+)

[Tutorial](#tutorial) | [What's new in 2.3.0](#whats-new-in-230) | [Version Compatibility](#version-compatibility) | [Download & Install](#download--install) | [Import a Sequence](#importing-a-mesh-sequence) | [Mesh Sequence Settings](#mesh-sequence-settings) | [Rendering](#rendering) | [Gallery](#gallery) | [Issues and Limitations](#issues-and-limitations) | [Troubleshooting](#troubleshooting) | [How to Support](#how-to-support)

# Tutorial
## Quick Start
<img src="images/wiki_2_3/cached_import_s2g_octree.gif" title="Quick Cached Sequence import">

Importing a mesh sequence is easy:
1. Click File > Import > Mesh Sequence
1. Navigate to the folder where your mesh sequence is stored
1. Select your file type and adjust your import settings
1. In the File Name box, provide the first few letters of the name of one of your mesh files
1. Leave the Cache Mode set to Cached
1. Click Select Folder and wait while your sequence is loaded

Once it’s finished loading, you’re done!

## Import a large/long sequence
<img src="images/wiki_2_3/streaming_import_s2g_octree.gif" title="Quick Streaming Sequence import">

If your sequence is very long or the individual mesh files are very large, you may need to import a [Streaming Sequence](#streaming). It’s not difficult but it requires a little more configuration:
1. Follow the first four steps found in the Quick Start instructions
1. Set the Cache Mode to Streaming
1. Click Select Folder and wait while the first frame of your sequence is loaded
1. Find Object Properties > Mesh Settings
1. Select a [Cache Size](#cache-size) for your sequence (pick the largest number of meshes that will comfortably fit in memory)

Once you start playing the animation, Stop Motion OBJ will automatically load meshes as-needed and remove meshes from the cache to maintain the requested Cache Size. If the sequence has more frames than the scene, make sure to update the End frame.

# What's new in 2.3.0
 - Fast sequence loading using Blender's new optimized OBJ, PLY, and STL importers
 - [Keyframe-based](#keyframed-sequences) mesh sequence playback
 - [Manual](#creating-a-mesh-sequence-manually) stop motion sequence creation
 - [Multiple sequence importing](#import-multiple-sequences-at-once)
 - [Mesh auto-export](#auto-export) for mesh sequence cleanup and export

# Version Compatibility
Version 2.3.0 is compatible with Blender 4.0 and later. It most likely will not work with older versions of Blender.

For Blender 4.0+, download the latest release [here](https://github.com/neverhood311/Stop-motion-OBJ/releases/latest).

For Blender 2.92-3.6.23, download [r2.2.0](https://github.com/neverhood311/Stop-motion-OBJ/releases/tag/v2.2.0) (no longer supported)

For Blender 2.91 and earlier, download [r2.1.1](https://github.com/neverhood311/Stop-motion-OBJ/releases/tag/v2.1.1) (no longer supported)

For Blender 2.79 and earlier, download [r1.1.1](https://github.com/neverhood311/Stop-motion-OBJ/releases/tag/0.2.79.2). (no longer supported)

# Download & Install
To download the latest version, go to [Releases](https://github.com/neverhood311/Stop-motion-OBJ/releases) and follow one of the links to where the script is hosted. There's a minimum donation to download the conveniently-packaged .zip file. If you do not want to donate to the project, you may also download the source code directly and install it manually.

See the official Blender instructions for installing a [3rd party add-on](https://docs.blender.org/manual/en/latest/editors/preferences/addons.html#rd-party-add-ons). You do not need to restart Blender after Stop Motion OBJ is installed.

# Importing a mesh sequence

<img src="images/wiki_2_3/SMO_import_settings.PNG" title="Import Settings" width="281" height="483">

## Overview
Stop Motion OBJ imports all files in a folder that match a given filename prefix. At a minimum, you must provide the path to the folder where the mesh files are contained (by navigating to it in the File Browser), and a common prefix for all of the mesh files in the sequence. Once you’ve navigated to the correct folder and provided a valid [File Name](#file-name) prefix , click Select Folder to import the sequence. Files are loaded in alphanumeric order and leading zeros are not necessary for correct file ordering.

## File Format
Three file formats are supported: OBJ, STL, and PLY. Select the format of your sequence using the File Format drop-down menu. Format-specific import settings will appear for each format (see below).
Transform
Pre-orient the sequence by changing the Forward and Up axes. This does not transform the actual vertices, it just applies a rotation to the sequence object.

## File Name
Provide the common prefix for the names of all the files in your sequence. For example, if your files are called “Frame0001.obj”, “Frame0002.obj”, and “Frame0003.obj”, then a File Name Prefix of “Frame”, “Fr”, or even “F” would be enough to match these files. However, if there were another file in the folder called “French.obj” and you don’t want to include it in the sequence, you must provide at least “Fra” as the File Name Prefix to exclude it.

## Import multiple sequences at once
Since the release of v2.2.0, it is possible to import multiple mesh sequences at once. Once imported, these sequences are treated as separate objects and must be configured individually. Note that each sequence in a multi-import must have the same file type.

Let's say you have three sequences: `sequence1`, `sequence2a`, and `sequence2b`. They're stored on disk like this:

```
C:/mesh_sequences
        |
        - sequence1
        |    |
        |    - frame00.obj
        |    - frame01.obj
        |    ...
        |    - frame99.obj
        |
        - sequence2
             |
             - 2a
             |  |
             |  - frame00.obj
             |  - frame01.obj
             |  ...
             |  - frame49.obj
             - 2b
                |
                - frame00.obj
                - frame01.obj
                ...
                - frame49.obj
```
To import all three sequences at once, start the import process like usual by going to File > Import > Mesh Sequence. In the file navigation window, navigate to the folder that is a common ancestor of all sequences. In this example, that folder would be `C:/mesh_sequences`. In the File Name box, type in a semicolon-separated list of the file name prefixes for each mesh sequence you want to import. The file name prefix mush also include the path from the current folder to the files in the sequence. In this example, you’d type `sequence1/frame;sequence2/2a/frame;sequence2/2b/frame`. Make sure the correct file format is selected (defaults to OBJ), choose your [Cache Mode](#cache-mode), then click Select Folder to start the import process. When the process is complete, you should have one mesh sequence object for each sequence you listed.

One more example: Let’s say you have two sequences but their files are all in the same folder, like this:
```
C:/mesh_sequences
        |
        - multi_sequence
            |
            - squares_00.obj
            - squares_01.obj
            ...
            - squares_99.obj
            - circles_00.obj
            - circles_01.obj
            ...
            - circles_99.obj
```
The import process is nearly the same, except that in this case the common ancestor folder is the `multi_sequence` folder. In this case, you would navigate to the `multi_sequence` folder itself, then for the File Name you’d simply type `squares;circles`.

## Cache Mode
### Cached
A Cached sequence means that all files in the sequence will be pre-loaded and stored in memory. The meshes will also be saved as part of the .blend file. Because all of the meshes are in memory, switching from one frame to the next is relatively fast and 24, 30, or 60fps playback is possible for simple meshes. However, if the combined size of the files in the sequence is very large, Blender may run out of memory and crash before the sequence is loaded. Stop Motion OBJ does not check to see whether the mesh sequence will actually fit within your RAM. If importing your sequence as Cached fails, or if you already know that it’s too large to fit in RAM, try Streaming mode (see below).

### Streaming
A Streaming sequence will pre-load only the first mesh in the sequence. Subsequent meshes in the sequence will be loaded only as-needed. You can adjust the sequence [Cache Size](#cache-size) to keep more than one mesh in memory. Once the cache is full, meshes are removed from the cache to make room for new meshes. This is especially useful if the meshes in your sequence are very large or the sequence is very long (or both).

### Material per Frame
If Material per Frame is unchecked, the material from the first mesh is stored in the sequence, then copied to each of the remaining frames in the sequence. For example, if you import a sequence with no materials and would like to create a new material for the entire sequence, you should leave Material per Frame unchecked so that the material is applied to every mesh in the sequence.

If Material per Frame is checked, each mesh in the sequence retains its own distinct material. For example, you would want to use this option if you have a sequence of photogrammetry scan data, since each mesh likely has its own unique texture and UVs.

### Relative Paths
Make mesh sequence file paths relative to the .blend file. This is especially important for [Streaming sequences](#streaming) since the meshes are loaded on the fly. For [Cached sequences](#cached), this is only relevant if you plan on using the [Reload Sequence](#reload-from-disk) operator.

## File Formats
Select a file format from the drop-down menu. Each format has its own import settings which will be available based on the format you’ve selected. Stop Motion OBJ uses the built-in file importers that ship with Blender.

### OBJ
The Image Search, Smooth Groups, Lines, Clamp Size, and Poly Groups settings work exactly as they do in the built-in OBJ importer. See the [official documentation](https://docs.blender.org/manual/en/2.80/addons/io_scene_obj.html) for information about these features. By default, the Keep Vert Order option is selected.

Some built-in OBJ import features have been disabled since they aren't compatible with the underlying design of Stop Motion OBJ. Specifically, Split by Object and Split by Group have been disabled since Stop Motion OBJ does not support multi-object sequences.

### STL
Scale, Scene Unit, and Facet Normals work exactly as they do in the built-in STL importer. See the [official documentation](https://docs.blender.org/manual/en/2.80/addons/io_mesh_stl.html) for information about these features.

### PLY
The built-in PLY importer offers no PLY-specific import settings so none are included in Stop Motion OBJ.

### X3D/WRL/VRML2
X3D and WRL (VRML2) sequences are possible, but only by using a third-party addon. As of Blender 4.1.0, native support for X3D and WRL (VRML2) has been removed. However, you can download a [user-maintained version](https://extensions.blender.org/add-ons/web3d-x3d-vrml2-format/) of the x3d importer/exporter. If this specific addon is installed, Stop Motion OBJ will recognize and properly load sequences with it.

# Creating a Mesh Sequence manually
In addition to importing mesh sequences, you may also create one within Blender manually. This is done by doing the following:

1. Select or create a mesh object.
1. Convert it to a mesh sequence. You can do this by either clicking `Object > Convert to Mesh Sequence` or by clicking `Object Settings > Stop Motion OBJ > Convert to Mesh Sequence`. Once it's been converted, it now behaves as a [Cached](#cached) sequence with one frame. The playback mode is set to [Keyframe](#keyframed-sequences) and there's a single keyframe set.
1. To make the next mesh in the sequence, advance the frame number and click `Object Settings > Stop Motion OBJ > Advanced > Duplicate Mesh Frame`. Aternatively, you may use the keyboard shortcut `Ctrl + Shift + D`. This duplicates the current mesh and creates a keyframe at the current frame number.
1. Modify the new mesh as needed.
1. Repeat this process until the desired mesh sequence is created.

Once created, you may use Blender's Graph Editor and/or Dopesheet to adjust the keyframes (see [Keyframed Sequences](#keyframed-sequences) for more info).

# Mesh Sequence Settings
Once your mesh sequence is loaded, you can adjust many settings related to playback, shading, and caching. These settings are found by selecting the mesh sequence, clicking on Object Properties, then opening the Mesh Sequence panel.

Mesh sequence settings for a Cached Sequence:

<img src="images/wiki_2_3/SMO_cached_sequence_settings.PNG" title="Cached Mesh Sequence Settings" width="214" height="518">

Mesh sequence settings for a Streaming Sequence:

<img src="images/wiki_2_3/SMO_streaming_sequence_settings.PNG" title="Streaming Mesh Sequence Settings" width="268" height="546">

## Playback
### Start Frame
The frame on which to start the mesh sequence. For example, if you want your sequence to begin playing on frame 12, set Start Frame to 12.

### Mode
Mode dictates how the sequence is played before and after the imported range of frames. There are four modes to choose from:
* “Blank” makes the object disappear before and after the sequence.
* “Extend” freezes the first and last frames of the mesh sequence.
* “Repeat” plays the sequence in an endless loop.
* “Bounce” plays the sequence forwards then backwards in an endless loop.
* "[Keyframe](#keyframed-sequences)" advances the sequence using keyframes.

### Keyframed sequences
Keyframed sequences allow you to arbitrarily control which mesh is displayed on any given frame. The mesh index is controlled by the `Active Mesh` parameter. Changing the value in this field will let you select which mesh is visible. You may add keyframes to the value of this field, like any other number field in Blender, by hovering over the field and pressing `I` on the keyboard or by right-clicking on the field and selecting `Insert Keyframe`. For more information, see [Editing Keyframes](https://docs.blender.org/manual/en/latest/animation/keyframes/editing.html).

The indices for the Active Mesh are 1-based, meaning that the first mesh has an index of 1, the second has an index of 2, etc.

<img src="images/wiki_2_3/SMO_keyframe_settings.png" width="277" height="133">

You may also edit the interpolation of the `Active Mesh` field using animation curves. When at least one keyframe is set on this field, the Active Mesh curve will appear in Blender's Graph Editor view when the mesh sequence is selected. See [Editing F-Curves](https://docs.blender.org/manual/en/latest/editors/graph_editor/fcurves/editing.html)

<img src="images/wiki_2_3/SMO_keyframe_active_mesh_curve.png" width="560" height="320">

### Speed
This allows you to adjust the playback speed of the sequence. This is especially useful for importing a sequence at one FPS, then rendering it at a different FPS. For example, if you have 15FPS Kinect scan data, but want to render it at 30FPS, then set the Speed to 0.5 (input FPS ÷ target FPS). Note that this doesn’t perform any interpolation; it’s either skipping frames or duplicating frames.

## Streaming Settings
This section only applies to [Streaming](#streaming) sequences.

### Cache Size
The Cache Size (measured in number of meshes) dictates how many meshes should be stored in memory at any given time. If you advance to a frame that is not yet loaded, the mesh for that frame is loaded on the fly. However, if you switch to a frame that has already been cached, it will load more quickly. The Cache Size should be small enough that the entire cache can fit within your RAM. Be aware that it is your responsibility to ensure the Cache Size is not too large. Too large a Cache Size may still result in Blender running out of memory and crashing.
Note: a Cache Size of 0 means that no meshes will be removed from the cache.

### Stream During Playback
When Stream During Playback is checked, new meshes will be loaded as soon as you advance to a frame with an un-cached mesh.

If Stream During Playback is unchecked, Stop Motion OBJ will not load any new meshes into the cache and simply display the most recent mesh.

For example, if you have a sequence of 200 frames, but only need 24 frames to set up your materials, lighting, etc., then set the Cache Size to 24, load the first 24 frames, then uncheck Stream Meshes During Playback. Now, it will smoothly display the meshes in your cache and not abruptly pause to load new meshes.
Note that this feature is disabled during rendering so that your final render includes the full mesh sequence.

### Auto-Export
You may import a mesh sequence with the purpose of modifying some or all of the frames, then exporting them back out to disk. When auto-export is enabled, the addon checks for changes made to the visible mesh and saves the updated mesh to disk if necessary. This check occurs whenever the frame number changes. Note that this operation can be slow, so make sure to disable it when not in use. Also note that the 3D view must be in either Object or Sculpt mode when you change the frame number. If you attempt to change the frame number while in Edit mode, the changes to the mesh will not be detected and the updated mesh will not be exported.

Choose whether to overwrite the existing mesh sequence (which overwrites the original files), or pick a different location for the updated meshes to be saved. **IMPORTANT:** When `Overwrite Source` is enabled, your original files will be replaced with the updated ones. You alone are responsible for backing up your mesh sequence so that data loss does not occur.

## Advanced
### Shading
By default, the Blender OBJ importer applies smooth shading to the mesh. Also, the STL and PLY importers apply flat shading to the mesh. The Smooth and Flat shading buttons set the shading mode for the entire sequence with one click. Note: As of v2.2.0, batch shading is supported for both Cached and Streaming sequences.

### Reload From Disk
If you have imported a Cached sequence, then made changes to the underlying mesh files (for example, if you lengthened or shortened the sequence, or you made changes to any of the meshes), click this button to clear out the existing sequence and reload the entire sequence from disk.

Note: Reload From Disk is only available for Cached sequences. Besides, this functionality is implicitly part of Streaming sequences.

### Bake Sequence
The Bake Sequence operator applies all playback settings to the sequence and converts the sequence into a group of objects with visibility keyframes. Once a mesh sequence is baked, the sequence no longer relies on Stop Motion OBJ to switch between meshes. This allows you to render a mesh sequence on a render farm or share a .blend file with someone who does not have Stop Motion OBJ installed.

Note: Mesh Sequence Baking is only available for [Cached Sequences](#cached).

### Delete Sequence
Because of an old design choice, if you delete a sequence object, only the currently-visible mesh will be deleted. The other cached meshes will remain in memory and in the .blend file, even after you save it. When you close and reopen your .blend file, Stop Motion OBJ will automatically detect and remove these remaining meshes. Click the Delete Sequence button If you would like to delete a sequence and clear out the cache immediately.

### Merge Duplicate Materials
If each mesh in the sequence imports its own separate material file, but the materials from frame to frame are meant to be the same material, this feature identifies and removes duplicate materials, and applies one single copy of the material to each mesh in the sequence. Material names must be in the following format: `material_name.<number>` where each material has the same name, up to a period `.` (e.g. `mat.001` and `mat.002` would be merged but `mat001` and `mat002` would not be merged since they lack a separating period `.`)

### Sequence Metadata
This section of the panel shows the location of the mesh sequence on disk and the number of meshes currently cached (for Streaming sequences).

### Sequence Version
The version of the addon that was used to create the currently-selected sequence. Down the road, this may be helpful for investigating backwards-compatibility bugs. Please include the Sequence Version in any issues you report.


# Rendering
Stop Motion OBJ is compatible with both the Cycles and Eevee renderers.

### Rendering Caches Sequences
No special care is usually requried to render an animation of a [Cached](#cached) sequence. Simply hit `Ctrl + F12` or click `Render > Render Animation`. If, for some reason, Blender crashes while rendering, try locking the interface before rendering: Render > Lock Interface. While not strictly requried, it is good practice to render to still frames instead of directly to videos so that you don’t lose progress if Blender crashes.

<img src="images/wiki_2_3/SMO_render_lock_interface.png" title="Don't forget to lock the interface for rendering" width="226" height="186">

### Rendering Streaming Sequences
Blender's built-in Render Animation command is not suitable for rendering [Streaming](#streaming) sequences. You must use Stop Motion OBJ's `Render Mesh Sequence Animation` operator. This operator ensures that Blender properly loads and waits for each streamed frame of the sequence. If you try to render a Streaming sequence with the built-in command, the addon will most likely fail to load new frames and the sequence will appear frozen in the final animation. To ensure a successful render, first render a quick sequence of thumbnails (lower resolution, fewer samples) to check that the sequence is loading properly before committing to a final render.

This custom render operator works only when initiated from the Blender GUI. As of v2.3.0 of this addon, it is not possible to render Streaming sequences using the command-line.

Note that this special operator is not required for rendering a single frame.

<img src="images/wiki_2_3/SMO_render_sequence_animation.png" title="Use the custom mesh sequence render loop for streaming sequences" width="234" height="191">

#### Cancel a Render job
To cancel a render job, simply click the X button on the render window (not the main Blender window). If it opens a new render window and continues to render the next frame, try pressing `Esc`.

For more background, see
[https://projects.blender.org/blender/blender/issues/114641](https://projects.blender.org/blender/blender/issues/114641)

# Gallery
|||
|--|--|
|<img src="images/wiki_2_3/lee_perry_smith_256.gif"/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Provided by Lee Perry Smith from [Infinite Realities, ltd](https://ir-ltd.net/) and [AEONX](https://aeonx.com/). This animation is composed of 223 frames, at an average of 300K triangles per frame. On disk, there is 13.8GB of mesh data and 2.18GB of (compressed) texture data. This sequence was imported as a Streaming sequence since it would be difficult to fit the entire sequence in memory.|
|[<img src="images/wiki_2_3/mike_brondbjerg_s2g_neural_256.gif"/>](https://vimeo.com/264677943)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Provided by Mike Brondbjerg. Each frame has a different texture map. Because GIFs tend to introduce color banding, please check out the [video on Vimeo](https://vimeo.com/264677943) for better quality.|
|<img src="images/wiki_2_3/water_splash_256.gif"/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Provided by [XC Engineering](https://www.xceng.com/en/). The fluid sim was created and meshed in [FLOW-3D](https://www.flow3d.com/).|
|<img src="images/wiki_2_3/frank_dsouza_256.gif"/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Provided by [Franklyn D'souza](https://twitter.com/franklynd/status/1231625663095934977). This fluid sim was created in Houdini, then exported as an .obj sequence.|
|<img src="images/wiki_2_3/day_107_256.gif"/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Created by Justin Jensen (me) using [Fourveo](https://www.researchgate.net/publication/325426062_Fourveo_Integration_of_4D_Animation_into_Conventional_3D_Animation_Workflows). This is a visualization of 4D geometric shapes passing through 3D space.|
|<img src="images/wiki_2_3/day_109_256.gif"/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Created by Justin Jensen (me) using [Fourveo](https://www.researchgate.net/publication/325426062_Fourveo_Integration_of_4D_Animation_into_Conventional_3D_Animation_Workflows). This is a visualization of 4D geometric shapes passing through 3D space.|


# Issues and Limitations
### Rendering Streaming Sequences requires custom render loop
Streaming sequences must be rendered using the new custom [render operator](#rendering-streaming-sequences). This operator is available only in the GUI, so it is not possible to render Streaming sequences via command line. If command-line rendering of Streaming sequences is more important to you than using the latest version of Blender, I suggest you use the old version of the addon ([version 2.2.0](https://github.com/neverhood311/Stop-motion-OBJ/releases/tag/v2.2.0)), which supports Blender 3.6.

### No motion blur
Cycles motion blur depends on motion of objects between frames. With a mesh sequence, there is nothing in between frames; it's like a stop motion animation.

### Relative paths before saving .blend
If you open a new instance of Blender, import a mesh sequence, and enable [Relative Paths](#relative-paths) BEFORE saving a .blend file, the paths will not be relative until the next time you save your .blend file. To work around this, either save a .blend file BEFORE importing a mesh sequence, or save your .blend file twice in a row after importing a mesh sequence before.

### Duplicating a sequence
It is possible to duplicate a mesh sequence using the standard Blender operator (Shift + D). However, the duplicated sequence will not duplicate the meshes of the original; they share the same mesh data. Therefore, if you [deep delete](#delete-sequence) one sequence, the duplicate will also be deleted. Likewise, if you edit the vertices of a mesh in one sequence, the same change will appear in the duplicated sequence.

### Auto-export supports only one mesh sequence
When using the auto-export feature, only one mesh sequence may be loaded for this feature to work properly.

# Troubleshooting
### Blender sometimes crashes while rendering a scene with a mesh sequence
This is a known issue and can be reduced (if not eliminated) by locking the interface during rendering (Render > Lock Interface). Other Blender addons experience a similar issue: https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Scene-Troubleshooting#blender-often-crashes-suddenly-or-does-not-apply-transforms-while-rendering

### While rendering, the same mesh appears multiple times, as if the sequence is frozen
This is another known issue brought on by a change to the built-in OBJ importer introduced in Blender 3.3.0. This is more likely to occur when rendering a [Streaming](#streaming) sequence. You must render your sequence with Stop Motion OBJ's [custom render operator](#rendering-streaming-sequences). Command-line rendering doesn't solve this issue.

### While editing, my streaming sequence is frozen and not loading new meshes
Make sure that the [Stream During Playback](#stream-during-playback) checkbox is checked.

### Exporting to Alembic and/or FBX doesn’t work
Mesh sequence exporting is not officially supported. However, some users have had luck exporting to Alembic. See this [BlenderArtists message](https://blenderartists.org/t/stop-motion-obj-obj-stl-ply-sequence-importer/670105/87) that describes the workaround.
Exporting to FBX has been requested many times. I’ve tried many things to get this working, with no luck so far. Once Unity supports [FBX files with constant interpolation](https://answers.unity.com/questions/1733588/can-i-import-fbx-with-constant-step-interpolation.html), we might be able to get this working finally.

### Blender freezes when importing a mesh sequence
Don't worry, it's probably still importing. Blender removed the cursor progress indicator at some point between 3.6 and 4.0. Stop Motion OBJ is still loading your sequence but no progress will show until it's fully loaded. If it's taking too long, try importing as a [Streaming](#streaming) sequence instead.

### I deleted a large mesh sequence but my .blend file is still huge
Make sure to use the [Delete Sequence](#delete-sequence) button to delete a mesh sequence. If you forgot to do that, just save your .blend file, then close and reopen Blender. Once you reopen your .blend file, Stop Motion OBJ should clean up the extra data.

### My materials are permanently messed up when I start the animation
Try re-importing the mesh sequence and check the [Material per Frame](#material-per-frame) option.

### My mesh sequence doesn't work with physics
Physics in mesh sequences is not officially supported. That being said, there is a workaround to treat your mesh sequence as a rigid body. To do this, select your sequence and enable Rigid Body physics. Set the Type to "Passive". Under Collisions, set the Shape to "Mesh" and set the Source to "Base". The mesh sequence will not be affected by physics, both other objects will be able to collide with it.

### The reported memory usage is much larger than my entire mesh sequence
This is expected. In order to support Undo/Redo functionality, Blender maintains old versions of your scene in memory so that you can revert to them if you decide to undo an action. In the case of large mesh sequences, the undo history can fill up quickly. If Blender crashes, try adjusting the [undo memory limit](https://docs.blender.org/manual/en/latest/editors/preferences/system.html#memory-limits).

### I’m having a problem with Stop Motion OBJ but I don’t see the solution here
I’m really sorry about that. Take a look at the [BlenderArtists thread](https://blenderartists.org/t/stop-motion-obj-obj-stl-ply-sequence-importer) and the [open issues](https://github.com/neverhood311/Stop-motion-OBJ/issues) to see if others have had the same problem. If not, please file a bug on the repository or message me on BlenderArtists.

# How to Support
Stop Motion OBJ wouldn’t be possible without your help. If you find this add-on helpful, please consider donating to support further development. Everything helps.

- [Itch.io](https://neverhood311.itch.io/)
- [Ko-fi](https://ko-fi.com/stopmotionobj) (buy me a coffee)
- Post your results to social media and tag with [#stopmotionobj](https://twitter.com/search?q=%23stopmotionobj&src=typed_query)
- Report bugs on the [issues](https://github.com/neverhood311/Stop-motion-OBJ/issues) page or on the [BlenderArtists thread](https://blenderartists.org/t/stop-motion-obj-obj-stl-ply-sequence-importer/670105)