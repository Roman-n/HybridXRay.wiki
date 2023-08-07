The most recent changes are listed first.

`[Sequence of changes - from bottom to top]`

___
<details>
  <summary>
    <h1 align="center">
      SDK v.0.8.1b
    </h1>
  </summary>

## SDK 0.8.1b:
- [XrEngine] Support for animations of the new format (without compression). by Mortan.
- [LevelEditor] Fix grass in the editor.
+ Added default settings for editors:
    - Now by default, when you first start the editors, the editor windows will be with customized windows.
    - By default, editors in windowed mode have a resolution of 1280x800 - if the screen resolution is less than this resolution, the editors can start with broken window settings -> in this case, you have to manually configure everything yourself on a new one.
    - Default geometry render radius increased to 500m.
    - 'Far Plane' has been reduced to 1000m by default, lowering 'Far Plane' allows performance by enabling static light in LE.
- [LevelEditor]  Crash fix when clicking 'Align To Object' in Groups with an empty scene.
- Tooltips have been added to new features in AE, props have been added. In the future, it will be necessary to add hints to all functions.
- Added the ability to add tooltips to props.
- Tooltips have been added to all buttons on the menu bar, in two localizations.
- [ShaderEditor] 'Preview' and 'Item Properties' moved to 'UIRightBarForm'. For it is much more convenient to work when the properties are in a separate window.
- [ShaderEditor|ActorEditor] Added cleaning in props. So that when you change the item, there are no sections left from the previously selected items.
- [ParticleEditor] Added cleaning effects in props. So that when changing particles, there are no sections of effects from the last selected particles.
- The interface of all editors has been improved, made more convenient and similar to the original SDK.
+ Improved log.
    - Moved some logging output under "advanced logging" options in settings.
    - Fixed colors of messages in the log.
    - Extended logging is enabled by default. I also enabled the animations flag by default "force 16Bit".
+ [shaders] Fix shader bugs from LVutner:
    - Light stroke around objects when lit.
    - Problem with cloud shadows.
- [ActorEditor]  Drag'N'Drop in 'UIBoneForm', he is 'BonePart'.
- Fix loading / unloading materials in AE, thanks for the help abramcumner.
- Implementation of localization, in editors, into 2 En/Ru languages, switching added to the editors menu bar.
- Engine fix - when it could not load save texture on r3-r4.
+ [Splash]:
    - Splash has a progress bar and the display of download stages.
    - Added Splash on startup to all editors.
+ [Image Editor]:
    - The ability to independently specify the bump format.
    - Increased texture preview window.
    - 'RedImage' update, Image Editor is now fully functional. (thanks for RedPanda update)
    - At the same time, after the RedImage update, the engine on r3-r4 also started working.
    - Fixed update property list when changing texture type in 'ImageEditor'.[tsmp]
- Removed redundant projects.
- Formatting files(code) with customized .clang-format. Not everything and not everywhere, and not perfect - but better than it was.
- The icons of all editors and the engine have been redone and replaced.
- Setting up projects under 'PlatformToolset v141/v142/v143'. That is, support for VS2017-VS2022, tested on VS2019-VS2022. (Seen in OpenXRay)
- Fixed compilation of all projects, fixed almost all varnings.

___
## List of changes from other authors/projects:

### List of changes [XrayExportTool(VaIeroK)]:
- Fix loading render buffers. Ideally, they should be reloaded after changing the anti-aliasing type for rendering.
- Fixed ogf export without skeleton, optional normals.
- Scale saving for static objects.
+ Autodetect smoothing type.
    - Model anti-aliasing is automatically detected when the model is imported into AE, and the anti-aliasing flag is automatically set to match the model's anti-aliasing.
- The GSC static model export system has been rewritten, the limit on the number of polygons has been removed.
- Fixed the GSC mesh sorting curve.
- Edits for DM, scale for DM.
- Added separation of meshes if the mesh has more than 60000 vertices, 65535 most often knocked out because it was already too late to separate.
- Multithreaded Batch, runs 8 times faster than without multithreading.
- Stripify for static.
- A bit of multithreading(tbb).
- Setting up messages in the Log.
- tbb for static geometry.
- Added tbb.
- Scale support for boneless ogf, obj.
- Support SoC export ogf.
- SoC anti-aliasing support!
- Instead of crash `<!(Pos <= Size) && (Pos >= 0)` - log entry.
- Model scaling in Actor Editor - BORSCHT SDK.
- Added the necessary and cut out unnecessary model optimizations.
- Support for original model normals from Mortan.
- Brought stripify optimization under the flag, by default it is not needed.
- HQ Geometry+
- Optimize surfaces.
- Export animations without compression.
- Cut out skls optimization and animation key optimization.
- Ability to export animations with broken bone parts.

