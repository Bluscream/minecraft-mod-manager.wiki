1. Download and install [FileMenuTools](https://www.lopesoft.com/index.php/en/download/filemenu-tools) from their official website.
2. Replace `%APPDATA%\Python\Python3\Scripts\mmm.exe` in the text below with the path to your mmm.exe and save it as `fmt.ini`.
```ini
[FileMenu Tools\Commands\15]
CmdType=dword:00000000
@=1
Enable=dword:00000001
FileTypes=*
FolderTypes=mods
Program=%APPDATA%\Python\Python3\Scripts\mmm.exe
ExcludeFolderTypes=
MenuText=Update Minecraft Mods
Args=update -d "%FILEPATH1%" --verbose --alpha -v @Minecraft Version@
IncludeChildFolders=dword:00000000
ElementTypes=dword:00000002
MaxNumberOfElements=dword:00000001
ExcludeChildFolders=dword:00000001
MinNumberOfElements=dword:00000001
WindowState=dword:00000001
DriveTypes=dword:00000000
ExcludeSystemFolders=dword:00000000
```
3. Open the FileMenuTools configuration window and click on "File" -> "Import Settings" (Make sure to export the default settings first in case something goes wrong)
4. Import the `fmt.ini` you saved earlier.
5. Now you can rightclick on any `mods/` folder and select "File Menu Tools" -> "Update Minecraft Mods" to update the mods in that folder (It will ask you for the right MC version)

![](https://i.imgur.com/2ARCp3e.png)
