## Setup procedure
#### Apply group policy
##### Prohibit System Volume Information on removable disks

Enables: Computer Configuration \ Administrative Templates \ Windows Components \ Search \ Do not allow locations on removable drives to be added to libraries.

##### Disable Open File Security Warning

Also: Internet Options -> Security -> Internet -> Custom Level -> Launching applications and unsafe files -> 
Enable

##### Disable caching of thumbnails

User Configuration -> Administrative Templates -> Windows Components -> File explorer

* Turn off caching of thumbnail pictures
* Turn off the caching of thumbnails in hidden thumbs.db files

##### More
* Turn off Recycle Bin
* [Enable Quick Launch](http://www.eightforums.com/tutorials/5069-quick-launch-add-taskbar-windows-8-a.html)
* Turn off Firewall (FIXME)
* Turn off Security assistant
* Turn off DEP: `bcdedit.exe /set {current} nx AlwaysOff`
* Turn off Remote Assistance (System Properties/Remote)
* Turn on Remote Desktop

#### Remove password on startup
`netplwiz` -> `Users must enter a user name and password to use this computer`

#### Don't require password on wakeup

Control Panel\Hardware and Sound\Power Options\System Settings

#### Enable relaxed sharing

`Control Panel\Network and Internet\Network and Sharing Center\Advanced sharing settings`
* `All Networks` -> `File sharing connections` -> `Enable file sharing for devices that use 40- or 56-bit encryption`
* `All Networks` -> `Password protected sharing` -> `Turn off password protected sharing`
* Leave HomeGroup
* Use user accounts and passwords to connect to other computers

## Other settings

#### Install software
* [Far Manager](http://www.farmanager.com/download.php) ([Deep Compare](http://plugring.farmanager.com/plugin.php?pid=723), [Description Editor](http://plugring.farmanager.com/plugin.php?pid=10&l=en), [Hexitor](http://plugring.farmanager.com/plugin.php?pid=912&l=en))
* [ConEmu](http://www.fosshub.com/ConEmu.html)
* [clink](http://mridgers.github.io/clink)
* [MinGW](http://sourceforge.net/projects/mingw/files/Installer/)
* [Classic Shell](http://www.classicshell.net/downloads/)
* [GetWindowText](http://www.softwareok.com/?Download=GetWindowText)
* [Advanced Appearance Settings](http://www.msfn.org/board/topic/163836-advanced-appearance-settings-for-windows-8/)
* [WinDirStat](http://www.fosshub.com/WinDirStat.html)
* [WinDump](https://www.winpcap.org/windump/install/default.htm)
* [RegFromApp](http://www.nirsoft.net/utils/reg_file_from_application.html)
* Registry Workshop
* [Virtual Engine Toolkit](http://virtualengine.co.uk/vet/) (convert .pol to .reg)
* [Notepad replacer](https://www.binaryfortress.com/NotepadReplacer/Download/)
* Chocolatey
* Notepad++
* Kate
* Cygwin

#### Install fonts: Droid Sans Mono, Source Code Pro
[Download](http://www.1001fonts.com/monospaced+sans-serif-fonts.html)

#### Remove all Metro Apps
In powershell (run as administrator):
```
Get-AppxPackage -AllUsers | Remove-AppxPackage
Get-AppXProvisionedPackage -online | Remove-AppxProvisionedPackage –online
```

#### Turn off windows store
 Computer Configuration - > Administrative Templates - > Windows Components. Open the Store entry in the right-hand pane, and enable the Turn off the Store application setting.

Stop WSStore service.

#### Turn off AutoPlay

Control Panel -> AutoPlay

#### Turn off Event Log

Disable Windows Event Log service.
It have some dependent services (see [here](http://www.tomshardware.co.uk/faq/id-2082872/disable-event-viewer-windows.html)).

#### Optimize for SSD

* http://www.back2gaming.com/guides/ssd-optimization-for-windows-8-and-8-1/
* https://tweakhound.com/2013/11/02/windows-8-1-ssd-settings-etc/

#### Disable Low memory message box
gpedit.msc

1. Computer Configuration->Administrative Templates->System->Troubleshooting and Diagnostics->Windows Resource Exhaustion Detection and Resolution
2. Scenario Execution Level: **disabled**

### Set TCP settings

* [Reference](https://technet.microsoft.com/en-us/library/cc739819(WS.10).aspx)
###### HKEY_LOCAL_MACHINE \SYSTEM \CurrentControlSet \Services \Tcpip \Parameters
* TcpInitialRTT DWORD 1
* TcpMaxConnectRetransmissions DWORD 2

### Change Network Location
Run secpol.msc:
```
Network List Manager Policies -> (Network name) -> Network Location
```

## Maintenance procedure
#### Cleanup after Windows Update
```
dism /online /Cleanup-Image /StartComponentCleanup /ResetBase
```
_Note: it shortened Windows dir from 17.4 GB and 96 403 files to 15.8 GB and 88 402 files._

#### Cleanup Service Pack
```
dism /online /Cleanup-Image /SpSuperseded /hidesp
```

#### Cleanup Temporary files
```
cleanmgr.exe
```

#### Fix issue with requiring dot in hostnames
```
ipconfig /flushdns && ipconfig /registerdns
```

#### Fix issue with failed updates
```
SFC /scannow
DISM.exe /Online /Cleanup-image /Restorehealth
```

```
/Cleanup-Image {/CheckHealth | /ScanHealth | /RestoreHealth}
  Use /CheckHealth to check whether the image has been flagged as corrupted
  by a failed process and whether the corruption can be repaired.
  Use /ScanHealth to scan the image for component store corruption.
  Use /RestoreHealth to scan the image for component store corruption, and
  then perform repair operations automatically.
  Use /Source with /RestoreHealth to specify the location of known good
  versions of files that can be used for the repair. For more information on
  specifying a source location, see
  http://go.microsoft.com/fwlink/?LinkId=243077.
  Use /LimitAccess to prevent DISM from contacting WU/WSUS.
```

#### Rebuild icon cache
```
ie4uinit.exe -ClearIconCache
taskkill /IM explorer.exe /F
DEL "%localappdata%\IconCache.db" /A
shutdown /r /f /t 00
```
#### Edit Send To
```
shell:sendto
```

#### NTFS quick read permission
```
icacls C:\ /grant "Все":R /inheritance:e /C /Q
```
or universally:
```
icacls C:\ /grant "*S-1-1-0":R /inheritance:e /C /Q
```
very slow:
```
icacls C:\ /grant "*S-1-1-0":R /T /C /Q
```
or in PowerShell in parallel:
```
1..8 | % { Start-Job { icacls "C:\users\$($_)" /grant "*S-1-1-0":R /T /C /Q /inheritance:e } }
```

icacls Permission Types

| Permission     | Syntax | Description                      | Typical Inheritance |
|----------------|--------|----------------------------------|---------------------|
| Full Control   | `:F`   | Full r/w/d/permissions control   | `(OI)(CI)`         |
| Modify         | `:M`   | Read/write/delete files/folders  | `(OI)(CI)`         |
| Read & Execute | `:RX`  | Read + execute programs          | `(OI)(CI)`         |
| Read           | `:R`   | Read files + list folders        | `(OI)(CI)`         |
| Write          | `:W`   | Create/modify files              | `(OI)(CI)`         |
| Execute        | `:X`   | Execute files only               | `(OI)(CI)`         |

Inheritance Flags

| Flag  | Meaning                      |
|-------|------------------------------|
| `(OI)`| Object Inherit (files)       |
| `(CI)`| Container Inherit (folders)  |
| `(IO)`| Inherit Only (children only) |
| `(NP)`| No Propagate Inherit         |
| `(I)` | Inherited (read-only flag)   |


#### Tips
Update group policy
```
GPUPDATE /force
```
Export security policy
```
secedit /export /cfg output.inf
```
##### Object locations
* Local Group Policy: `%systemroot%\system32\grouppolicy`
* Local Security Policy: `%systemroot%\Security\Database\secedit.sdb`

**Warning**: `secedit.sdb` is not used as local security policy. The values are stored directly in registry! Which registry branches correspond to LSP is defined in `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\SecEdit\Reg Values`. Use `secedit /configure` to apply new local security policy.

### Setup preparation
* Windows USB/DVD Download Tool successfully creates bootable flash drive from setup ISO even there when WinSetupFromUsb fails.
* Windows 8 refuses to install on GPT if there are legacy option enabled in firmware (even if priority is UEFI). This is impassable if it is needed to install from flash drive to GPT disk!

### Some repairs
#### Recreate EFI and recover boot

* [HOW TO: Use the Diskpart.efi Utility to Create a GUID Partition Table Partition on a Raw Disk in Windows](https://support.microsoft.com/en-us/kb/297800)
* [How to repair the EFI Bootloader in Windows 8](http://www.fixedbyvonnie.com/2013/12/how-to-repair-the-efi-bootloader-in-windows-8/)

```
diskpart
select disk X
create part efi size=102
create part msr size=32
```
You may alsy need to specify `offset` parameter if there are already some partitions. Note, that `size` is specified in megabytes and `offset` is specified in bytes!

Actually, msr should be from 32 to 128 megabytes.

Now you need to format efi (still in diskpart):
```
select part Y
format fs=fat32 quick
assign letter=b
exit
```

Now you need to fill efi with sensible data:
```
bcdboot C:\Windows /s B: /f ALL
bootrec /fixboot
```

And some precaution (in case you may want to boot as legacy):
```
bootrec /fixmbr
```
### More
https://www.computerhope.com/issues/ch001061.htm
