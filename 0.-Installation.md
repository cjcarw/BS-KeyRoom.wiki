# Installation Guide

Follow these steps to install the BS KeyRoom mod on your DayZ server.

## Prerequisites
* A working DayZ server.
* FTP/File Manager access to your server files.

## Steps

1.  **Subscribe to the Mod**
    * First, subscribe to the BS KeyRoom mod on the Steam Workshop. This will download the mod files to your local machine.

2.  **Copy Mod Files to Your Server**
    * Locate the downloaded mod folder on your PC. It's usually in a directory like `C:\Program Files (x86)\Steam\steamapps\common\DayZ\!Workshop`. The folder will be named `@BS_KeyRoom`.
    * Upload the entire `@BS_KeyRoom` folder to the root directory of your DayZ server using your preferred FTP client or file manager.

3.  **Enable the Mod**
    * Add the mod to your server's startup parameters. This is typically a command line argument in your server's startup script (e.g., a `.bat` or `.sh` file).
    * Add `-mod=@BS_KeyRoom;` to the list of mods. Make sure to separate it from other mods with a semicolon (`;`).

    **Example Startup Line:**
    ```bat
    DayZServer_x64.exe -config=serverdz.cfg -port=2302 "-mod=@CF;@BS_KeyRoom;"
    ```

4.  **Initial Server Launch**
    * Start your server once. The mod will automatically generate its default configuration folders and files inside your server's profile folder (usually named `$profile:` or `sc`).
    * After the server has fully loaded, you can stop it to begin the configuration process.

## Next Steps

With the mod installed and the default files generated, you are ready to begin the [Initial Setup](https://github.com/cjcarw/BS-KeyRoom/wiki/Initial-Setup).