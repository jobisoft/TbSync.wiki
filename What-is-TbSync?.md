TbSync is an Add-On for Mozilla Thunderbird, which synchronizes remote contacts, events and tasks to Thunderbird. The following servers are supported:
* Microsoft Exchange ActiveSync (EAS v2.5 & v14.0)
* sabre/dav (CalDAV & CardDAV)

If you change any of the synchronized items in Thunderbird, they will be changed on the remote server as well (two-way sync).

Detailed usage descriptions can be found in the _Guides_ section.

## Known issues and missing features
**Note:** This is work in progress and some features have not yet been implemented:
* sending or responding to meeting invitations is not fully working
* push sync

You may check the current [roadmap](https://github.com/jobisoft/TbSync/wiki/Roadmap) of TbSync, to see what is still missing and what is coming next.

## Compatibility list for EAS

TbSync is known to work with the following EAS providers:
* Outlook.com
* Office 365
* Hotmail
* Freenet Sync
* Sync+ (Deutsche Telekom)
* Strato Webmail Premium
* Amazon WorkMail using ActiveSync v2.5
* mailbox.org

Furthermore, TbSync is known to work with the following server systems:
* Microsoft Exchange [_if supporting Exchange ActiveSync (EAS), and not only Exchange WebServices (EWS)_]
* SOGo
* Kopano (Zarafa)
* Horde
* Sonicle WebTop
* Tine 2.0
* Kerio
* Zoho (EAS 2.5)

## Compatibility list for sabre/dav (CalDAV & CardDAV)

TbSync is known to work with the following service providers:
* fruux.com
* gmx.de
* posteo.de
* mailbox.org

Furthermore, TbSync is known to work with the following server systems:
* sabre/dav
* ownCloud
* Nextcloud
* SOGo