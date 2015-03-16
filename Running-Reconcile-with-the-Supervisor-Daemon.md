Running Reconcile under supervisord is possible, here's how:

You will need to create two files:

````<repository root>/supervisord.compat.sh````

````bash
#!/bin/bash
cd $(dirname $0)
rm ircbot.pid
exec /usr/bin/python3 bot.py
````

```` /etc/supervisor/conf.d/reconcile.conf ````

````
[program:reconcile]
command=<absolute path to repository root>/supervisord.compat.sh
user=<user under which you wish to run reconcile, don't use root>
autostart=true
autorestart=true
stderr_logfile=/var/log/supervisor/reconcile.error.log
stdout_logfile=/var/log/supervisor/reconcile.out.log
````

After creating these files and filling in the missing values ````<...>```` you can now run this and reconcile should start, assuming your config file is valid:
````
sudo supervisorctl reread
sudo supervisorctl update
````

Congratulations! Reconcile will now start on boot.