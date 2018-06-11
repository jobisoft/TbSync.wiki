Features marked with a tick have made it into the latest beta release, but are not yet available in the latest stable release.

### Todo v0.7.8:
- [x] rewrite tz-push contact sync code
- [x] reduce user data in debug log
- [x] search inside an EAS address book also searches the GAL/directory of that EAS account
- [!] categories of outlook.com contacts do not sync - WONTFIX - not supported
- [x] some contact fields cannot be cleared (fix blanks bug also for contacts group, not only for contacts2)
- [!] contact lists do not sync - WONTFIX - not supported, use CategoryManager, which provides category based contact groups
- [x] fix S.Proust problem
- [x] bring back extended addressbook fields (#6)
- [x] add company field to contacts
- [x] add support for global address book (if possible)
- [x] issue #84 
- [ ] issue #80 
- [x] debug add for calendars
- [x] test sogo (http 500 on revert, do not throw!)
- [x] test zarafa
- [x] test exchange
- [ ] test Sonicle WebTop
- [x] add alert to info users about internal changes (must disable and re-enable all accounts)
- [ ] fix UI of contact create dialog


### Todo v0.7.x:
- [ ] add support for DeadOccur and Regenerate (or at least do not change the values) 
- [ ] fix issue #45 (lost attendees, owner)
- [x] bring back provision option, to fix kerio
- [ ] fix exchange 2007 issues (password, http 500 on getestimate)
- [x] add option to disable automatic sync of default folders on first connect
- [x] localize manager
- [ ] if task and event folder have the same name (on the server), map them into the same lightning calendar (as with SOGo or with any custom setup)
- [ ] disallow throw in process functions (the entire response needs to be processed)

### Todo v0.9.x:
- [ ] after tzpush is out, use background worker to do the actual syncing
- [ ] improve handling of invites
- [ ] add account sync log
- [ ] add support for push sync ([heartbeat/ping](https://technet.microsoft.com/en-us/library/ff459598.aspx))
- [ ] allow write-protect mode (see [issue #50](https://github.com/jobisoft/TbSync/issues/50))

### Others:
- [ ] Make TBSync/Exchange address book default in Thunderbird ([issue #49](https://github.com/jobisoft/TbSync/issues/49))
- [ ] Maybe add [support for emails](https://github.com/jobisoft/TbSync/wiki/What-about-email-support-via-EAS%3F)
