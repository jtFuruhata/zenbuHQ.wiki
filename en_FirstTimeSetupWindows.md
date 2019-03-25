# First-Time Setup with Windows
Step-by-step instruction of first-time setup with Windows 10(64bit) on %USERPROFILE%\Desktop
CAUTION: You must operate these step on NTFS filesystem.
## Install "Git for Windows Portable"
- Download latest [64-bit Git for Windows Portable](https://github.com/git-for-windows/git/releases/download/v2.21.0.windows.1/PortableGit-2.21.0-64-bit.7z.exe) from [Git](https://git-scm.com/) site
- Execute this .7z.exe file
- Input to textbox: `C:\Users\<your_user_name>\Desktop\PortableGit` and push `OK`
- Hit `Windows`+`R` key, type `cmd` and hit `Enter` key to open `Command Prompt`
- Type `Desktop\PortableGit\git-bash` to open `Git-Bash` console
- Enter these commands on `Git-Bash` console:

```
cd Desktop
git clone https://github.com/jtFuruhata/zenbuHQ.git
cd zenbuHQ
./remove-placeholders.command
```


