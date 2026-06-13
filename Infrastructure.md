# Infrastructure for team 1

## Network Diagram

<div align="center">
<img width="661" height="511" alt="Diagrama de red drawio" src="https://github.com/user-attachments/assets/1331047e-8c3f-485a-a1cc-63070542710a"/>
</div>

### Router Configuration
We'll be configuring the router INFRA1 to have access to our network and having access to internet via Tec. This is the router we had access to. 

After booting up the router the first time the first thing to do is to add a hostname and enable the password to avoid unauthorized access.

```cisco
Router>enable
Router#conf t
Router(config)#hostname INFRA1
Router(config)#enable secret your_secure_password
```

After having this initial setup we can begin configuring our interfaces.

1. First we'll configure the interface connected to the Tec network.

In configure global mode
```cisco
INFRA1(config)#interface g0/0/0
INFRA1(config-if)#ip address dhcp
INFRA1(config-if)#no shutdown
``` 

2. Next is to configure the interface connected to our local network

Also on configure global mode
```cisco
INFRA1(config)#interface g0/0/1
INFRA1(config-if)#ip address 172.16.10.254 255.255.255.0
INFRA(config-if)#no shutdown
```

3. After configuring interfaces we will need to add the static routes to the networks that belong to the cloud that we have access via de router(firewall).

These networks are not defined within the diagram but are the following:
- 192.168.200.0/24
- 192.168.133.0/24

On configure global mode
```cisco
INFRA1(config)#ip route 192.168.200.0 255.255.255.0 172.16.10.10
INFRA1(config)#ip route 192.168.133.0 255.255.255.0 172.16.10.10
```

4. We are missing our configuration NAT to have a way out to the Tec network, the implementation for PAT overload is the following

On configure global mode
```cisco
INFRA1(config)#access-list 1 permit 172.16.10.0 0.0.0.255
INFRA1(config)#ip nat inside source list 1 interface g0/0/0 overload
```

Now the router know what traffic to translate but we need to configure which interface is inside and outside.
```cisco
INFRA1(config)#interface g0/0/0
INFRA1(config-if)#ip nat outside
INFRA1(config)#interface g0/0/1
INFRA1(config-if)#ip nat inside
```

With this configuration our traffic is translating correctly.

#### PAT for running application

The configuration presented before allows connection for initial moments of the development. After deploying successfully our application we can expose the application to certain port using PAT with the next command

```cisco
INFRA1(config)#ip nat inside source static tcp 172.16.10.154 443 interface g0/0/0 8765
```
With this we can access the application running on 172.16.10.154 (which in our case is our Nginx instance) on port 443 using the IP given by the Tec network's DHCP in port 8765

This would be the end of the configuration for the router.
