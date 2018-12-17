## Stable Release Channel

TbSync is hosted on [addons.thunderbird.net](https://addons.mozilla.org/de/thunderbird/addon/tbsync/) (a.k.a. ATN) and you can install its stable release by simply searching for "TbSync" in the Thunderbird Add-On Manager.

## Beta Release Channel 
I also maintain a beta release channel hosted on my own server, with includes the latest features which have not yet been released to ATN. Since it is not possible to mix beta releases and stable releases of the different TbSync modules, I created a TbsyncBetaInstaller, which will update/install all modules to the current beta.

https://tbsync.jobisoft.de/TbSyncBetaInstaller.xpi

Save this file to disk and install it in the Thunderbird add-on manager: Click on the gear icon and select "install from file":
![](https://raw.githubusercontent.com/jobisoft/TbSync/master/screenshots/install-from-file.PNG)

The result will look like this:
![](https://raw.githubusercontent.com/jobisoft/TbSync/master/screenshots/beta-release-channel.PNG)

The modules will update themselves as usually once per day, but not from ATN but from my own server. You can enforce an update by selecting "check for updates" from the gear menu. Once a new stable release is out, beta users will be switched back to the standard release from ATN.