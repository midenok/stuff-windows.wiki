Source: http://rsdn.org/forum/winapi/942525.hot

HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Run\
Запускаются все ключи

HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\RunOnce\
Запускаются все ключи и удаляются

HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\RunServices\
Запускаются все ключи в качестве сервисов

HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\RunServicesOnce\
Запускаются все ключи в качестве сервисов и удаляются

HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run\
Запускаются все ключи

HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\RunOnce\
Запускаются все ключи и удаляются

HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\RunOnce\Setup\
Используются программами Setup. Показывается диалог, пока запускается каждый ключ.

HKEY_USERS\.Default\Software\Microsoft\Windows\CurrentVersion\Run\
Запускаются все ключи

HKEY_USERS\.Default\Software\Microsoft\Windows\CurrentVersion\RunOnce\
Запускаются все ключи и удаляются

HKEY_LOCAL_MACHINE\Software\Microsoft\Windows NT\CurrentVersion\Winlogon
После входа в систему запускается ключ Shell, можно заменить 

HKEY_LOCAL_MACHINE\Software\Microsoft\Active Setup\Installed Components\
Сюда тоже можно вписать свой компонент для загрузки (StubPath)

HKEY_LOCAL_MACHINE\System\CurrentControlSet\Services\VxD\
Все ключи, значения "StaticVXD"

HKEY_CURRENT_USER\Control Panel\Desktop
Скринсейвер. Замени "SCRNSAVE.EXE" на то, что нужно.

HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\Session Manager
Ключ "BootExecute". Там перечислены программы, запускающиеся перед загрузкой винды.

HKEY_LOCAL_MACHINE\Software\Microsoft\Windows NT\CurrentVersion\Winlogon\Userinit
Запускается при входе в систему

HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\ShellServiceObjectDelayLoad\
Запускается Эксплорером после его загрузки.

HKEY_CURRENT_USER\Software\Microsoft\Windows NT\CurrentVersion\Windows\run
Запускается при входе в систему

HKEY_CURRENT_USER\Software\Microsoft\Windows NT\CurrentVersion\Windows\load
Запускается при входе в систему

HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer\run\
Значения запускаются при запуске Explorer'а

HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer\run\
Значения запускаются при запуске Explorer'а


Папки, программы в которых автоматически загружаются

windir\Start Menu\Programs\Startup\
User\Startup\
All Users\Startup\
windir\system\iosubsys\
windir\system\vmm32\
windir\Tasks\

Файлы, в которых есть указатели программ для автозапуска

c:\autoexec.bat
c:\config.sys
windir\wininit.ini
windir\winstart.bat
windir\win.ini — [windows] "load"
windir\win.ini — [windows] "run"
windir\system.ini — [boot] "shell"
windir\system.ini — [boot] "scrnsave.exe"
windir\dosstart.bat
windir\system\autoexec.nt
windir\system\config.nt