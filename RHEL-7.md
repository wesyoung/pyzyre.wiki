```
$ wget -O /etc/yum.repos.d/zeromq-draft.repo http://download.opensuse.org/repositories/network:messaging:zeromq:git-draft/RHEL_7/network:messaging:zeromq:git-draft.repo

$ yum -y update
$ yum install -y gcc python-pip python-devel git libffi-devel openssl-devel htop git "@Development Tools" sqlite-devel \
    python-virtualenvwrapper uuid-devel uuid libuuid-devel zyre-devel

$ pip install pip --upgrade
$ pip install https://github.com/minrk/pyzmq/archive/873bd714dcab721914526b70967041126338b158.zip
$ pip install pyzyre --no-binary
```