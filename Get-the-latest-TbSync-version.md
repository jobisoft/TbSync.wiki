## Stable Release Channel

The official (stable) version of TbSync is hosted on [addons.thunderbird.net](https://addons.thunderbird.net/addon/tbsync/) (a.k.a. ATN) and you can install it by simply searching for "TbSync" in the Thunderbird Add-On Manager.

## Beta Release Channel 
I also maintain a beta release channel hosted on my own server, witch includes the latest features not yet released to ATN. Since it is not possible to mix beta releases and stable releases of the different TbSync modules, I created a TbSyncBetaInstaller, which will update/install all modules to the current beta.

https://tbsync.jobisoft.de/TbSyncBetaInstaller.xpi

_For experts: The BetaInstaller [downloads and installs](https://github.com/jobisoft/TbSync/blob/TSyncBetaInstaller/bootstrap.js#L29-L35) all modules found in the [/beta](https://tbsync.jobisoft.de/beta/) subfolder._

Save this file to disk and install it in the Thunderbird add-on manager: Click on the gear icon and select "install from file":

![](https://raw.githubusercontent.com/jobisoft/TbSync/master/screenshots/install-from-file.PNG)

The result will look like this:

![](https://raw.githubusercontent.com/jobisoft/TbSync/master/screenshots/beta-release-channel.PNG)

The modules will update themselves as usually once per day, but not from ATN but from my own server. You can enforce an update by selecting "check for updates" from the gear menu:

![](https://raw.githubusercontent.com/jobisoft/TbSync/master/screenshots/update-addon.PNG)

Once a new stable release is out, beta users will be switched back to the standard release from ATN.