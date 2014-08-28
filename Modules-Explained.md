## Example modules

This is an example module class to be put in the modules/ folder.

By default it has it's module name as `self.module_name` and `self.db_dir` accessable and the following public callbacks:  
```
on_module_load(), on_module_unload(), 
on_privmsg(channel, nick, message), on_action(channel, nick, action),  
on_join(self, nick, channel), on_part(self, nick, channel, message),
on_kick(self, nick, channel, knick, reason), on_quit(self, nick, message),
on_command(channel, nick, command, commandtext, mod, admin),  
on_numeric(numeric, data)`  
```

To respond to users, you can use the method `reply_target(target, nick, message)`, where nick may be None, and it will not preceed the message with the users nickname. 
Be careful your bot does not trigger fantasy commands accidentally if you choose to not use a `nick` parameter, prefixing your message with something at all times is recommended.  

For a more personal message, you can use `reply_notice(nick, message)` -- sending a notice to the user.  

The last method of communicating is `reply_action(target, action)`, sending a CTCP ACTION to the target. Sparing use of this is recommended, as it is not rate limited.  

There are numerous helper functions to help you determine if an user is on a channel, op, etcetera.
```
getChannelData(channel)  # Retrieve array of users on channel.
getUserData(nick)  # Retrieve array of data about user. 

isBotAdmin(nick), isBotMod(nick),
isOper(nick), isIdentified(nick),
isOp(nick, channel), isVoice(nick, channel), isOn(nick, channel)
```

To get a metadata entry from the config, use `getMetadata("metadata")`, and by default any configuration that matches your class name from the config is loaded in `self.module_data`.  

If you want to log things within your module, there are six methods to do this, they all only require the parameter `message`, these should be used over `print()` at all times. These commands are
```
self.log("This is a normal log message.")
self.log_verbose("This will only show up if the metadata setting verbose is set to true.")
self.warning("This is a warning, put your hands in the air.")
self.warning_verbose("This will only show up if the metadata setting verbose is set to true.")
self.error("A severe error has occurred within the function throw_an_error()")
self.debug("Only use this if something *seriously* went wrong, this will both message debug_chan if set, "
           "as well as be logged.")
```

Last is the `requireApiKey("apiname")` to be placed in the on_module_load callback, for a proper example of this please see [Example: Full Module](https://github.com/Zarthus/Reconcile/wiki/Example:Full-Module).  



A module at minimum needs only to extend the BotModule template. Although It won't do anything that way, so you do have to interact with one or more callbacks.
Ideally, untill a more automated system is made, you define `getAvailableCommands(self)` returning a dict of commands available.

Do not forget to check [CONTRIBUTING.md](../CONTRIBUTING.md) to view the guidelines of contributing to this repository.

Should you wish examples, have a look at the `bare module` and `full module` wiki pages.  

## My module is done, what should I do now?

Check if your module will pass the checks travis will invoke with `python travis/test_module.py modulename` and verify it lives up to the [CONTRIBUTING.md](../CONTRIBUTING.md) standards.  

If it says it's good to go, go ahead and make a pull request.