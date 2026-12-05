# SSH Smart Console plugins

Shared plugins for [ssh-smart-console](https://github.com/caiena78/ssh-smart-console). Each folder is one plugin (`plugin.json` plus a Python script).

In the app, use **Plugins > Sync from repo** to copy these into your plugins folder. The sync only touches plugins that come from this repo: plugins you wrote yourself, and each plugin's `config.json`, are never changed.

- `dns/` - DNS server command from the site's NetBox `dns` custom field.
- `example/` - the smallest plugin; copy it to start your own.
- `site_baseline/` - DNS, syslog and SNMP location from NetBox site fields.
- `snmp/` - SNMP ACL, location, v3 users and groups, v2c strings for IOS / IOS-XE and NX-OS.

Plugin guide: the **Plugins** section of the app's README. Never commit secrets here.
