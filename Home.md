### Installation
To install any of the mods described in this wiki:

1. Make sure you have the [PythonSDK](https://github.com/bl-sdk/PythonSDK) installed.
2. Find the mod(s) you want to install and download them *and* their requirements. If you miss a requirement then any mods depending on it simply won't load.
3. Open the SDK Mods folder. This should be one of the folders you extracted while installing the SDK - `[steam]\Borderlands [2|TPS]\Binaries\Win32\Mods`. ~~You can also find it by pressing `O` when you have the "General" mod selected~~ (currently broken).
4. Open each of the zip files you downloaded, and extract the folder(s) inside them to the SDK Mods folder. Only move the whole folder, do not move files individually.
5. Restart the game.

By default you can assume that all mods are compatible with both BL2 and TPS. When this is not the case it will be explicitly stated.

### Mods vs Libraries
The sidebar is split into two sections, "Mods" and "Libraries". These are installed the exact same way as each other. The difference comes from their functionality: Libraries are tools for developers, which simplify the code in their own mods. Libraries do not provide any functionality without another mod using them. You only need to install a library if one of the other mods you're installing requires it.