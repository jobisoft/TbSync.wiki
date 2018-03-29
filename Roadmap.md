### Todo v0.7.x:
 - [x] Bug: Outlook sometimes sends just a DtStamp update and nothing more, this however removes the local change identifier and thus local changes are not synced
 - [ ] check all wbxml for xml violations
 - [ ] fix issue #45
 - [x] fix issue #47
 - [x] fix recurrence support for tasks
 - [ ] Bug: tasks and events: TB needs startdate for recurring items, xml could contain no start and no due date -> get it from recurrence
 - [x] add option to show account settings without having to disconnect
 - [ ] add support for DeadOccur and Regenerate (or at least do not change the values) 
 - [x] add support to cache selected folders during disable/enable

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
 