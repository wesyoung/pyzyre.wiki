# SDIST
```
$ rm -rf dist/* && rm -rf build/*
$ pip install -r dev_requirements.txt
$ python setup.py sdist
```

# Wheel
```
$ rm -rf dist/* && rm -rf build/*
$ pip install -r dev_requirements.txt
$ PYZYRE_COMPILE=1 python setup.py build_ext bdist_wheel
```