# Preparing the Host - Debian
## 1. Installing Python Libraries
Cuckoo only fully supports **Python 2.7** at the time of this writing.

***
The following software packages from the apt repositories are required to get Cuckoo to install and run properly:

     $ sudo apt-get install python python-pip python-dev libffi-dev libssl-dev
     $ sudo apt-get install python-virtualenv python-setuptools
     $ sudo apt-get install libjpeg-dev zlib1g-dev swig

### MongoDB
In order to use the Django-based Web Interface, MongoDB is required  

    $ sudo apt-get install mongodb

### PostgreSQL
In order to use PostgreSQL as database (our recommendation), PostgreSQL will have to be installed as well:

    $ sudo apt-get install postgresql libpq-dev

### Pydeep
First install Ssdeep:

    $ wget http://sourceforge.net/projects/ssdeep/files/ssdeep-2.13/ssdeep-2.13.tar.gz/download -O ssdeep-2.13.tar.gz
    $ tar -zxf ssdeep-2.13.tar.gz
    $ cd ssdeep-2.13
    $ ./configure
    $ make
    $ sudo make install

Then confirm SSdeep is installed by exiting the directory with the _cd_ command:

    $ cd
    $ ssdeep -V 

Now you can install Pydeep:

    $pip install pydeep

Verify that Pydeep has been installed:

    $ pip show pydeep

The command above should give a result looking like this:

    _ NOT CODE!_
    Name: pydeep
    Version: 0.2 
    Location: /usr/local/lib/python2.7/dist-packages 
    Requires:
    _ NOT CODE!_

s