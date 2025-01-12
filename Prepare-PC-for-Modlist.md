Welcome to the auriels-dream-ae wiki!
# Prepare PC for Modlist

These next steps are **NOT OPTIONAL**.

We doubt you need to do this since you likely already have this installed, but better safe than sorry. The package is required for MO2 and you can download it from [Microsoft](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads). Download the x64 version under "Visual Studio 2015, 2017 and 2019". [Direct link](https://aka.ms/vs/16/release/vc_redist.x64.exe) if you can't find it.

## Game version
This modlist requires that you own the Skyrim Anniversry Edition (Skyrim AE), with all the CC content. It will not work with the free mini upgrade that Skyrim Special Edition recived which includes some AE updates. You need the full AE version.

## Steam Config

### Set the Game Language to English

The install will fail if Skyrim is not installed in English. We **will not give support to people with a non-English game**. Wabbajack does not support SkyrimVR files in other languages either.
Open the Steam Properties window, navigate to the _Language_ tab, and select _English_ from the dropdown menu.

### Clean Skyrim

You can skip this step if you did not install Skyrim VR yet.  
Delete the following directories:

1. Open Steam
2. Right-click on “Skyrim Special Edition”
3. Choose: Properties → Local Files → Browse  
   ![Steam Folder](https://i.ibb.co/V33zFWt/steam-folder.png)
4. While leaving the explorer window open, uninstall the game through Steam.
5. Delete all leftover content in the folder. Do not reinstall yet.
6. Open Windows Search and copy/paste `%LOCALAPPDATA%`
7. Delete the Skyrim Special Edition folder.
8. Navigate to `Users\YOURNAME\Documents\My Games\`
9. Delete the Skyrim Special Edition folder.

# Install Folders

Check these paths carefully. There are several paths that are critical for Wabbajack lists to work correctly. Do not skip these.

### 1. SkyrimVR Install Folder

**NEVER** install Skyrim Special Edition in `C:\Program Files (x86)\Steam\steamapps\common\Skyrim Special Edition`.  
Instead, install Skyrim Special Edition in a folder similar to `C:\Steam\steamapps\common\Skyrim Special Edition` or `D:\Steam\steamapps\common\Skyrim Special Edition`.

**Why?**  
Windows and antivirus programs have a higher level of protection on certain folders. Installing SkyrimVR here can block the file manager we use to inject files directly into the SkyrimVR folder.  
If you messed this up and you decide to move the Skyrim folder after installing the modlist, make sure to also rerun Wabbajack to update the new paths.

If you need to install a second Steam library on the C drive, you can use [this tool](https://github.com/LostDragonist/steam-library-setup-tool/wiki/Usage-Guide) to add additional library folders to Steam.

### 2. Wabbajack Software Folder

Make sure you are running Wabbajack from a folder location such as `C:\Wabbajack\Wabbajack.exe` or `D:\Wabbajack\Wabbajack.exe`.  
If you downloaded Wabbajack and just double-clicked the `wabbajack.exe` file, then this program is now installed and running in your `C:\users\[your user name]\downloads` folder. This is a protected folder, so Windows and antivirus programs can block Wabbajack from running correctly, including issues with downloading or installing mods.

### 3. Modlist Install Folder

Make sure you created a folder on C: or D: (or similar drives) before starting the install.  
We suggest the following syntax:  
`C:\Modlists\ADAE` or `D:\Modlists\ADAE`.

### 4. Do Not Install Skyrim or the Modlist on an External Drive

This has a chance to cause issues with mods not being loaded or giving install/download issues.

## Install Skyrim

Open Steam and ensure that Skyrim is uninstalled. Otherwise, go back one step and clean it.  
Then, just install Skyrim Special Edition from Steam as described above.

You do not need to set the new folder to the default install location. You can if you would like. Simply having a new location is enough.  
After you have a new Steam Library folder outside of the `Program Files (x86)` location, you can install your Skyrim version. When you click to install, you should get a pop-up with a dropdown menu in which you can select where you would like to install the game. Simply select the newly created folder from this menu.

## Start Skyrim

This is a very important step. You need to launch the game and download all the CC content before the modlsit can be installed.

After you have done everything above and got a clean Skyrim installation ready, start the Launcher and let it do the initial graphics check.  
Do not worry about this part as the installation will replace these graphics settings.  
Start the game and exit once you're in the main menu. This will make sure that the CC content is download and wabbajack will be able to determin where Skyrim is installed after this.

# Install Wabbajack

Grab the latest release of Wabbajack from [here](https://www.wabbajack.org/#/) and place the `Wabbajack.exe` file in a _working folder_.  
This folder **must not** be in a _common folder_ like your Desktop, Downloads, or Program Files folder. Follow the advice above for good install folders.
