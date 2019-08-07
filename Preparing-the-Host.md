# Preparing the Host - Debian
## 1. Installing Python Libraries
Cuckoo only fully supports **Python 2.7** at the time of this writing.

***

The following software packages from the apt repositories are required to get Cuckoo to install and run properly:

`$ sudo apt-get install python python-pip python-dev libffi-dev libssl-dev`

`$ sudo apt-get install python-virtualenv python-setuptools`

`$ sudo apt-get install libjpeg-dev zlib1g-dev swig`

### Install MongoDB
`$ sudo apt-get install mongodb`

