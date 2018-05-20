This Add-On has started as a fork of TzPush, which only provided contact sync. I keept its contact sync code and added all the other features (events, tasks, autodiscover, manager UI). The contact sync code was hard to maintain, so I always took it as a black box. For task and event sync I created my own sync method.

With the release of TbSync v0.8, that tzpush contact sync code will be replaced by a complete rewrite using my own sync method.

That new sync method is done and already part of the latest beta, but not activated by default. To use the new sync method, set 

`extensions.tbsync.eas.use_tzpush_contactsync_code = false`

**That setting acts as the default for newly enabled account. So if you want to activate/deactivate the new sync code, you have to change the value AND also have to disable and re-enable your account. This is to prevent users from switching the sync method while syncing.**

More information on how to set this advanced configuration options can be found [here](https://github.com/jobisoft/TbSync/wiki/Advanced-configurations#extensionstbsynceasuse_tzpush_contactsync_code).