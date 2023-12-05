# First-Time Setup with Windows
Step-by-step instruction of first-time setup with **Windows 10(64bit)** into `%USERPROFILE%\Desktop`

If you already installed these portable applications, you may copy its folder to apps slot simply.

**CAUTION: You must operate these step on NTFS filesystem.**

## Install `Git for Windows Portable`
- Download latest [64-bit Git for Windows Portable](https://github.com/git-for-windows/git/releases/download/v2.43.0.windows.1/PortableGit-2.43.0-64-bit.7z.exe) from [Git](https://git-scm.com/) site
- Execute this `.7z.exe` file
- Input to textbox: `C:\Users\<your_user_name>\Downloads\PortableGit`(just default value) and click `OK`

### Git clone `zenbuHQ`
- Open `Command Prompt`; hit `Windows`+`R` key, type `cmd` and hit `Enter` key
- Enter this command on `Command Prompt` to start `Git-Bash` prompt

```
Downloads\PortableGit\bin\bash
```

- Enter these commands on `Git-Bash` prompt:

```
cd Desktop
git clone https://github.com/jtFuruhata/zenbuHQ.git
cd zenbuHQ
./remove-placeholders.command
exit
```

### Move `Git for Windows Portable` to apps slot
- Enter these commands on `Command Prompt`:

```
rmdir Desktop\zenbuHQ\zenbuPortable\apps\win\amd64\PortableGit
move /Y Downloads\PortableGit Desktop\zenbuHQ\zenbuPortable\apps\win\amd64\
```

## Install `MSYS2`
- Download latest [msys2-x86_64 installer](https://github.com/msys2/msys2-installer/releases/download/2023-10-26/msys2-x86_64-20231026.exe) from [MSYS2](https://www.msys2.org/) site
- Execute this `.exe` file
- Click `Next` on `Setup - MSYS2`
- Input to textbox: `C:\Users\<your_user_name>\Desktop\zenbuHQ\zenbuPortable\apps\win\amd64\msys` and click `Next`
- Click `Next`
- Click `Next`
- Click `Finish` to open `MSYS2-UCRT64` console

### Update `MSYS2`
- Run `pacman -Syuu` command and proceed installation
- ~~After install packages, console will stop with `WARNING:terminate MSYS2`. Make sure that you must close this window by **CLICK [X] BUTTON**~~
- ~~Click `OK` on `Close anyway?` dialog~~
- Open `MSYS2 UCRT64` console again from `Start Menu`->`MSYS2`
- Run `pacman -Syuu` command again and proceed installation
- I guess you should do `pacman -S base-devel msys2-devel` in this time

**CAUTION: Don't `pacman` on FAT filesystem variants.**

## Install .zip version of `Visual Studio Code`
- Download latest `Windows .zip x64` from [Alt Downloads](https://code.visualstudio.com/#alt-downloads) of [Visual Studio Code](https://code.visualstudio.com/) site
- Open `.zip` file from `File Explorer` and click `Extract all` on `Compressed Folder Tools`
- Input to textbox: `C:\Users\<your_user_name>\Desktop\zenbuHQ\zenbuPortable\apps\win\amd64\VSCode` and click `Extract`

## Use `zenbuPortable`
- Double-click `VSCode.lnk` or `zenbuConsole.lnk` to open door of `zenbuPortable` world

## That's all.
- After this work, you may copy `zenbuPortable` folder to any place or devices and use everywhere evenif FAT32, but symbolic links will be corrupted.
- If you want to use `zenbuPortable` on 32 bit Windows, you may download 32 bit version of these applications and put into `apps/win/32` slot.
- If you already have `zenbuPortable` on Mac, you may merge both `zenbuPortable/apps` slots by drag-and-drop simply.
