##### Disconnect RDP
```
%windir%\system32\tscon.exe %sessionname% /dest:console
```

##### Reboot
```
%windir%\System32\shutdown.exe -r -t 00
```

##### Shutdown
```
%windir%\System32\shutdown.exe -s -t 00
```

##### Beep
```
rundll32 user32.dll,MessageBeep
```