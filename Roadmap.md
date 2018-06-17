Features marked with a tick have made it into the latest beta release, but are not yet available in the latest stable release.

### Todo:
- [ ] inform user, that contact lists do not sync (use CategoryManager, which provides category based contact groups)
- [ ] add support for DeadOccur and Regenerate (or at least do not change the values) 
- [ ] fix issue #45 (lost attendees, owner)
- [ ] fix exchange 2007 issues (password, http 500 on getestimate)
- [ ] if task and event folder have the same name (on the server), map them into the same lightning calendar (as with SOGo or with any custom setup)
- [ ] disallow throw in process functions (the entire response needs to be processed)
- [ ] after tzpush is out, use background worker to do the actual syncing (or any other multi-thread tech)
- [ ] improve handling of invites
- [ ] add account sync log
- [ ] add support for push sync ([heartbeat/ping](https://technet.microsoft.com/en-us/library/ff459598.aspx))
- [ ] allow write-protect mode (see [issue #50](https://github.com/jobisoft/TbSync/issues/50))

### Others:
- [ ] Make TBSync/Exchange address book default in Thunderbird ([issue #49](https://github.com/jobisoft/TbSync/issues/49))
- [ ] Maybe add [support for emails](https://github.com/jobisoft/TbSync/wiki/What-about-email-support-via-EAS%3F)
