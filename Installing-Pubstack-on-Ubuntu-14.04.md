These instructions are broadly based on https://github.com/NBCUOTS/pubstack/blob/master/README.md

1. Install [Vagrant](http://www.vagrantup.com/downloads.html)

1. Install Virtualbox either from [Ubuntu repos](apt:virtualbox) or from Virtualbox [website](https://www.virtualbox.org/wiki/Downloads)

1. Install latest ansible from [ansible's PPA](http://docs.ansible.com/intro_installation.html#latest-releases-via-apt-ubuntu) (and not from Ubuntu repos)

1. Install NFS daemon
```
sudo apt-get install nfs-kernel-server nfs-common rpcbind
```

Follow the remaining steps on [README.md](https://github.com/NBCUOTS/pubstack/blob/master/README.md)
