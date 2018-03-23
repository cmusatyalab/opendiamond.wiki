## Install build dependencies

    #!/bin/sh
    sudo apt install default-jdk ant

Install opendiamond (for newscope hook).

## Opendiamond-java

    #!/bin/sh
    git clone https://github.com/cmusatyalab/opendiamond-java.git
    cd opendiamond-java
    ant jar
    sudo cp opendiamond.jar /usr/share/java

## Hyperfind

    #!/bin/sh
    git clone https://github.com/cmusatyalab/hyperfind.git
    cd hyperfind
    sh lib/get-libs.sh
    ant jar

## diamond-core-filters
    owncloud...

## Get a scope cookie
    https://scopeserver.cmusatyalab.org/
