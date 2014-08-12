And here is a bare module containing only the bare essentials:

```
"""
MyModule by Zarthus
Licensed under <license>
<optional contact details>

Module Description.
"""

from core import moduletemplate


class MyModule(moduletemplate.BotModule):

    def on_module_load(self):
        pass

    def on_module_unload(self):
        pass

    def on_privmsg(self, channel, nick, message):
        pass

    def on_action(self, channel, nick, action):
        pass

    def on_join(self, nick, channel):
        pass

    def on_part(self, nick, channel, message):
        pass

    def on_kick(self, nick, channel, knick, reason):
        pass

    def on_quit(self, nick, message):
        pass

    def on_command(self, channel, nick, command, commandtext, mod, admin):
        return False

    def on_numeric(self, numeric, data):
        pass
```