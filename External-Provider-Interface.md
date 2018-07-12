TbSync has been designed to support multiple sync providers, not only Exchange ActiveSync (EAS). It has an interface so that other extension can hook into TbSync to add alternative sync providers.

An example implementation is the prototype of the [EWS-4-TbSync](https://github.com/jobisoft/EWS-4-TbSync/releases/download/v0.1/TbSyncEws.xpi) extension (needs the latest beta of TbSync), with its actual [implementation of the interface](https://github.com/jobisoft/EWS-4-TbSync/blob/v0.1/content/ews.js).

By hooking into TbSync, the external provider extension can use the UI of TbSync to manage accounts and does not need to implement this on its own. Furthermore the general sync process is managed by TbSync. The external provider extension just needs to implement the raw sync methods, the actual server communication.

More information can be found in the [repository of the prototype](https://github.com/jobisoft/EWS-4-TbSync).
