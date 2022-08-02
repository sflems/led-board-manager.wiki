# Remotely Viewing Your Board Manager via SSH Tunnel

1. Open tunnel from your local machine to the remote Pi:
```
ssh user@hostname -L 0.0.0.0:LOCAL_PORT:localhost:REMOTE_PORT
```
###### Ex. 1:
```
ssh pi@mydns.duckdns.org -L 0.0.0.0:8080:localhost:9002
```
###### Ex. 2:
```
ssh pi@SOME_PUBLIC_IP -p50022 -L 0.0.0.0:8080:localhost:9002
```

2. From here access the `led-board-manager` dashboard of the remote machine at `http://LOCAL_IP:8080`.

***

You've just taken the remote Pi's port 9002 and passed it through your tunnel to the local machine's port `8080`... much wow!
###### *Note 1: An SSH port must be open in your router to allow remote connections.*
###### *See also: VPNs*

