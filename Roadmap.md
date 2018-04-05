Features marked with a tick have made it into the latest beta release, but are not yet available in the latest stable release.

### Todo v0.7.x:
 - [x] improved UI
 - [x] fixes for Thunderbird 60 & 61
 - [x] add support for status 141
 - [x] Bug: Outlook sometimes sends just a DtStamp update and nothing more, this however removes the local change identifier and thus local changes are not synced
 - [x] check all wbxml for xml violations (Microsoft support says, order is not important on requests)
 - [x] fix issue #47
 - [x] fix recurrence support for tasks
 - [x] tasks: TB needs startDate for recurring items, copy it from dueDate if missing
 - [x] add option to show account settings without having to disconnect
 - [x] add support to cache selected folders during disable/enable
 - [x] convert into bootstrap AddOn
 - [x] notify about updates from github, if mozilla takes to long to release new version
 - [x] extend caching to name and color of calendar / name of address book
 - [ ] add support for DeadOccur and Regenerate (or at least do not change the values) 
 - [ ] fix issue #45

### Todo v0.8.x:
 - [ ] rewrite tz-push contact sync code
 - [ ] categories of outlook.com contacts do not sync
 - [ ] some contact fields cannot be cleared (fix blanks bug also for contacts group, not only for contacts2)
 - [ ] contact lists do not sync
 - [ ] fix S.Proust problem
 - [ ] bring back extended addressbook fields (#6)
 - [ ] add company field to contacts
 - [ ] try requestIdleCallback()

### Todo v0.9.x:
 - [ ] add support for global address book (if possible)
 - [ ] improve handling of invites
 - [ ] add account sync log
 - [ ] think about marking unsyced changes via category
 - [ ] add support for push sync ([heartbeat/ping](https://technet.microsoft.com/en-us/library/ff459598.aspx))
 - [ ] allow write-protect mode (see [issue #50](https://github.com/jobisoft/TbSync/issues/50))

### Others:
 - [ ] Make TBSync/Exchange address book default in Thunderbird ([issue #49](https://github.com/jobisoft/TbSync/issues/49))
 - [ ] Maybe add [support for emails](https://github.com/jobisoft/TbSync/wiki/What-about-email-support-via-EAS%3F)
 