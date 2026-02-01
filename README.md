# am frontend


DESCRIPTION: A command line utility to install and manage AppImages and other 
 portable programs for GNU/Linux thanks to its AUR-inspired database.
 
 OPTIONS:
 
 about, -a
 
 		am -a {PROGRAM}
 
 Description: Shows more info about one or more apps.
 
 apikey
 
 		am apikey {Github Token}
 		am apikey delete
 
 Description: Accede to github APIs using your personal access tokens. The file 
 named "ghapikey.txt" will be saved in /var/home/tj/.local/share/AM. Use "del" 
 to remove it.
 
 backup, -b
 
 		am -b {PROGRAM}
 
 Description: Create a snapshot of the current version of an installed program.
 
 clean, -c
 
 		am -c
 
 Description: Removes all the unnecessary files and folders.
 
 clone, --clone
 
 		am --clone
 		am --clone -i
 		am --clone -i --system
 		am --clone -i --user
 
 Description: Clone the list of installed apps to an "am-clone.source" file, or 
 search for an existing one on the desktop (priority), in /var/home/tj, or 
 across the entire system and removable devices. Add "-i" or "install" if you 
 want to install or add the listed apps to a new configuration, to share it with 
 anyone on other PCs and configurations. Add the "--system" or "--user" flag if 
 you want all listed apps to be installed system-wide or locally respectively.
 
 You can also set the path to a custom file by exporting the $CLONE_FILE 
 variable.
 
 config, -C, --config
 
 		am -C {PROGRAM}
 
 Description: Set a dedicated $XDG_CONFIG_HOME for one or more AppImages.
 
 downgrade, --rollback
 
 		am --rollback {PROGRAM}
 
 Description: Download an older or specific app version.
 
 download, -d
 
 		am -d {PROGRAM}
 		am -d --convert {PROGRAM}
 
 Description: Download one or more installation scripts to your desktop or 
 convert them to local installers for "AppMan". To test the scripts, use the "am 
 -i '/path/to/script'" command or enter the directory of the script and run the 
 "am -i ./script" command, even using dedicated flags, if necessary (see "-i").
 
 extra, -e
 
 		am -e user/project {APPNAME}
 		am -e user/project {APPNAME} {KEYWORD}
 
 Description: Install AppImages from github.com, outside the database. This 
 allows you to install, update and manage them all like the others. Where 
 "user/project" can be the whole URL to the github repository, give a name to 
 the program so that it can be used from the command line. Optionally, add an 
 "univoque" keyword if multiple AppImages are listed.
 
 files, -f, -fi
 
 		am -f
 		am -f --byname
 		am -f --less
 
 Description: Shows the list of all installed programs, with sizes. By default 
 apps are sorted by size, use "--byname" to sort by name. With the option 
 "--less" it shows only the number of installed apps. Option "-fi" only shows 
 installed apps, not the AppImages integrated with the "--launcher" option.
 
 help, -h
 
 		am -h
 
 Description: Prints this message.
 
 hide
 
 		am hide {PROGRAM}
 
 Description: Prevents an installed application from being shown or managed by 
 "am".
 
 home, -H, --home
 
 		am -H {PROGRAM}
 
 Description: Set a dedicated $HOME directory for one or more AppImages.
 
 -HC, -CH
 
 		am -HC {PROGRAM}
 
 Description: Set dedicated $HOME and $XDG_CONFIG_HOME directories for one or 
 more AppImages.
 
 icons, --icons
 
 		am --icons {PROGRAM}
 		am --icons --all
 
 Description: Allow installed apps to use system icon themes. You can specify 
 the name of the apps to change or use the "--all" flag to change all of them at 
 once. This will remove the icon path from the .desktop file and add the 
 symbolic link of all available icons in the 
 /var/home/tj/.local/share/icons/hicolor/scalable/apps directory. The "--icons" 
 option can be used as "flag" in the "-i" and "-ia" options.
 
 install, -i
 
 		am -i {PROGRAM}
 		am -i --debug {PROGRAM}
 		am -i --force-latest {PROGRAM}
 		am -i --icons {PROGRAM}
 		am -i --sandbox {PROGRAM}
 
 	Third-party databases:
 
 		am -i --busybox {PROGRAM}
 		am -i --python {PROGRAM}
 		am -i --appbundle {PROGRAM}
 		am -i --soarpkg {PROGRAM}
 
 Description: Install one or more programs or libraries from the list. With the 
 "--debug" option you can see log messages to debug the script. For more details 
 on "--force-latest", see the dedicated option, below. Use the "--icons" flag to 
 allow the program to use icon themes. The "--sandbox" flag allows you to set 
 sandboxes for AppImage packages. It can also be extended with additional flags 
 (see third-party flags, at the bottom of this message).
 
 install-appimage, -ia, -ias
 
 		am -ia {PROGRAM}
 		am -ia --debug {PROGRAM}
 		am -ia --force-latest {PROGRAM}
 		am -ia --icons {PROGRAM}
 		am -ia --sandbox {PROGRAM}
 		am -ias {PROGRAM}
 
 Description: Same as "install" (see above) but for AppImages only. Option 
 "-ias" (aka Install AppImage & Sandbox) is equivalent to "-ia --sandbox", to 
 set sandboxes for AppImage packages.
 
 list, -l
 
 		am -l
 		am -l --appimages
 		am -l --portable
 		am -l --all
 
 	Third-party databases:
 
 		am -l --busybox
 		am -l --python
 		am -l --appbundle
 		am -l --soarpkg
 
 Description: Shows the list of all the apps available. Without flags only shows 
 the apps in the "AM" database, add the "--appimages" to show only the AppImages 
 or "--portable" to show other formats from the "AM" database. The "--all" flag 
 allows you to consult the set of all supported third-party databases. It can 
 also be extended with additional flags (see third-party flags, at the bottom of 
 this message).
 
 lock
 
 		am lock {PROGRAM}
 
 Description: Prevent an application being updated, if it has an"AM-updater" 
 script.
 
 newrepo, neodb
 
 		am newrepo add {URL}\{PATH}
 		am newrepo select
 		am newrepo on\off
 		am newrepo purge
 		am newrepo info
 
 Description: Set a new default repo, use "add" to append the path to a local 
 directory or an online URL, then use "select" to use it by default, a message 
 will warn you about the usage of this repo instead of the default one. Use 
 "on"/"off" to enable/disable it. Use "purge" to remove all 3rd party repos. Use 
 "info" to see the source from where installation scripts and lists are taken.
 
 nolibfuse
 
 		am nolibfuse {PROGRAM}
 
 Description: Convert old AppImages and get rid of "libfuse2" dependence.
 
 overwrite, -o
 
 		am -o {PROGRAM}
 
 Description: Overwrite apps with snapshots saved previously (see "-b").
 
 query, -q, search
 
 		am -q {KEYWORD}
 		am -q --all {KEYWORD}
 		am -q --appimages {KEYWORD}
 		am -q --portable {KEYWORD}
 		am -q --pkg {PROGRAM-1} {PROGRAM-2}
 
 Description: Search for keywords in the list of available applications, add the 
 "--appimages" option to list only the AppImages, "--portable" option to list 
 only the portable apps or add "--pkg" to list multiple programs at once. The 
 "--all" flag allows you to consult the set of all supported databases.
 
 reinstall
 
 		am reinstall
 		am reinstall --all
 
 Description: Reinstall only programs whose installation script has been 
 modified in AM's online database. Use the "--all" flag to reinstall everything 
 instead.
 
 NOTE, this only works with the "AM" database. Apps installed with the "-e" 
 option and custom scripts created with the "-t" option are not supported.
 
 relocate, --relocate
 
 		am --relocate
 
 Description: Remove and reinstall local/AppMan apps to a new location.
 
 remove, -r
 
 		am -r {PROGRAM}
 
 Description: Removes one or more apps, requires confirmation.
 
 -R
 
 		am -R {PROGRAM}
 
 Description: Removes one or more apps without asking.
 
 sandbox, --sandbox
 
 		am sandbox {PROGRAM}
 
 Description: Run an AppImage in a sandbox.
 
 NOTE, "--sandbox" can be used as a flag in "-i" and "-ia" or can be replaced 
 using the option "-ias" (aka Install AppImage & Sandbox).
 
 sync, -s
 
 		am -s
 
 Description: Updates this script to the latest version hosted.
 
 template, -t
 
 		am -t {PROGRAM}
 
 Description: Generate a custom installation script. To test the scripts, use 
 the "am -i '/path/to/script'" command or enter the directory of the script and 
 run the "am -i ./script" command, even using dedicated flags, if necessary (see 
 "-i").
 
 translate, --translate
 
 		am --translate
 		am --translate {CODE}
 
 Description: Download and set one or more language packs (if available), set 
 "am" to English (default), your language or other languages.
 
 Visit https://github.com/ivan-hc/AM/tree/main/translations to get source files 
 needed to submit new translations or to improve the existing ones.
 
 unhide
 
 		am unhide {PROGRAM}
 
 Description: Allow a hidden app to be shown and managed again (nulls "hide").
 
 unlock
 
 		am unlock {PROGRAM}
 
 Description: Unlock updates for the selected program (nulls "lock").
 
 update, -u, -U
 
 		am -u
 		am -u --apps
 		am -u --debug
 		am -u --apps --debug
 		am -u {PROGRAM}
 		am -u --debug {PROGRAM}
 		am -u --launcher
 
 Description: Update everything. Add "--apps" to update only the apps or write 
 only the apps you want to update by adding their names. Add the "--debug" flag 
 to view the output of AM-updater scripts. Add the "--launcher" flag to try to 
 update only local AppImages integrated with the "--launcher" option (see 
 "--launcher").
 
 version, -v
 
 		am -v
 
 Description: Shows the version.
 
 --devmode-disable
 
 		am --devmode-disable
 
 Description: Undo "--devmode-enable" (see below).
 
 --devmode-enable
 
 		am --devmode-enable
 
 Description: Use the development branch (at your own risk).
 
 --disable-notifications
 
 		am --disable-notifications
 
 Description: Disable notifications during apps update.
 
 --disable-sandbox
 
 		am --disable-sandbox {PROGRAM}
 
 Description: Disable the sandbox for the selected app.
 
 --enable-notifications
 
 		am --enable-notifications
 
 Description: Enable notifications during apps update (nulls 
 "--disable-notifications").
 
 --force-latest
 
 		am --force-latest {PROGRAM}
 
 Description: Downgrades an installed app from pre-release to "latest".
 
 --launcher, integrate
 
 		am --launcher /path/to/${APPIMAGE}
 
 Description: Drag/drop one or more AppImages in the terminal and embed them in 
 the apps menu and customize a command to use from the CLI.
 
 NOTE that "--launcher" can be used as a flag in "-u" to try to update the 
 integrated AppImages (see "-u"). This works only if "appimageupdatetool" is 
 installed and delta updates are supported. This flag does not work miracles, I 
 strongly suggest to use options "-ia" and "-e" instead.
 
 --system
 
 		am --system
 
 Description: Switch "AM" back to "AM" from "AppMan Mode" (see "--user").
 
 --user
 
 		am --user
 
 Description: Made "AM" run in "AppMan Mode", locally, useful for unprivileged 
 users. This option only works with "AM".
 
 The "--user" option can also be used just as a flag for installation options. 
 For example:
 
 - Use it to install applications locally, option "-i" or "install":
 
 	am -i --user {PROGRAM}
 
 - Also suboptions of "-i" can work with this flag:
 
 	am -i --user --debug {PROGRAM}
 	am -i --user --force-latest {PROGRAM}
 	am -i --user --icons {PROGRAM}
 	am -i --user --debug --force-latest {PROGRAM}
 	am -i --user --debug --force-latest --icons {PROGRAM}
 
 - Same for AppImages only, option "-ia" or "install-appimage":
 
 	am -ia --user {PROGRAM}
 	am -ia --user --debug {PROGRAM}
 	am -ia --user --force-latest {PROGRAM}
 	am -ia --user --icons {PROGRAM}
 	am -ia --user --debug --force-latest {PROGRAM}
 	am -ia --user --debug --force-latest --icons {PROGRAM}
 
 - External AppImages can be installed like this as well, option "-e" or "extra":
 
 	am -e --user user/project {APPNAME}
 	am -e --user user/project {APPNAME} {KEYWORD}
 
 NOTE, "AM" 9 or higher is also able to update and manage apps locally, by 
 default, and without having to switch to "AppMan Mode".
 
 -----------------------------------------------------------------------------
 
 THIRD-PARTY FLAGS: 
 
 --appbundle
 
 	Source: https://github.com/xplshn/AppBundleHUB
 	Related flag: --appbundle
 	Related extension: .appbundle
 
 	To get more info about a program:
 
 		am -a {PROGRAM}.appbundle
 
 	To install a program near others from other databases:
 
 		am -i {PROGRAM}.appbundle
 		am -i --user {PROGRAM}.appbundle
 
 	To install a program only from this third-party database:
 
 		am -i --appbundle {PROGRAM}
 		am -i --appbundle --user {PROGRAM}
 
 	To list all programs available in this third-party database:
 
 		am -l --appbundle
 
 	To search for keywords in this third-party database:
 
 		am -q --all --appbundle {KEYWORD}
 		am -q --all {KEYWORD} --appbundle
 
 Description: This database provides AppBundles, similar to Appimages but with 
 greater portability and compatibility across multiple systems. They are built 
 using PELF, see https://github.com/xplshn/pelf for more information.
 
 --busybox
 
 	Source: https://busybox.net
 	Related flag: --busybox
 	Related extension: .busybox
 
 	To get more info about a program:
 
 		am -a {PROGRAM}.busybox
 
 	To install a program near others from other databases:
 
 		am -i {PROGRAM}.busybox
 		am -i --user {PROGRAM}.busybox
 
 	To install a program only from this third-party database:
 
 		am -i --busybox {PROGRAM}
 		am -i --busybox --user {PROGRAM}
 
 	To list all programs available in this third-party database:
 
 		am -l --busybox
 
 	To search for keywords in this third-party database:
 
 		am -q --all --busybox {KEYWORD}
 		am -q --all {KEYWORD} --busybox
 
 Description: This database provides the complete set of official BusyBox tools.
 
 --python
 
 	Source: https://python-appimage.readthedocs.io
 	Related flag: --python
 	Related extension: .python
 
 	To get more info about a program:
 
 		am -a {PROGRAM}.python
 
 	To install a program near others from other databases:
 
 		am -i {PROGRAM}.python
 		am -i --user {PROGRAM}.python
 
 	To install a program only from this third-party database:
 
 		am -i --python {PROGRAM}
 		am -i --python --user {PROGRAM}
 
 	To list all programs available in this third-party database:
 
 		am -l --python
 
 	To search for keywords in this third-party database:
 
 		am -q --all --python {KEYWORD}
 		am -q --all {KEYWORD} --python
 
 Description: This database creates and distributes all Python versions in 
 AppImage formats, ensuring they can be installed side-by-side and without 
 conflict. Visit https://github.com/niess/python-appimage to learn more.
 
 --soarpkg
 
 	Source: https://github.com/pkgforge/soarpkgs
 	Related flag: --soarpkg
 	Related extension: .soarpkg
 
 	To get more info about a program:
 
 		am -a {PROGRAM}.soarpkg
 
 	To install a program near others from other databases:
 
 		am -i {PROGRAM}.soarpkg
 		am -i --user {PROGRAM}.soarpkg
 
 	To install a program only from this third-party database:
 
 		am -i --soarpkg {PROGRAM}
 		am -i --soarpkg --user {PROGRAM}
 
 	To list all programs available in this third-party database:
 
 		am -l --soarpkg
 
 	To search for keywords in this third-party database:
 
 		am -q --all --soarpkg {KEYWORD}
 		am -q --all {KEYWORD} --soarpkg
 
 Description: This is the largest collection of static binary packages, created 
 for the SOAR package manager and maintained by the Package Forge organization 
 and its affiliates. Visit https://github.com/pkgforge to learn more.
 -----------------------------------------------------------------------------
 
  SITES:
 
  https://github.com/ivan-hc/AM
 
  https://portable-linux-apps.github.io
 
 
