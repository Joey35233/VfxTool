# VfxTool
A tool for compiling and decompiling Fox Engine vfx files, which store compiled VFX node graphs.

## Usage
Drag and drop one or more .vfx files onto the .exe to unpack them to .xml files. Do the same with .xml files to repack them into .vfx format.

Use `-title GZ`, `-title TPP` or `-title SSD` to select the definitions folder for all input files. The option is case-insensitive and works with `-be` and `-verbose`. Without it, VfxTool selects GZ or TPP from the file version as before.

For Metal Gear Survive, specify `-title SSD` in both directions. The title selects `Definitions/Ssd` and leaves the format version unchanged. Version 2 files still use `version="TPP"` in XML.

```
VfxTool.exe -title SSD effect.vfx
VfxTool.exe -title SSD effect.vfx.xml
```

Re-export older XML from the original VFX files before editing. VfxTool looks up properties by their exact names. This update replaces numeric keys and corrects the order of several Ground Zeroes properties.

## On unsupported node types
The Definitions folder contains JSON metadata defining each VFX node type. These tell VfxTool how to unpack and repack the node types. When VfxTool encounters an unfamiliar node, it will tell you the offset in the file to help you find and reverse it. Just create a new JSON file in the format of the existing ones and the tool should be able to parse it next time you run the tool.

Fortunately, the format of VFX nodes is very regular and documented here: https://metalgearmodding.fandom.com/wiki/VFX#Nodes

If you have any corrections or new node definitions, please feel free to submit them so other users can make use of them. The definitions cover 110 TPP nodes, 113 Survive nodes and 80 Ground Zeroes nodes. The Ground Zeroes property names, order and type tags were checked against the PC `vfx_class_db.vfxdb` files. TrailShape still uses the numeric key `3243686304` in each title.

## Credits
* Joey for help with reversing the .VFX format.
* OldBoss for transcribing the wiki's VFX node data into JSON files
* caplag for reversing the following nodes: FxMultipleVectorNode, FxUpdateSleepControlNode, FxPlaneShapeNode, FxConstantMaterialNode, among many others, especially in GZ
* BobDoleOwndU for implementing read/write support for unknown1, also improving output path handling
