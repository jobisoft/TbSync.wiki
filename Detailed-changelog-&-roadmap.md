### Changelog v0.6.9:
-  handle certificate errors
-  also handle certificate errors during autodiscover
-  add attendees support
-  keep flat folder hierarchy, but handle trashed folders separatly
-  sync multiple accounts no longer sequential, but parallel
-  get rid of error prone callback functions and use async/promise/yield 
-  fix provision logic 
-  allow to manually set device and user agent
-  add TB version and lightning version to debug log, maybe also names of other installed addons
-  implement local sync queue / fix general folder/account resync logic
-  check processRemoteChanges
-  check onModifyItem
-  check resync single folder / merge unsyncend changes
-  impl. recurring events (#21)
-  takeTargetOffline does not use unique names
-  fix #22 (fix of actual bug is postponed, until I get proper debug log)
-  fix #24 (fix of actual bug is postponed, until I get proper debug log)
-  add horde account option to cope with special horde EAS implementation
-  impl. ResponseRequested, AppointmentReplyTime & ResponseType (all 14.0)
-  impl. MeetingStatus

### Changelog v0.7:
 - handle exceptions of recurring events (changes to categories are [ignored](https://github.com/jobisoft/TbSync/pull/35#issuecomment-359286374))
 - add support for tasks
 - fix bug which prevented calendar (and task) to sync with EAS v2.5
 - fix startup bug ("Oops" message or "TbSync did not yet finish its init sequence")
 - visualize that something is currently syncing or waiting for a response from server (issue #34)
 - remove sync loop in case server used MoreAvailable

### Todo v0.7.x:
 - [ ] retry on network errors
 - [ ] limit upload/download data to 1 year
 - [ ] timezone data object does not set all parameters, unknown yet if that is bad
 - [x] remove entry from changelog only after it is confirmed by the server, not after it is send to the server
 - [ ] rewrite tz-push contact sync code
 - [ ] categories of outlook.com contacts do not sync
 - [ ] some contact fields cannot be cleared (fix blanks bug also for contacts group, not only for contacts2)
 - [ ] contact lists do not sync
 - [ ] fix S.Proust problem
 - [ ] bring back extended addressbook fields (#6)

### Todo v0.8.x:
 - [ ] improve invites
 - [ ] add support for global address book (if possible)
 - [ ] think about marking unsyced changes via category
 - [ ] add support for push sync ([heartbeat/ping](https://technet.microsoft.com/en-us/library/ff459598.aspx))
 