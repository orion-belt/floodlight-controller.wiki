Welcome to the floodlight-charm wiki!

#### Install Juju
```
snap install juju classic
```

#### Set up lxd
Before using juju with lxd, you should firstly configure it (please refer to [https://docs.jujucharms.com](https://docs.jujucharms.com) for more details):
```
sudo lxd init 
```
Here is an example of the configuration:
```
Would you like to use LXD clustering? (yes/no) [default=no]: 
Do you want to configure a new storage pool? (yes/no) [default=yes]: 
Name of the new storage pool [default=default]: lxd
Name of the storage backend to use (btrfs, ceph, dir, lvm, zfs) [default=zfs]: 
Create a new ZFS pool? (yes/no) [default=yes]: 
Would you like to use an existing block device? (yes/no) [default=no]: 
Size in GB of the new loop device (1GB minimum) [default=15GB]: 
Would you like to connect to a MAAS server? (yes/no) [default=no]: 
Would you like to create a new local network bridge? (yes/no) [default=yes]: 
What should the new bridge be called? [default=lxdbr0]: 
What IPv4 address should be used? (CIDR subnet notation, “auto” or “none”) [default=auto]: 
What IPv6 address should be used? (CIDR subnet notation, “auto” or “none”) [default=auto]: none
Would you like LXD to be available over the network? (yes/no) [default=no]: 
Would you like stale cached images to be updated automatically? (yes/no) [default=yes] 
Would you like a YAML "lxd init" preseed to be printed? (yes/no) [default=no]:
```

```
sudo adduser $USER lxd
newgrp lxd
```
#### Set up Juju controller
```
juju bootstrap localhost localhost
```

#### Deploy floodlight charm
```
git clone https://github.com/orion-belt/floodlight-charm
juju deploy ./floodlight-charm
```
On successful build, you can following status on juju console

````
ubuntu@ubuntu:~$ juju status --relations --color
Model    Controller  Cloud/Region         Version  SLA          Timestamp
default  localhost   localhost/localhost  2.6.5    unsupported  17:54:49+08:00

App         Version  Status  Scale  Charm       Store  Rev  OS      Notes
floodlight           active      1  floodlight  local    4  ubuntu  

Unit           Workload  Agent      Machine  Public address  Ports  Message
floodlight/5*  active    executing  5        10.153.185.252         (install) Running floodlight

Machine  State    DNS             Inst id        Series  AZ  Message
5        started  10.153.185.252  juju-89f080-5  xenial      Running
```