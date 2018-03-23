# Install OpenDiamond

This will install the OpenDiamond server, libdiamondfilter.so and system hook for scope cookie.

## Install System Dependencies

```bash
# Enable multiverse
# sed -i "s/xenial main/xenial main multiverse/" /etc/apt/sources.list
sudo apt-get update
sudo apt-get install \
    automake \
    build-essential \
    desktop-file-utils \
    git \
    libglib2.0-dev \
    libtool \
    python \
    python-dateutil \
    python-dev \
    python-lxml \
    python-m2crypto \
    python-pil \
    python-setuptools \
    python-yaml \
    socat \
    xml2rfc
```

## Build from source

```bash
git clone https://github.com/cmusatyalab/opendiamond.git
cd opendiamond
autoreconf -f -i
./configure
make
sudo make install
sudo ldconfig
```

## Install Python Dependencies
**You can skip this step if you are only running client applications.**

**The requirement file contains dependencies for ALL Diamond components and is thus long. You probably don't need all of them depending on your use case.**
```bash
pip install -r requirements.txt
```

# Build OpenDiamond Java Client Library
It provides Java interfaces to communicate with Diamond servers in the OpenDiamond protocol.
It is needed for all Java-based client applications.

Build from source:
```bash
# Pre-requisite: jdk and ant
wget http://diamond.cs.cmu.edu/packages/source/opendiamond/opendiamond-java-8.0.1.tar.gz
tar zxf opendiamond-java-8.0.1.tar.gz
cd opendiamond-java-8.0.1
ant build
``` 

# Install HyperFind