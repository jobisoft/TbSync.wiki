A few special options cannot be set in TbSync directly and must be set in Thunderbird's advanced options. You can find them here:

<img src="https://github.com/jobisoft/TbSync/raw/master/screenshots/AdvancedConfig.png" width="500"> 

***
# General options

### extensions.tbsync.updateCheckInterval

Defines how often TbSync should do a side-channel-update-check on `github.com` and/or `tbsync.jobisoft.de`. If set to zero, checks are disabled, also the initial check during startup. This value does not change the standard behaviour to check for updates at addons.thunderbird.net.

Default: 6 (hours)

***

### extensions.tbsync.timeout

Defines the maximum time to wait for an answer from the server, in milliseconds. If that timeout is reached sync stops with an timeout error.

Default: 90000

***

### extensions.tbsync.notify4beta

Enable update notifications in the TbSync account manager for beta versions.

Default: false

# Options for Exchange ActiveSync

### extensions.tbsync.eas.synclimit

Defines how many old events should be synced from the server to Thunderbird. The following integer values are allowed:

* 0 (all)
* 4 (2 weeks)
* 5 (1 month)
* 6 (3 month)
* 7 (6 month)

Default: 7
***



### extensions.tbsync.eas.maxitems

Defines the maximum items transmitted per request.

Default: 50

