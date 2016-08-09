# Installation

## Required tools
* [Python 2.7.x](http://docs.python-guide.org/en/latest/starting/installation/)
* [pip](https://pip.pypa.io/en/stable/installing/) (see below to install packages)
* protobuf (OS dependent, see below) ([protobuf github](https://github.com/google/protobuf))

## Recommanded tools
* [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
* [virtualenv](https://virtualenv.pypa.io/en/stable/installation/)
* [encrypt.dll](http://pgoapi.com/)

## Protobuf 3 installation
* Mac OS X:

  ```bash
  brew update && brew install --devel protobuf
  ```

* Windows: Download protobuf 3.0 [here](https://github.com/google/protobuf/releases/download/v3.0.0/protoc-3.0.0-win32.zip) and unzip bin/protoc.exe into a folder in your PATH.
* Linux:

  ```bash
  apt-get install python-protobuf
  ```

## Project installation (using virtualenv is recommended)
* Unix (Linux / Mac OS X)

   ```bash
   pip install -r requirements.txt
   ```

* Windows

   ```bash
   pip2 install -r requirements.txt
   ```
