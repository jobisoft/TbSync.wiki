## Install Add-On

The TbSync Add-On is not yet listed in the Mozilla Add-On repository, you have to install it manually. First download the "XPI" file (e.g. _TbSync-0.6.4.xpi_) of the latest release from this location:
https://github.com/jobisoft/TbSync/releases

Open Mozilla Thunderbird, go to the Add-On page, click on the gear icon located in the upper right corner, select "Install from file ..." and select the downloaded XPI file. Thunderbird will ask to be restarted.

## Open TbSync account manager

After the Add-On has been installed successfully, the current status of the Add-On is shown in the lower right corner of the main Thunderbird window. A double click on that status field will open the TbSync account manager.

![TbSync Account Manager](https://github.com/jobisoft/TbSync/raw/master/screenshots/TbSync_000.png)

## Working with the TbSync account manager

![TbSync Account Manager](https://github.com/jobisoft/TbSync/raw/master/screenshots/TbSync_001.png)

There is not much to see, if there have not yet been defined any accounts. Click on the + symbol to add a new account.

![TbSync Account Manager](https://github.com/jobisoft/TbSync/raw/master/screenshots/TbSync_002.png)

The new account has an auto-generated name, which you can change. Select one of the available options to configure your account.

![TbSync Account Manager](https://github.com/jobisoft/TbSync/raw/master/screenshots/TbSync_003.png)

Most ActiveSync server support an **automated configuration** process called Autodiscover. If this is not working for your ActiveSync account, you have to select the **custom configuration** and enter the server details by yourself. 

Since Microsoft does not support autodiscover for outlook.com, TbSync provides an extra option to load a server configuration which is known to work with outlook.com accounts.

A fully configured account will look like this:

![TbSync Account Manager](https://github.com/jobisoft/TbSync/raw/master/screenshots/TbSync_004.png)

Below the server settings, there are a few additional settings. They will be described later. 

To connect the account and to initialize synchronization, click on _Connect account_. The dialog will hide the configuration options and display a list of folders found on the ActiveSync server:

![TbSync Account Manager](https://github.com/jobisoft/TbSync/raw/master/screenshots/TbSync_005.png)

At the moment only contact folders and calendar folders are supported. The default folders will be synchronized automatically. To subscribe/unsubscribe a folder, double click on it. 

The status of each folder will contain the name of the local synchronized item: The default calendar of the shown outlook account has been synchronized to a Thunderbird calendar called _Outlook.Kalender_ and the default address book has been synchronized to a Thunderbird address book called _Outlook.Kontakte_. You are free to change these auto-generated names. If you delete one of these local items, they will be recreated during the next synchronization.
