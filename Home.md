Welcome to the windows wiki!

### Create links for all executables in Program Files

The idea is simple: have the ability to run any installed program by its executable name. Since Windows initially was designed with anti-shell goal in mind, the elegant solution is not easy to find. Maintaining `PATH` environment var for each installed program (when there are hundreds of them) is no-go. I guess, the best way is to run some script by a schedule (and/or after each installation procedure if possible) that will find all executables in Program Files and create corresponding symlinks (or .lnk files) inside Windows dir.


### Install unsigned driver
`Signability` is replaced with `inf2cat`. Look in `bin/x86`.

* [Windows 7 Install Unsigned Drivers CAT fix](https://www.richud.com/wiki/Windows_7_Install_Unsigned_Drivers_CAT_fix)