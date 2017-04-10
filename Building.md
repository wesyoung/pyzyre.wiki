# SDIST
```
$ bash cleanup.sh
$ pip install -r dev_requirements.txt
$ python setup.py sdist
```

# Wheel
```
$ bash cleanup.sh
$ pip uninstall pyzyre pyzmq
$ pip install -r dev_requirements.txt
$ PYZYRE_COMPILE=1 python setup.py build_ext bdist_wheel
```