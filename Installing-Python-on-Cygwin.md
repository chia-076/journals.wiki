Use https://cygwin.com/setup-x86_64.exe to install Python package. 

Followed by the steps below

```
wget https://pypi.python.org/packages/2.7/s/setuptools/setuptools-0.6c11-py2.7.egg#md5=fe1f997bc722265116870bc7919059ea
sh setuptools-0.6c11-py2.7.egg
easy_install requests
easy_install pip
```

Just in case `easy_install pip` was broken for some reason. 

Use the following 
`python -m ensurepip`