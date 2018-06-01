### Kerio

The EAS 14.0 implementation of Kerio is broken when it comes to deletes. **Use EAS 2.5!** Also Kerio needs the [new sync method](https://github.com/jobisoft/TbSync/wiki/Rewrite-of-tzpush-contact-sync-code).



### Horde

Horde ignores the 2nd and 3rd email. At least the Groupware 5.2.22 edition. Also, per default the SQL backend uses too small fields for telephone numbers and titles, which results in lost data. Horde does not report this, but sends a clean ACK. **I suggest to use 300 chars for all fields.**



### Outlook.com

Outlook.com does not sync contact categories. There is nothing I can do about that.