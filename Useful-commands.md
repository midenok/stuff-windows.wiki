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

#### Wifi profile
```
netsh wlan show profile name="<NETWORK SSID>" key=clear
netsh wlan export profile interface=wi-fi key=clear folder=c:\
netsh wlan add profile interface=wi-fi filename=c:\interface-essid.xml
netsh wlan export profile interface=* key=clear folder=c:\
```
Notes: to be able to import password correctly export in "clear" key mode.