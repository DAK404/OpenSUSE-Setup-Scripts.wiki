> [!NOTE]
>
> This is an optional script, it is only "cosmetic" in nature, and does not affect the performance or functionality of the system.

This is a script that will install the Colloid theme ([GTK](https://github.com/vinceliuice/Colloid-gtk-theme), [Kvantum, Plasma](https://github.com/vinceliuice/Colloid-kde)) and [icons](https://github.com/vinceliuice/Colloid-icon-theme) by [Vinceliuice](https://github.com/vinceliuice).

Since the theme is available for both GTK+ and QT applications, the theme will look uniform across applications.

The script installs custom wallpapers from the `./custom-wallpapers` directory into `/usr/share/wallpapers`. It also installs the MacOcean sound theme, which is the KDE Plasma Ocean theme with the Mac startup sound. Additionally, the script places `login_tasks.sh` in the `~/.scripts` directory for use in the Auto Start section of Plasma settings to run a script at startup.

Finally, the script shall remove all the downloaded zip files in the working directory.