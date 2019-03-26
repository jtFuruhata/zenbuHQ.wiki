# First-Time Setup with Mac
Step-by-step instruction of first-time setup with **macOS** into `~\Desktop`

**CAUTION: You must operate these step on APFS or HFS+ filesystem.**

## Install `Git for the Mac platform`
- Download latest [Git for the Mac platform](https://sourceforge.net/projects/git-osx-installer/files/git-2.21.0-intel-universal-mavericks.dmg/download?use_mirror=autoselect) from [Git](https://git-scm.com/) site
- Open this `.dmg` file
- Click `.pkg` file **with hold `control`key**, select `open`, click `open`
- Install by default settings

### Git clone `zenbuHQ`
If you already installed `zenbuHQ` on Windows, skip to run `git clone ~` command at these step

- Open `Terminal.app` (ask Spotlight)
- Enter these commands on `Terminal` prompt:

```
cd Desktop
git clone https://github.com/jtFuruhata/zenbuHQ.git
chmod -R +x zenbuHQ
zenbuHQ/remove-placeholders.command
```

### Move `Git for the Mac platform` to apps slot
- Enter this command on `Terminal` prompt:

```
cp -rf /usr/local/git zenbuHQ/zenbuPortable/apps/mac/
```

- If you don't like to leave `Git for the Mac platform` on your Mac, run `/usr/local/git/uninstall.sh`

## Install `Visual Studio Code`
- Click [`Download for Mac`] at [Visual Studio Code](https://code.visualstudio.com/) site
- Open this `.zip` file to extract
- When `Finder` is opened after extract, drag and drop `Visual Studio Code` .app folder to `Desktop`

### Make `Visual Studio Code` "Truly" portable 
- Enter these commands on `Terminal` prompt:

```
xattr -cr "Visual Studio Code.app"
tar chvf VSCode.tar "Visual Studio Code.app"
```

### Move `Visual Studio Code` to apps slot
- Enter this command on `Terminal` prompt:

```
tar xvf VSCode.tar -C zenbuHQ/zenbuPortable/apps/mac/
```

- Enter these commands to cleanup your Desktop:

```
rm VSCode.tar
rm -rf "Visual Studio Code.app"
```

## Use `zenbuPortable`
- Double-click `VSCode.command` or `zenbuConsole.command` to open door of `zenbuPortable` world
    - Please don't close the `Terminal` window which is opened automatically when double-click `VSCode.command`
    - After use `Visual Studio Code`, follow these step:
        - Quit `Visual Studio Code` by `command`+`Q` key
        - Activate `VSCode.command` terminal window
        - Hit `Enter` key to write local-cache back to `zenbuPortable` folder 

## That's all.
- After this work, you may copy `zenbuPortable` folder to any place or devices and use everywhere evenif FAT32.
- If you already have `zenbuPortable` on Windows, you may merge both `zenbuPortable/apps` slots by drag-and-drop simply.
