TbSync is an Add-On for Mozilla Thunderbird, which synchronizes remote contacts, events and tasks to Thunderbird using the **Microsoft Exchange ActiveSync protocol (EAS)**. If you change any of these synchronized items in Thunderbird, they will be changed on the remote server as well (two-way sync).

Detailed usage descriptions can be found in the _Guides_ section.

**Note:** This is work in progress and some features have not yet been implemented:
* the global addressbook (a.k.a. GAL or directory) is not yet usable in Thunderbird
* sending or responding to meeting invitations is not fully working
* push sync

You may check the current [roadmap](https://github.com/jobisoft/TbSync/wiki/Roadmap) of TbSync, to see what is still missing and what is coming next.

## Compatibility list

TbSync is known to work with the following EAS providers:
* Outlook.com
* Office 365
* Hotmail
* Freenet Sync
* Sync+ (Deutsche Telekom)
* Strato Webmail Premium
* Amazon WorkMail using ActiveSync v2.5

Furthermore, TbSync is known to work with the following server systems:
* Microsoft Exchange [_if supporting Exchange ActiveSync (EAS), and not only Exchange WebServices (EWS)_]
* SOGo
* Kopano (Zarafa)
* Horde
* Sonicle WebTop
* Tine 2.0