___
### List of changes [xraySdkEditors(tsmp)]:
- Redesigned editor icons.
- Fixed a crash when rendering waypoint links at the same point.
- Fixed incorrect behavior of the confirmation window.
- Fixed display of selection by particle frame.
- Extended team limit in rpoint to 31.
- We don't crash on animation errors.
- Fixed multiple file selection in dialogs.
- Fixed non-saving of window layout settings when the path to SDK contains Cyrillic and some symbols.
- Increased FRUSTUM_SAFE by 4 times (Crashed on giant locations with a bunch of portals when they were selected with a rectangle).
- Fixed wrong coordinates on screen when render quality is not 100%.
- Fixed crash when changing text properties of several objects with different values.
- Fixed setting value -1 instead of any input, for numeric properties with a maximum value of u32(-1).
- ChooseForm highlights the previously selected items when opened.
- Fixed launch with a working directory different from the sdk root on pure sdk 0.7 resources. Part of the paths in fs. ltx of the standard sdk 0.7 has add instead of root, and does not have add. We are considering such an option.
- Fixed crash when closing Level Editor.
- Fixed crash when pressing apply and ok in text properties.
- Close the text property editor by clicking "OK" if the saved value matches the entered one.
- Fixed non-closing Minimap editor window.
- Respawn time setting restored.
- Fixed work with the clipboard. Also, the editing of saving window layout settings has been redesigned differently.
- Updating the list of objects is moved to a separate thread.
+ [Library Editor]:
    - Implemented base Library Editor on ImGui.
    - Fixed display of a random number of polygons in the absence of a preview.
    - Реализовано превью в Library editor.
    - Library editor: creating a preview image.
    - Library editor: creating lod textures.
- Fixed a crash from the wrong sound type.
- Added flag setting for saved scene.
- Fixed rpoint spawn and env mod.
- Fixed a bug with incorrect saving of the number of objects.
- Fixed a crash on verification when there is no shader.
- Added a message when exporting a grid larger than the standard compiler and game can handle.

___
### List of changes [Graff46]:
- Fixed path when compiling DO
- Fixed adding the file extension (dds) of the grass texture of the location by simply adding a line. The `EFS_Utils::ChangeFileExt(LPCSTR src, LPCSTR ext)` function is buggy.
- Fixed incorrect search for the path to the file if there are dots in the folder names.

___
### List of changes [X-RAY - SDK(OMP fix v1)]:
- Fixed creation of portals on x64.
- Fixed the ability to rotate objects.
- Fixed severe lags when interacting with an object after changing something in Properties.
- Fixed possibility to create $rpoint.
- The number of Teams for $rpoint has been extended to 32 (for MP projects).
- Fixed GameType checkboxes.
- Fixed a crash when trying to name a Waypoint.
- Fixed situations when an object is not assigned a name (after saving/loading, _name crashed).
- Added missing options in Properties to Sound source.
- Added ability to load xrAI log after verify (facilitated search for incorrect nodes).
- The Focus on Selected button has been added to the Object List - to focus the camera on the selected object in the list.
- The Duplicate button has been added to the context menu (right-click) - duplicates the selected object.
- Added fix broken thm (taken from https://github.com/OGSR/OGSR-Engine).
- Increased maximum texture LOD size to 8192x8192.
- Increased the maximum Detail texture size to 8192x8192, the number of detail object to 512.
- Fixed color selection control (eg in sectors).
- Fixed a bug with the creation of a directory tree, which led to a crash if the file and the folder next to it had the same name. Also added a skip and a warning in case of an error in building the tree of directories/files.
- Added focus to Properties after selecting another object in the viewport.
- Increased maximum text length in TextView from 20 to 40.
- Fixed generation *_bump#.
- Texture compression has been accelerated.
- Added the ability to stretch the Image Editor.
- Added horizontal scroll to Image Editor.
- Fixed incorrect position in the viewport when changing the Quality parameter.
- Fixed incorrect search for the path to the file if there are dots in the folder names (taken from https://github.com/Graff46/XRayEngine).
- The color palette of editors has been changed.
- Fixed Object List at low or high resolutions (now fixed size and shared scroll added).
- Other minor changes.

</details>