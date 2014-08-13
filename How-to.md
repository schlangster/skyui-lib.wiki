## Installing
1. Download the library
2. Unpack the archive to /Skyrim/Data/

## Using
The recommended way to use the library is to attach the API script (UILIB_N, where N is replaced by the version number) to the same form as the one your script, which will make use of the library, is attached to.

The ShowNotificationIcon function can display .dds and .swf files. These files should be placed in /Data/Interface/Exported/.

## Packaging
SkyUILib is designed to have its files included in mods that use it. The files can be supplied as an additional package alongside a mod, but they can also be included in the main mod package.

Include the following files depending upon the version of the library you are using in your mod:

**Version 1**
```
/Data/Interface/Exported/uilib/UILIB_1_notificationarea.swf
/Data/Interface/uilib/buttonArt.swf
/Data/Interface/uilib/UILIB_1_ListMenu.swf
/Data/Interface/uilib/UILIB_1_TextInputMenu.swf
/Data/Scripts/UILIB_1.pex
```