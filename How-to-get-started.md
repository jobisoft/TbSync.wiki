The TbSync add-on is listed on [addons.thunderbird.net](https://addons.thunderbird.net/addon/tbsync/) (a.k.a. ATN). To install the official version of TbSync, open Mozilla Thunderbird, go to the add-on page and search for _TbSync_. Install TbSync from the results list.

The official (stable) version might not be the latest release. To get the latest features, you may try the [latest beta](https://github.com/jobisoft/TbSync/wiki/Get-the-latest-TbSync-version#beta-release-channel).

## 1. Open TbSync account manager

After the add-on has been installed successfully, the current status of the add-on is shown in the lower right corner of the main Thunderbird window. A single click on that status field will open the TbSync account manager. Alternativly, click on the wrench symbol in the add-on manager to open the TbSync account manager:

![TbSync Account Manager](https://github.com/jobisoft/TbSync/raw/master/screenshots/TbSync_000.png)

A third option to open the TbSync account manager is to click on the TbSync button in the main toolbar:

![TbSync Account Manager](https://github.com/jobisoft/TbSync/raw/master/screenshots/TbSync_000b.png)

## 2. Working with the TbSync account manager

There is not much to see until some accounts have been defined. Open the _Account actions_ menu in the lower left corner to add a new account.

![TbSync Account Manager](https://github.com/jobisoft/TbSync/raw/master/screenshots/TbSync_001.png)

### 2.1 Adding an ActiveSync account

When adding an ActiveSync account, you will be prompted for the following details:

![TbSync Account Manager](https://raw.githubusercontent.com/jobisoft/EAS-4-TbSync/master/screenshots/autodiscover.png)

Choose any name to identify the new account, enter your user name (for ActiveSync that is probably an email address) and your password. 

**Note:** Most ActiveSync servers support an _automated configuration_ process called Autodiscover. If this is not working for your ActiveSync account then you'll have to select _custom configuration_ and enter the server details by yourself. 

### 2.2 Adding a CalDAV & CardDAV account

When adding a CalDAV & CardDAV account, you will be prompted to select a server type:

![TbSync Account Manager, adding a DAV account](https://raw.githubusercontent.com/jobisoft/DAV-4-TbSync/master/screenshots/discoveryservice.PNG)

If your server does not have the discovery service configured, you need to select _Manual configuration_ and provide the server addresses for your CalDAV and your CardDAV server. There are also a few pre-defined server configurations to simplify the setup process. The discovery service works for most self-hosted servers like ownCloud and Nextcloud and you usually only have to provide the base URL like _cloud.mysever.com_.

### 2.3 Activate the new account

Before enabling the account, you may check the settings and the available options, which should be self explanatory.

![TbSync Account Manager](https://github.com/jobisoft/TbSync/raw/master/screenshots/TbSync_004.png)

An activated account will display a list of all resources available on your server:

![TbSync Account Manager](https://github.com/jobisoft/TbSync/raw/master/screenshots/TbSync_005.png)

TbSync supports contact, tasks and calendars. Select which resource you want to synchronize and click on _Synchronize now_.

The status of each resource will contain the name of the local synchronized item.  In this example, the calendar of the shown Outlook account has been synchronized to a Thunderbird calendar called _Kalender (Outlook)_ and the address book has been synchronized to a Thunderbird address book called _Kontakte (Outlook)_. You are free to change these auto-generated names.

## 3. Keeping your account synchronized

At the moment, TbSync does not support push sync. Changes will only be synchronized, if you click on _Synchronize now_. However, you can enable AutoSync by settings up a sync interval in minutes. TbSync will then synchronize your account automatically.