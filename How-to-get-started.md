## Install Add-On

The TbSync Add-On is listed in the Mozilla Add-On [repository](https://addons.mozilla.org/de/thunderbird/addon/tbsync/). To install the official version of TbSync, open Mozilla Thunderbird, go to the Add-On page and search for "TbSync". Install TbSync from the results list.

The official version might not be the latest release. To install the latest release, download the "XPI" file from the [latest github release page](https://github.com/jobisoft/TbSync/releases), open Mozilla Thunderbird, go to the Add-On page, click on the gear icon located in the upper right corner, select "Install from file ..." and select the downloaded XPI file. Thunderbird will ask to be restarted.

## Open TbSync account manager

After the Add-On has been installed successfully, the current status of the Add-On is shown in the lower right corner of the main Thunderbird window. A single click on that status field will open the TbSync account manager.

![TbSync Account Manager](https://github.com/jobisoft/TbSync/raw/master/screenshots/TbSync_000.png)

## Working with the TbSync account manager

![TbSync Account Manager](https://github.com/jobisoft/TbSync/raw/master/screenshots/TbSync_001.png)

There is not much to see, if there have not yet been defined any accounts. Click on the + symbol to add a new account.

![TbSync Account Manager](https://raw.githubusercontent.com/jobisoft/TbSync/master/screenshots/autodiscover.png)

Choose a name to identify the ActiveSync account, enter the user name (probably an email address) and your password. Most ActiveSync server support an **automated configuration** process called Autodiscover. If this is not working for your ActiveSync account, you have to select the **custom configuration** and enter the server details by yourself. 

A fully configured account will look like this:

![TbSync Account Manager](https://github.com/jobisoft/TbSync/raw/master/screenshots/TbSync_004.png)

Below the server settings, there are a few additional settings. They will be described later. 

To connect the account and to initialize the synchronization, click on _Connect account_. TbSync will then retrieve and display the list of folders available on the ActiveSync server (the configuration options will be hidden):

![TbSync Account Manager](https://github.com/jobisoft/TbSync/raw/master/screenshots/TbSync_005.png)

TbSync supports contact folders, tasks folders and calendar folders. The default folders will be synchronized automatically. To subscribe/unsubscribe a folder, double click on it. 

The status of each folder will contain the name of the local synchronized item: The default calendar of the shown outlook account has been synchronized to a Thunderbird calendar called _Kalender (Outlook)_ and the default address book has been synchronized to a Thunderbird address book called _Kontakte (Outlook)_. You are free to change these auto-generated names. If you delete one of these local items, they will be recreated during the next synchronization.

## Keeping your account synchronized

At the moment, TbSync does not support push sync. Changes will only be synchronized, if you click on "Synchronize this account". You can however, enable AutoSync by settings up a sync interval in minutes. TbSync will then synchronize your account automatically. 
