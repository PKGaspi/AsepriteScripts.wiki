> This documentation is for **version [1.0](https://github.com/PKGaspi/AsepriteScripts/releases/tag/v1.0)**.

Generate and export every combination of layers inside groups. Only one layer
inside each group will be exported at a time. Commissioned by *AnomuraGame*.

## Usage

Keep your layers organized in groups. For every group there is, only one layer
at a time will show in every exported file, and one layer of every other group.
All possible combinations will be exported.

Layers outside groups are hidden in every combination. A group inside a group
counts as one more layer of its parent group: when it's chosen, its content is
exported as it looks in your sprite. Empty groups are ignored. If the sprite has
no groups with layers, the script shows an error.

Combinations are numbered starting from 1.

***Note***.- Large numbers of combinations require a long exporting time. Be
patient!

## Options

- *Output directory*: The folder where to export. It defaults to the folder of
  your sprite. Note that the selector asks for a file, not a folder, because
  Aseprite's API doesn't support folder selection: the folder of the selected
  file is used.
- *File name*: The name of every exported file. The possible formatters are:
	- `{spritename}`: The name of the sprite to export.
	- `{combination}`: The combination number. If the file name doesn't
	  include it, `_{combination}` is added at the end.
- *Export format*: File format of exported files.
- *Export scale*: The scale at which to export. The resolution of the file will
  be multiplied by this number. Useful for media sharing.
- *Only visible groups*: Only use groups that are visible in your sprite.
- *Save sprite*: If checked, the sprite is also saved to its current file.

## Example

- In a sprite with 3 layer groups, and 4 layers inside each group, the script
  will create and export a total of 4x4x4 = 64 combinations, named
  `{spritename}_1.png` to `{spritename}_64.png` with the default options.
