### Todo v0.7.x:
 - [x] remove entry from changelog only after it is confirmed by the server, not after it is send to the server
 - [x] limit download of event data as supported by EAS (all, last 6 month, last 3 months, last month, last 2 weeks)
 - [x] fix parser error on bad user data
 - [x] check for Commands after checking Response in sendlocalchanges
 - [x] allow for soft fail on rejected items (skip invalid items and sync all others, error message at the end, include ics string of skipped items in debug log) 
 - [x] store options from autodiscover to check if getItemEstimate, FolderDelete and GetUserInfo is allowed
 - [x] timezone data object does not set all parameters, unknown yet if that is bad (it is not, see [this](https://github.com/jobisoft/TbSync/commit/a8bb279e2c94941515bccf727c38974df47503d1) commit)
 - [x] rewrite account manager to work with TB60
 - [x] update OPTIONS periodically
 - [x] get rid of redundant type field in changelog
 - [x] autodiscover: parallelize request
 - [x] autodiscover: fix user redirect
 - [x] autodiscover: if autodiscover account failed to connect to server, run autodiscover again
 - [x] autodiscover: use full server url from autodiscover, not just the FQDN part
 - [ ] check all wbxml for xml violations
 - [ ] impr. guessing of timezone (currently only the offset is used, map names somehow?)
 - [ ] improve invites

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
 - [ ] think about marking unsyced changes via category
 - [ ] add support for push sync ([heartbeat/ping](https://technet.microsoft.com/en-us/library/ff459598.aspx))
 - [ ] allow write-protect mode (see [issue #50](https://github.com/jobisoft/TbSync/issues/50))

### Others:
 - [ ] Make TBSync/Exchange address book default in Thunderbird ([issue #49](https://github.com/jobisoft/TbSync/issues/49))
 - [ ] Maybe add [support for emails](https://github.com/jobisoft/TbSync/wiki/What-about-email-support-via-EAS%3F)
 