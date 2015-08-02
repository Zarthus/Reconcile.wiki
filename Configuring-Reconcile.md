This wiki page contains all configuration options for Reconcile with small comments describing what they do.
Do not grab the configuration from here - manually copy `config.example.json` to `config.json`

Some configuration options are required where others are optional. `config.py` will try its best to fill in every field if left out, even if required. Some will trigger a warning, but none of them will be a fatal error. You should however try to resolve warnings.

If you have an erroneous configuration, try putting your configuration file through a JSON validator like http://jsonlint.com/.

```js
{
  "irc": { // irc block
    "espernet": { // name of the block.
      "server": "irc.esper.net", // server to connect to.
      "port": 6667, // port to connect to - do not use a plus sign.
      "ssl": false, // connecting with ssl or not 
      "znc": "MyNick/MyNetwork:MyPassword", // (optional) If set to a string, we will watch for notices from ZNC asking us to authenticate, then send the string as PASS to the server. If you want to use ZNC, ensure server and port point to the right destinations.
      "ipv4": true, // use ipv4 or ipv6
      "bindhost": "ip address", // optional setting - configure a bindhost for Reconcile.

      "nick": "Reconcile", // the primary nickname to try. 
      "altnick": "Reconcile_", // if the primary nickname is taken, we connect with this instead. Leave blank for nick_

      "user": "reconcile", // the ident (also known as username) of the bot 
      "realname": "Zarthus his bot", // the real name of the bot, if left blank it will contain a link to the github repository

      "account": "zarthus-bots", // the account to identify to.
      "password": "irc-password", // the password the bot should use to identify to the account specified.
      "auth_string": "PRIVMSG NickServ@services.your.net :IDENTIFY %account% %password%", // Advanced config option, see the own wiki page for this option.

      "command_prefix": "!", // The prefix all commands will have.
      "invite_join": true, // join channels when invited by anyone
      "leave_empty_channels": true, // PART channels once the bot is the only user in it.
      "modes": "+w", // (optional) which modes should be set upon the bot on connection? needs + and - symbols.

      // Optional: List of things to do when just connecting. Such as opering up, sending a PASS or other things.
      // These commands should all be RAW commands.
      "perform": [ 
        "PRIVMSG Zarth-us :Hey! I am connected!",
        "PASS Reconcile/EsperNet:password"
      ],
      
      // This is an OPTIONAL setting. Not specifying means you will make use of storing and deleting channels dynamically.
      // If you only want your bot to be in a specific set of channels and nowhere else. As such, it is not shown in the default config.
      "channels": [
          "#channel1", "#channel2"
      ],

      // (optional) a debug channel where exceptions will be gisted to.
      "debug_chan": "#channel", 
      
      // A list of administrators, supports wildcard *, nickname (anything before !) can be left out.
      // administrators have access to everything, use this with caution.
      "administrators": [
        "Zarthus!Zarthus@zarth.us"
      ],
      
      "moderators": [
        "hej@hello.me",
        "bye@goodbye.net",
        "*@moderate.us"
      ],

      // (optional) A list of channels the 'join' command is unable to join.
      "disallowed_channels": [
        "#channel1", "#fakereconcile"
      ],

      "ignorelist": [
       "zarthus", "*@zarth.us"
      ]
    }
  },

  // a list of api keys some modules require, modules will automatically unload themselves if no api key was found.
  // It is recommended to move modules which you don't have an api key of to modules_disabled.
  "api_keys": {
    "something": "", // Api key for some application
    "somethingelse": "" // Api key for another application.
  },
  
  // modules: Any data a certain module needs.
  "modules": {
    "ClassNameOfModule": {
        // any data can be in here, in whichever format you wish to handle it. As long as it is logical.
    },
    
    // The entertainment module:
    "Entertainment": {
      "rate_limit_delay": 10 // time in seconds on how often you can use a command from this module.
    },

    "Factoid": {
      "global_factoids": true // Store factoids globally (the same for every channel) or per channel.
    },

    "FloodDetect": { // See wiki page Module: FloodDetect for more information
      "channels": "#zarthus", // Required, the module will not load without this.
      "report_channel": "#zarthus", // optional (but recommended) logging channel.

      "max_warnings": 3, // maximum amount of warnings to give before the final kickban.
      "message_interval": 10, // how many seconds until the timer resets?
      "message_max_per_interval": 8, // how many messages per interval
      "expiry_seconds": 7200 // when do we purge all warnings and bans from our knowledgebase.
    },

    "Quote": {
        "quote_ratelimit": 15, // how many seconds should (a channel | person) wait before being able to use `quote` again?
        "quote_ratelimit_individual": true // should we make the entire channel wait when a quote is used, or have the timeout be specific to one person.
    },

    "Seen": {
      "store_message": false // Store (up to 50 characters) of messages from people where applicable.
    },

    "Tell": {
      "max_tells": 3 // how many tells can someone (have | send).
    },

    "Weather": {
      "use_imperial": false, // Use the imperial or metric system.
      "forecasts_max": 1,  // How many forecasts should the bot message? Do not set this too high, it will get spammy. 5 is the max.
      "forecasts_ignore_night": false // Should we ignore night forecasts?
    },

    "XkcdHyphen": {
      "full_sentence": false // return partial (false) 'sweet ass-car' or full (true) 'that's a sweet ass-car'
    }
  },
  
  // bot metadata, generally data that is used in certain modules.
  "metadata": {
    "bot_version": "1.0", // the bot version
    "bot_maintainer": "Zarthus", // the bot maintainer, change this to your own name
    "github_url": "https:\/\/github.com\/zarthus\/reconcile", // a link to the github repository where the source code can be found
    "verbose": true, // verbosity; some things will not be logged if this is set to false. Can be useful for debugging.
    "db_dir": "db/", // In which folder do we store database files?
    "timestamp": "%H:%M", // strftime format of how a timestamp should look, https://docs.python.org/3/library/time.html#time.strftime
    "logger_terminal_colours": false, // Should we log terminal colours, or keep it all the same default colour? May cause issues depending on OS.
    "log_to_file": true, // Log everything by the logger to log_dir
    "log_timestamp": "%Y-%m-%d %H:%M:%S", // strftime() format of timestamps to display in log_dir/*.log files. Redundant setting if log_to_file is false.
    "log_dir": "logs" // directory to log content to.
  }
}
```