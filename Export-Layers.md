> This documentation is for **version [1.0](https://github.com/PKGaspi/AsepriteScripts/releases/tag/v1.0)**.

An easy and fast way of exporting every layer of a sprite into individual sprites.

## Usage

Have your sprite with multiple layers you want to be exported individually.
Execute the script and your layers will export in separate files. Hidden
layers are also exported, unless *Only visible layers* is checked. Reference
layers are skipped and not exported.

## Options

- *Output directory*: The folder where to export. It defaults to the folder of
  your sprite. Note that the selector asks for a file, not a folder, because
  Aseprite's API doesn't support folder selection: the folder of the selected
  file is used.
- *File name*: The name of every exported file. Supports the following formatter placeholders:
	- `{spritename}`: The name of the sprite to export.
	- `{layername}`: The name of the layer.
	- `{layergroups}`: The groups the layer is into, each one followed by the
	  group separator.
	- `{groupseparator}`: The group separator.
- *Group separator*: The character used to separate the group names in file
  name. The default is the path separator of your system, which exports each
  group into its own folder.
- *Export format*: File format of exported files.
- *Export scale*: The scale at which to export. The resolution of the file will
  be multiplied by this number. Useful for media sharing.
- *Export as spritesheet*: Export each layer as a spritesheet with all its
  frames instead of a single image. When checked, these options appear:
	- *Trim Sprite*: Remove the empty space around the whole sprite.
	- *Trim Cells*: Remove the empty space around each frame.
	- *Trim Grid*: Trim to the grid cells instead of the pixels.
	- *Split Tags*: Put each tag in its own row (*To Rows*) or column
	  (*To Columns*).
	- *Merge duplicates*: Use a single frame for identical frames.
- *Trim*: Crop each exported layer to its visible pixels. Fully transparent
  layers are skipped. Not available when exporting spritesheets.
- *Exclude layers with prefix*: Skip layers and groups whose name starts with
  the given *Prefix* (`_` by default).
- *Only visible layers*: Skip layers and groups that are hidden in your sprite.
- *Save sprite*: If checked, the sprite is also saved to its current file.

## Examples

With default options:
- A layer with name `layer1` will be exported as `layer1.png`.
- A layer with name `layer2` inside a group with name `group1` will be exported
  as `group1/layer2.png`.
- A layer with name `layer3` inside a group with name `group2`, which is inside
`group1`, will be exported as `group1/group2/layer3.png`.