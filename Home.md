# Getting Started
## WITH System wide libaries
* install the necessary DRAFT libraries for zyre, czmq and zmq.
* install the pyzyre source (not the wheel)

```
$ wget -O /etc/yum.repos.d/zeromq-draft.repo http://download.opensuse.org/repositories/network:messaging:zeromq:git-draft/RHEL_7/network:messaging:zeromq:git-draft.repo

$ yum -y update
$ yum install -y gcc python-pip python-devel git libffi-devel openssl-devel htop git "@Development Tools" sqlite-devel \
    python-virtualenvwrapper uuid-devel uuid libuuid-devel zyre-devel

$ pip install pip --upgrade
$ pip install cython>=0.2
$ pip install pyzmq pyzyre --no-binary :all:
```

## WITHOUT System Wide Libraries
```
$ yum -y update
$ yum install -y gcc python-pip python-devel git libffi-devel openssl-devel htop git "@Development Tools" sqlite-devel \
    python-virtualenvwrapper uuid-devel uuid libuuid-devel

$ pip install pip --upgrade
$ pip install cython>=0.2
$ pip install pyzmq pyzyre --no-binary :all:
```
