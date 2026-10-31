> This documentation is for **version [1.0](https://github.com/PKGaspi/AsepriteScripts/releases/tag/v1.0)**.

Welcome to my collection of Aseprite Scripts. They all aim to save you time
doing specific and repetitive tasks. Here you can find information about how
to install the scripts and how to use them.

## Installation

1. Download or clone this repository.
1. In Aseprite, go to File -> Scripts -> Open Scripts Folder.
1. Copy the content of this repository's script folder into the opened script
   folder.
1. In Aseprite, go to File -> Scripts -> Re-scan Scripts Folder.

## Scripts

Here is a list with all the current scripts and how to use them:
- [Export Layers](https://github.com/PKGaspi/AsepriteScripts/wiki/Export-Layers)
- [Export Slices](https://github.com/PKGaspi/AsepriteScripts/wiki/Export-Slices)
- [Export Combinations](https://github.com/PKGaspi/AsepriteScripts/wiki/Export-Combinations)

Even if some options may look complicated, they are all set in a default value
so that they work straight away. If you're looking for more advanced and
specific ways of export, take a look at them.  

The scripts require Aseprite v1.3 or newer. Version 1.0 was last tested on
Aseprite v1.3.18.

## Good to know

- All scripts work on a temporary copy of your sprite, so your sprite is never
  modified (and no undo history is added) unless you check *Save sprite*.
- Each script remembers the last output directory, file name, format and scale
  you used. They're saved in a `<script name>.settings.json` file next to the
  scripts. Delete it to go back to the defaults.
- Animated sprites exported as PNG or JPG are saved as one file per frame, with
  the frame number at the end (`name_1.png`, `name_2.png`, ...). GIF exports
  keep the animation in a single file.
