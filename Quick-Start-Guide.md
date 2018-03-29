The blockchain can be run in two environments. Docker is the recommended environment due to allowing multiple peer to peer nodes to be run on a single machine.
1. A single node can be run on a machine with Python 3.7 installed.
1. Multiple nodes can be run a single machine with Docker installed.

# Single Machine

A single node can be on a machine with Python 3.7 installed. It may work with older versions of Python 3; however, it is not guaranteed.

All commands should be run from the root directory once the project has been cloned or downloaded.

## 1. Dependencies
The dependencies can be installed using `pip`. If you have multiple Python versions installed installed on the version, you may need to use `pip3` instead.

```
pip3 install -r requirements.txt
```

## 2. Running
To run the project once dependencies have been installed you can use either `python` or `python3` depending on if you have multiple Python versions installed.

```
python3 __main__.py
```