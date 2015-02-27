## Systemd
**/etc/systemd/system/minstrel.service**

    [Unit]
    Description=Minstrel music server
    After=network.target

    [Service]
    User=<username>
    Group=<groupname>
    ExecStart=/usr/local/bin/minstrel --music /home/<username>/Music --port 8080

    [Install]
    WantedBy=multi-user.target

## Upstart
**/etc/init/minstrel**

    description "Minstrel music server"

    start on runlevel [2345]
    stop on runlevel [!2345]

    respawn
    respawn limit 10 5
    umask 022

    console log

    setuid <username>
    setgid <grouname>

    exec /usr/local/bin/minstrel --port 8080 --music /home/<username>/Music
