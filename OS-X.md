** Currently only works with py2 **
```
$ brew install autoconf
$ brew install zeromq
$ brew install czmq --HEAD --with-drafts
$ brew install zyre --HEAD --with-drafts
$ pip install pyzmq pyzyre --no-binary :all:
$ zyre-chat -h
```