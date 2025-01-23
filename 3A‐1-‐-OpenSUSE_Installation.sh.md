This is the main script that shall be used in installing and configuring the packages and applications necessary for general use.

> [!NOTE]
>
> Since version 2, the script accepts arguments. Several arguments may not be applicable to a few users; therefore, those arguments can be omitted.

# What The Script Does

The script shall perform the following:

## 1. Check Internet connection

1. Pings `github.com`
2. If the website is reachable, the script shall download and install packages, applications, the `autoremove` alias and perform the cleanup.
3. If the website is not reachable, the script shall only install the `autoremove` alias and perform the cleanup.

## 2. Add Repositories for packages to be installed

 1. The following repositories are added
     1. Microsoft Edge
     2. Visual Studio Code
     3. GitHub Desktop
     4. VLC
 2. The Repositories are added and auto-refreshed, therefore, the GPG keys are automatically imported.

## 3. Installs the following:

1. Codecs installed from specified source*
    1. Packman
    2. Repository Main (OSS)
    3. opi
    4. VLC

2. KDE Utilities
    1. Krita (`krita`)
    2. KDE Connect (`kdeconnect-kde`)
    3. kdenlive (`kdenlive`)
    4. KDE Partition Manager (`partitionmanager`)
    5. Kvantum Theme Manager (`kvantum-manager`)

3. Microsoft Edge (microsoft-edge-stable) and Visual Studio Code (`code`)

4. GitHub Desktop (`github-desktop`) and Git (`git`)

5. Other System Utilities
    1. FDE Tools (`fde-tools`)
    2. Bleachbit (`bleachbit`)
    3. A small program to pass a menu structure across DBus (`libdbusmenu-glib4`)
    4. A program providing a way to load and enumerate PKCS #11 modules (`p11-kit-server`)

6. Gaming Components
    1. DXVK (`dxvk`)
    2. WINE (`wine`)
    3. Lutris Game Manager (`lutris`)
    4. Steam Client (`steam`)
    5. Game Mode for Linux (`gamemode`)

7. VLC Media Player (`vlc`) from VLC Repository

8. Discord using script (`Discord-Install.sh`)*

9. OpenRGB using script (`openRGB.sh`)*

10. Gigabyte Sleep Fix using script (`GigabyteDesktop_Sleep_Fix.sh`)*

11. Personalization using script (`Personalize.sh`)*

12. Removal of Flatpak components (`Remove_Flatpak.sh`)*

## 4. Install `autoremove` Alias
* A helpful alias added to the `bash.bashrc.local` to remove any packages that are not used by the system. Similar to `apt autoremove` command.

## 5. Perform Cleanup
  * Runs the `autoremove` command
  * Moves the generated log file to `$HOME` directory.

> [!NOTE]
>
> All actions indicated with an asterisk (`*`) is run only when the argument is passed to the script file.