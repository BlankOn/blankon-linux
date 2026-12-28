# Steam

BlankOn Linux repository provides partial i386 packages to support Steam installation. Please run this command to add i386 support in your system.

```
sudo dpkg --add-architecture i386 && sudo apt update && sudo apt full-upgrade
```

Then install `steam-installer` package.

```
sudo apt install steam-installer
```

After installed, you can run Steam Installer app from Praya panel, which will install Steam and setup everything.
