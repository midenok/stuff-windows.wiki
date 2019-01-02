These settings can be automated with NTLite via direct options or with help of .reg files.

#### Apply Explorer settings
[explorer_settings.reg](https://raw.githubusercontent.com/midenok/windows/master/reg/explorer_settings.reg)

* Show file extensions
* [Show hidden files](http://superuser.com/a/31659/376867)
* More...

#### Remove low disk space warning
`HKEY_CURRENT_USER\Software\Microsoft\ Windows\CurrentVersion\Policies\Explorer`

DWORD Value `NoLowDiscSpaceChecks = 1`

[low_diskspace_warning.reg](https://raw.githubusercontent.com/midenok/windows/master/reg/low_diskspace_warning.reg)

#### Turn off User Account Control
`System and Security` -> `Action Center` -> `Change User Account Control Settings` -> `Never notify`

More info: [UAC Group Policy Settings and Registry Key Settings](https://technet.microsoft.com/en-us/library/dd835564(v=ws.10).aspx)

* Set EnableLUA to 0: [disable_lua.reg](https://raw.githubusercontent.com/midenok/stuff-windows/master/reg/disable_lua.reg)

#### Disable auto-narrator
[DisableNarrator.reg](https://raw.githubusercontent.com/midenok/stuff-windows/master/reg/DisableNarrator.reg) [(Source)](http://www.dzhang.com/blog/2012/12/19/disabling-win-enter-narrator-hotkey-in-windows-8)

#### Disable messages notifications

`HKEY_CURRENT_USER\Control Panel\Accessibility\MessageDuration` set to 0
* [disable_messages.reg](https://raw.githubusercontent.com/midenok/stuff-windows/master/reg/disable_messages.reg)

#### Disable lock screen

`HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\Personalization\NoLockScreen` (DWORD) = 1
* [no_lock_screen.reg](https://raw.githubusercontent.com/midenok/stuff-windows/master/reg/no_lock_screen.reg)

#### Disable OneDrive

1. Open gpedit.msc, Local computer policy->Administrative Templates->Windows Components-> OneDrive.
2. Set the first option "Save documents to OneDrive by default" from "Not configured" to "Disabled".
3. Set the second option" Prevent the usage of OneDrive for file storage" to "Enabled".
