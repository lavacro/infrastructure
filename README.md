# Infrastructure #

In the event there is a catastrophic event for any of my infrastructure and/or
services running on them, this is what be required to recreate them.

I have 4 onsite servers, and each is running one or more services:

## server ##

- iptables
- dhcpd
- postgresql
- HA Proxy

- [LXC](lxc/README.md):
  - jumphost
  - [kafka](kafka/README.md)
  - ftp
  - infrastructure

## pi4apps ##

[Docker](docker)
- redis
- gitea
- [registry](registry/README.md)

## automation host ##

- [Keycloak](keycloak/README.md)
- Docker
  - pi-hole
  - [ceos router and switch images](ceos/README.md)
- SMTP: postfix
- IMAP: dovecot
- (deprecated) [Nautobot](nautobot/README.md)

## nube ##

- nfs
- samba
- Prometheus
- Alertmanager
- Grafana
- bind9
- [MongoDB](mongodb/README.md)
- squid
- [HashiCorp Vault](vault/README.md)


## kube ##

See [kube](kube)

## Ollama ##
```
/etc/systemd/system/ollama.service 

[Unit]
Description=Ollama Service
After=network-online.target

[Service]
ExecStart=/usr/local/bin/ollama serve
User=ollama
Group=ollama
Restart=always
RestartSec=3
Environment="PATH=/home/david/.nvm/versions/node/v20.20.2/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:/home/david/node-v24.16.0-linux-x64/bin"
Environment="OLLAMA_HOST=0.0.0.0:11434"

[Install]
WantedBy=default.target
```
