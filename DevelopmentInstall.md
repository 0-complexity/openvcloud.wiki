## Installation

0. Start an ssh agent and add your keys
1. Download this file https://github.com/0-complexity/openvcloud/blob/3.0/scripts/install/80-dockerinstallation.sh
2. bash 80-dockerinstallation.sh
3. You will then get the ip that you can use to connect to the docker.
4. ssh to the docker
5. run the postinstallation script scripts/install/90-postinstallation.py

```bash
~ 90-postinstallation.py --help

Post installation for ovc

optional arguments:
  -h, --help            show this help message and exit
  --itsyouonline-client-id ITSYOUONLINE_CLIENT_ID
                        itsyouonline client id
  --itsyouonline-client-secret ITSYOUONLINE_CLIENT_SECRET
                        itsyouonline client secret
  --orchestrator-api ORCHESTRATOR_API
                        0-orchestrator api URL
  --publichost PUBLICHOST
                        public host
  --public-vlan PUBLIC_VLAN
                        VLAN of public network
  --publicip-netmask PUBLICIP_NETMASK
                        netmask for the public network
  --publicip-start PUBLICIP_START
                        the start range of the public network
  --publicip-end PUBLICIP_END
                        the end range of the public network
  --publicip-gateway PUBLICIP_GATEWAY
                        the gatewy for the public network
  --develop             development mode (doesn't try to create a certificate)
```

```bash
jspython /opt/code/github/0-complexity/openvcloud/scripts/install/90-postinstallation.py \
    --itsyouonline-client-id deboeckj --itsyouonline-client-secret="-djjvZc84K6..." \
    --publichost 192.168.16.241 --publicip-netmask 24 --publicip-start 10.0.3.10 \
    --publicip-end 10.0.3.100 --publicip-gateway 10.0.3.254 --public-vlan 101 \
    --orchestrator-api 'http://10.147.11.13:5000' --develop
```