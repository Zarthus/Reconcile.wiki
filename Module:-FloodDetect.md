### FloodDetect by Zarthus

Licensed under MIT

This is a module that requires the bot to have OP in a channel.
It detects based on how often the user sends messages if they should be warned.

Note this however: This is not supposed to be a replacement for channel ops, it's just there to keep
control in a channel with large amounts of chatting.

The banmasks set are ineffecient and are not meant to go against ban evasion, they are supposed to give channel
ops the time to investigate the situation without some user wrecking havoc on the channel.

This module also unbans every ban the bot set on a purge.

It requires a lot of configuration, but the default values are generally fine. Ensure at LEAST "channels" is set.

### Config options (in config.json):
```
channels: string, Channels (, separated) to detect by default (nothing will happen if the bot is not in them)  
max_warnings: integer, number of warnings until nothing will happen (often equals a kickban or op supervision after)  
message_interval: integer, when a message expires and no longer counts towards the .. ->  
message_max_per_interval: integer, number of messages you can send before a warning is added.  
report_channel: string, much like "debug_chan", reports useful information to this channel (command uses, warnings).  
expiry_seconds: integer, Every expiry_seconds the bot will purge the storage, resetting warnings, and removing bans.  
```
Additionally, code-wise, if you need something more specific from the module. You can edit self.actions in
on_module_load(). This includes writing your own actions, and adjusting the settings to see what works best for your
channel.

### Known Issues:
 Channels with a ':' in them are not supported by the banlist. To fix this, manually adjust the code to use a different
 delimiter