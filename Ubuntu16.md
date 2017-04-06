# Install

```
$ wget -nv http://download.opensuse.org/repositories/network:messaging:zeromq:git-draft/xUbuntu_16.04/Release.key -O Release.key
$ apt-key add - < Release.key

# https://software.opensuse.org/download/package.iframe?project=network:messaging:zeromq:git-draft&package=zyre
$ echo 'deb http://download.opensuse.org/repositories/network:/messaging:/zeromq:/git-draft/xUbuntu_16.04/ /' > /etc/apt/sources.list.d/zeromq.list

$ apt-get update
$ apt-get install -y aptitude python-pip python-dev git htop virtualenvwrapper python2.7 python-virtualenv cython git \
    build-essential libtool pkg-config autotools-dev autoconf automake cmake libpcre3-dev valgrind libffi-dev zip \
    uuid-dev libzmq5-dev libczmq-dev libzyre-dev zyre

$ pip install pip --upgrade
$ pip install cython>=0.2
$ pip install https://github.com/minrk/pyzmq/archive/873bd714dcab721914526b70967041126338b158.zip
$ pip install pyzyre --no-binary
```