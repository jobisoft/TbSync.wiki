### Kerio

Kerio needs TbSync v0.7.9 or later.

### mailbox.org

For some strange reason mailbox.org accounts only work, if the server url is changed to _dav.mailbox.org_ (the one received via autodiscover does not work). There is an entry in the [user forum](https://userforum.mailbox.org/topic/thunderbird-activesync-client-anscheinend-von-mailbox-org-geblocked) about this issue.

### Horde

Horde ignores the 2nd and 3rd email. At least the Groupware 5.2.22 edition. Also, per default the SQL backend uses too small fields for telephone numbers and titles, which results in lost data. Horde does not report this, but sends a clean ACK. **I suggest to use 300 chars for all fields.**

### Outlook.com

Outlook.com does not sync contact categories. There is nothing I can do about that.

### Microsoft Exchange Server (and maybe other Microsoft servers like Office365)

**This should be fixed with version 0.7.16 or later!**

Sometimes a fresh install of TbSync is not syncing any entries from the server to Thunderbird without throwing an error message, even though there are entries on the server.

It has been observed, that it needs some time, before server from Microsoft accept TbSync as a client. Set auto sync to 10min and just let it sit there for a day/night.

It has also been observed, that it sometimes needs an initial sync from Thunderbird to the server to "activate" the connection. So simply add an entry in Thunderbird and sync that to the server, with the next sync all remote entries should be synced down to Thunderbird.

