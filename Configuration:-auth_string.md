Authentication String
=====================

In Reconcile 1.2-dev ([`c2072d0`](https://github.com/Zarthus/Reconcile/commit/c2072d085a5af5cae6ea20cc51424a09a678409d)) a new configuration option was introduced to tackle the problem issue #46 introduced.

This configuration option is `auth_string`, it makes Reconcile compatible with all types of services.

The parser for `auth_string` loops over all available options in the network configuration block for the network, replacing variables formatted with two percent signs (`%variable%`) to their respective value. And verbosely logs any errors it encounters.

An auth_string looks like this: `PRIVMSG NickServ@services.your.net :IDENTIFY %account% %password%`.  

### Requirements
* An auth_string is sent as a raw message, so use raw-message syntax.  
* An auth_string has to start with `PRIVMSG`.
* If you do not want to make use of an auth_string, leave `password` and `auth_string` empty.

### Recommendations

There are a few default auth_strings we recommend you use, they are listed below:

| Network   | `auth_string`                                                         |
|-----------|-----------------------------------------------------------------------|
| AthemeNet | `PRIVMSG NickServ@services.atheme.org :IDENTIFY %account% %password%` |
| EsperNet  | `PRIVMSG NickServ@services.esper.net :IDENTIFY %account% %password%`  |
| freenode  | `PRIVMSG NickServ@services. :IDENTIFY %account% %password%`           |
| OFTC      | `PRIVMSG NickServ@services.oftc.net :IDENTIFY %password% %account%`   |
| QuakeNet  | `PRIVMSG Q@CServe.quakenet.org :AUTH %account% %password%`            |
| Rizon     | `PRIVMSG NickServ@services.rizon.net :IDENTIFY %password%`            |


### My auth string is wrong, how do I debug this?

If something is wrong, the first step is to turn `verbose` on in your configuration, or to check your log files. These will contain useful information in regards to what may be wrong.

If you can't figure it out, or everything appears to be OK, but it doesn't work as intended, check the README for support venues, or make a new issue on the GitHub repository.