```py
"""
ExampleModule by Zarthus
Does things that you expect an Example to do.
"""

from core import moduletemplate


class Example(moduletemplate.BotModule):

    def on_module_load(self):
        # Any exceptions raised within on_module_load will prevent the module from loading,
        # requireApiKey raises an exception, stating the user will need to add an API key for
        # the 'example' in his configuration.
        # If it does not fail, self.api_key["example"] is set to the API key.
        self.requireApiKey("example")
        
        self.register_command("example", None, "Reply to the user saying this is an example command.", self.PRIV_NONE)
        self.register_command("nexample", None, "Notice the user saying this is an example command.", self.PRIV_NONE)
        self.register_command("api", None, "Notice the user with the API key of 'example'", self.PRIV_MOD, ["getapi"])
        
    def on_module_unload(self):
        pass

    def on_privmsg(self, target, nick, message):
        """
        On privmsg gets sent to the module whenever someone says something to a channel.

        You can handle things like regexes in here, but for general commands you should
        use on_command.
        """
        # Examples on how you can log in modules, do *not* use print()
        self.log("A private message by {} has been received.".format(nick))
        
        if target.startswith("#"):
            if "help me" in message: 
                self.warning("{} is requesting assistance in {}!".format(nick, target))

            if "log an error" in message:
                self.error("{} said '{}' in {}".format(nick, message, target))

    def on_action(self, target, nick, action):
        """See on_privmsg"""
        pass


    def on_command(self, target, nick, command, commandtext, mod, admin):
        """
        On command is triggered when someone prefixes the bot by its name, or
        When the command_prefix is sent as first character in a message.

        This means not everything is a command. Modules are to do this on their own.
        In here you could define something like:

        if command == "hello":
            return self.message(target, nick, "Hello!")

        The returning of True is important! This means no other modules
        will receive an on_command call, because one has already been processed.

        Return False if no command was processed.
        """

        # Example command, sends a message to the channel.
        if command == "example":
            return self.message(target, nick, "This is an example module command")

        # Another example command where instead of messaging the channel, we send a notice to the user.
        if command == "nexample":
            return self.notice(nick, "This is an example module command with a notice")

        # Lastly, a command which checks if the user is an administrator, and then sends the 'example' API
        # key back to the admin.
        if (command == "api" or command == "getapi") and admin:
            return self.notice(nick, "Your API key is: {}".format(self.api_key["example"]))

        return False
        
    def on_numeric(self, numeric, data):
        """
        Whenever the server sends a numeric reply thos callback gets called.
        
        numeric: integer, numeric sent by the server.
        data: string, anything after the numeric. What varies per numeric.
        """
        pass

```
