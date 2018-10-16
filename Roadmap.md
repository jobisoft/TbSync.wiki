Features marked with a tick have made it into the latest beta release, but are not yet available in the latest stable release.

### Todo:
- [ ] UI tabs
- [ ] OOF
- [ ] unsubscribe on delete
- [ ] check short birthday dates
- [ ] allow write-protect mode (see [issue #50](https://github.com/jobisoft/TbSync/issues/50))
- [ ] allow to set email identity
- [ ] add account sync log
- [ ] rewrite network code (fetch -> nsIChannel)
- [ ] add cardbook support
- [ ] add support for push sync ([heartbeat/ping](https://technet.microsoft.com/en-us/library/ff459598.aspx))

### Long term Todo:
- [ ] if task and event folder have the same name (on the server), map them into the same lightning calendar (as with SOGo or with any custom setup)
- [ ] add support for DeadOccur and Regenerate (or at least do not change the values) 
- [ ] fix issue #45 (lost attendees, owner)
- [ ] improve handling of invites
- [ ] check capabilities.alarms.maxCount and capabilities.attachments.supported

### Others:
- [ ] Make TBSync/Exchange address book default in Thunderbird ([issue #49](https://github.com/jobisoft/TbSync/issues/49))
- [ ] Maybe add [support for emails](https://github.com/jobisoft/TbSync/wiki/What-about-email-support-via-EAS%3F)
