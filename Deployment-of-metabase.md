Some users desire to look at the database more in-depth. [Metabase](://www.metabase.com/) can be useful here.

## 1. [Download](http://www.metabase.com/start/jar.html)

Download the jar-file and store it in `/usr/local/lib/metabase.jar`.

## 2. Create an executable

Create an executable file in `/usr/local/bin/metabase`

```sh
#!/bin/sh

export MB_DB_TYPE=mysql
export MB_DB_PORT=3306
export MB_DB_DBNAME=metabase
export MB_DB_USER=metabase
export MB_DB_PASS="*******"
export MB_DB_HOST=localhost

export MB_JETTY_HOST=localhost # be careful

exec java -Dfile.encoding=UTF-8 -Xmx256m -jar /usr/local/lib/metabase.jar $@
```

and `chmod 0550 /usr/local/bin/metabase` to avoid leaking credentials.

## 3. Setup account

As root, run

```
# useradd -M -r -U metabase
# chown :metabase /usr/local/bin/metabase
```

Also create a MySQL database

```
# mysql
mysql> CREATE DATABASE metabase;
mysql> GRANT ALL ON metabase.* TO metabase@'localhost' IDENTIFIED BY '*****';
mysql> quit
```

and update the password in `/usr/local/bin/metabase`.

## 4. Setup reverse proxy

This is [not yet supported](https://github.com/metabase/metabase/issues/2090) by Metabase, but we can get there.
To allow access from the web, setup a reverse proxy. Add inside any `VirtualHost` in `/etc/apache2/sites-enabled/default-ssl` 

```apache
ProxyPass /metabase http://localhost:3000/
ProxyPass /app/ http://localhost:3000/app/
ProxyPass /api/ http://localhost:3000/api/
```

## 5. Create init script

To start it at startup, create an init script. For example, put this in `/etc/init.d/metabase`

```sh
#!/bin/sh
### BEGIN INIT INFO
# Provides:          metabase
# Required-Start:    $all
# Required-Stop:     $all
# Should-Start:      $portmap
# Should-Stop:       $portmap
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# X-Interactive:     false
# Short-Description: Metabase
# Description:       Metabase database query web-server
### END INIT INFO

SERVICE_NAME="Metabase"
PIDFILE=/var/run/metabase.pid
USER=metabase
EXECUTABLE=/usr/local/bin/metabase

. /lib/lsb/init-functions

case "$1" in
start)
    log_daemon_msg "Starting $SERVICE_NAME" "$SERVICE_NAME"
    start-stop-daemon --pidfile $PIDFILE --make-pidfile --background --chuid $USER --startas $EXECUTABLE --start
    log_daemon_msg "$SERVICE_NAME started" "$SERVICE_NAME"
;;
stop)
    log_daemon_msg "Stopping $SERVICE_NAME" "$SERVICE_NAME"
    start-stop-daemon --pidfile $PIDFILE --remove-pidfile --stop
    log_daemon_msg "$SERVICE_NAME stopped" "$SERVICE_NAME"
;;
restart|reload|force-reload)
    $0 stop
    sleep 1
    $0 start
;;
status)
    start-stop-daemon --pidfile $PIDFILE --status
    case $! in
        0)
            log_daemon_msg "$SERVICE_NAME is running" "$SERVICE_NAME"
        ;;
        1)
            log_daemon_msg "$SERVICE_NAME is not running (pid file exists)" "$SERVICE_NAME"
        ;;
        2)
            log_daemon_msg "$SERVICE_NAME is not running" "$SERVICE_NAME"
        ;;
        3)
            log_daemon_msg "unable to determine status of $SERVICE_NAME" "$SERVICE_NAME"
        ;;
    esac
;;
esac
exit 0
```

Then `chmod 0755 /etc/init.d/metabase` and check it runs using `service metabase start`.
If you like it (on Debian-based distros), run `update-rc.d metabase defaults`.