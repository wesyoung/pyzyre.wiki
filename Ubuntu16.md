# Getting Started
* install the necessary DRAFT libraries from the daily build repo's for libzmq, czmq and zyre.
* install the pyzyre source (not the wheel)

```
$ wget -nv http://download.opensuse.org/repositories/network:/messaging:/zeromq:/release-draft/xUbuntu_16.10/Release.key -O Release.key
$ apt-key add - < Release.key

$ echo 'deb http://download.opensuse.org/repositories/network:/messaging:/zeromq:/release-draft/xUbuntu_16.10/ /' | sudo tee /etc/apt/sources.list.d/zeromq.list

$ apt-get update
$ apt-get install -y aptitude python-pip python-dev git htop virtualenvwrapper python2.7 python-virtualenv cython git \
    build-essential libtool pkg-config autotools-dev autoconf automake cmake libpcre3-dev valgrind libffi-dev zip \
    uuid-dev libzyre-dev

$ pip install pip --upgrade
$ pip install cython>=0.2
$ pip install pyzmq pyzyre --no-binary :all:
```