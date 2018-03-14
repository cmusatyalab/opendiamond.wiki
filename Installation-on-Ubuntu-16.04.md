# Install OpenDiamond

This will install the OpenDiamond server, libdiamondfilter.so and system hook for scope cookie.

## Install system dependencies

```bash
# Enable multiverse
sed -i "s/xenial main/xenial main multiverse/" /etc/apt/sources.list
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
ldconfig
```

# Install HyperFind