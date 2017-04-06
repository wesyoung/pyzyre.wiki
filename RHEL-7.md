```
$ wget -O /etc/yum.repos.d/zeromq-draft.repo http://download.opensuse.org/repositories/network:messaging:zeromq:git-stable/RHEL_7/network:messaging:zeromq:git-draft.repo

$ apt-get update
$ apt-get install -y libzmq5-devel zyre

$ ldconfig

$ pip install pip --upgrade
$ pip install pyzmq --no-binary :all:
$ pip install pyzyre
```