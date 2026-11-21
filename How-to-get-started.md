The TbSync add-on is listed on [addons.thunderbird.net](https://addons.thunderbird.net/addon/tbsync/) (a.k.a. ATN). To install the official version of TbSync, open Mozilla Thunderbird, go to the add-on page and search for _TbSync_. Install TbSync from the results list.

The official (stable) version might not be the latest release. To get the latest features, you may try the [latest beta](https://github.com/jobisoft/TbSync/releases).

## 1. Open TbSync account manager

After the add-on has been installed successfully, the current status of the add-on is shown in the badge of TbSync's action button in the main toolbar of the main Thunderbird window. A single click on that status field will open the TbSync account manager.

## 2. Working with the TbSync account manager

There is not much to see until some accounts have been defined. Click the green plus (_Add account_) next to _Exchange ActiveSync_ in the _Available providers_ box to add a new account.

![TbSync Account Manager](images/TbSync_001.png)

### 2.1 Adding an ActiveSync account

When adding an ActiveSync account, you first choose the type of account:

* _Office 365 Business_ and _Personal Microsoft account_: you enter your Microsoft account email and sign in with Microsoft.
* _Auto-detect_: you enter your email address and your password, and TbSync looks up the server for you (see the screenshot below).
* _Custom EAS server_: you choose any name to identify the new account and enter the server URL, your user name (for ActiveSync that is probably an email address) and your password.

![TbSync Account Manager](images/autodiscover.png)

**Note:** Most ActiveSync servers support an _automated configuration_ process called Autodiscover, which is what the _Auto-detect_ account type uses. If _Auto-detect_ is not working for your ActiveSync account then you'll have to select _Custom EAS server_ as the account type and enter the server details by yourself. 

### 2.2 Activate the new account

Before enabling the account, you may check the settings and the available options, which should be self explanatory.

![TbSync Account Manager](images/TbSync_004.png)

An activated account will display a list of all resources available on your server:

![TbSync Account Manager](images/TbSync_005.png)

TbSync supports contact, tasks and calendars. Select which resource you want to synchronize and click on _Synchronize now_.

The status of each resource will contain the name of the local synchronized item.  In this example, the calendar of the shown Outlook account has been synchronized to a Thunderbird calendar called _Kalender (Outlook)_ and the address book has been synchronized to a Thunderbird address book called _Kontakte (Outlook)_. You are free to change these auto-generated names.

## 3. Keeping your account synchronized

At the moment, TbSync does not support push sync. Changes will only be synchronized, if you click on _Synchronize now_. However, you can enable AutoSync by settings up a sync interval in minutes. TbSync will then synchronize your account automatically.