An easy and fast way of exporting every layer of a sprite into individual sprites.

## Usage

Have your sprite with multiple layers you want to be exported individually.
Execute the script and your layers will export in separate files. Hidden
layers are also exported. Reference layers are skipped and not exported.

## Options

- *Output directory*: The folder where to export. Note that you will specify a
  file, not a folder. This is because Aseprite's API doesn't support folder
  selection.
- *File name*: The name of every exported file. Supports the following formatter placeholders:
	- `{spritename}`: The name of the sprite to export.
	- `{layername}`: The name of the layer.
	- `{layergroups}`: The groups the layer is into.
- *Group separator*: The character used to separate the group names in file name.
- *Export format*: File format of exported files.
- *Export scale*: The scale at which to export. The resolution of the file will
  be multiplied by this number. Useful for media sharing.
- *Save sprite*: If checked, the full sprite will be saved in the output
  directory.

## Examples

With default options:
- A layer with name `layer1` will be exported as `layer1.png`.
- A layer with name `layer2` inside a group with name `group1` will be exported
  as `group1/layer2.png`.
- A layer with name `layer3` inside a group with name `group2`, which is inside
`group1`, will be exported as `group1/group2/layer3.png`.