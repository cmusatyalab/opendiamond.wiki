# Install OpenDiamond

This will install the OpenDiamond server, libdiamondfilter.so and system hook for scope cookie.

## Install System Dependencies

```bash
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

**The requirement file contains dependencies for ALL Diamond components -- diamondd, dataretriever, scopeserver -- and is thus long. You probably don't need all of them depending on your use case.**
```bash
pip install -r requirements.txt
```

# Build OpenDiamond Java Client Library

Follow the steps at [cmusatyalab/opendiamond-java](https://github.com/cmusatyalab/opendiamond-java)

# Install HyperFind

Follow the steps at [cmusatyalab/hyperfind](https://github.com/cmusatyalab/hyperfind)