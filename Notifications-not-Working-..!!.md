Welcome to the timemanagement wiki!

If the Notifications do not work !! Try restarting the Daemon by running this command in Terminal on the Ubuntu Touch Device. 

`cd /opt/click.ubuntu.com/ubtms/current && export DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/32011/bus && timeout 15>  python3 src/daemon.py`

