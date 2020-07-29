add the following to nat-start script under /jffs/scripts/

```console
#!/bin/sh

WVPNROUTE=`ip route show | grep -i -a "dev wg"`
logger -s -t "($(basename $0))" $$ "Checking if WireGuard is UP...."$WVPNROUTE
if [ "$WVPNROUTE" != "" ];then
        logger -s -t "($(basename $0))" $$ "**Warning WireGuard is UP.... restarting WireGuard"
        /opt/etc/init.d/S50wireguard restart
fi
```

after adding the script file named: S50wireguard under /opt/etc/init.d/ folder (and don't forget to set permission of the script via chmod 755 S50wireguard)

```console
#!/bin/sh

PATH=/opt/sbin:/opt/bin:/opt/usr/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

Mode=server     #server or client

#server
export Subnet=10.50.50.1/24   #e.g.)10.50.50.1/24
export wgport=51820

#client
export LocalIP=   #e.g.)10.50.50.2
Route=default   #default or policy
export wgdns=
export Nipset=wgvpn

case $1 in
        start)
        logger "Starting WireGuard service."
        if [ "$Mode" == "server" ] ; then
                /opt/etc/wireguard/wg-server

                elif [ "$Mode" == "client" ] && [ "$Route" != "policy" ] ; then
                        /opt/etc/wireguard/wg-up
                else
                        /opt/etc/wireguard/wg-policy
        fi
        ;;
        stop)
                logger "Stopping WireGuard service."
                /opt/etc/wireguard/wg-down
        ;;
        restart)
        logger "Restarting WireGuard service."
        /opt/etc/wireguard/wg-down
        sleep 2
        if [ "$Mode" == "server" ] ; then
                /opt/etc/wireguard/wg-server

                elif [ "$Mode" == "client" ] && [ "$Route" != "policy" ] ; then
                        /opt/etc/wireguard/wg-up
                else
                        /opt/etc/wireguard/wg-policy
        fi
        ;;
        *)
        echo "Usage: $0 {start|stop|restart}"
        ;;
esac
```