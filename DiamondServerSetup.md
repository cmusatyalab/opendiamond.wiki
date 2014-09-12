# Setting up a Diamond server

1. Install and start [Redis](http://redis.io/). Tested on Redis 2.8.12.

1. Install opendiamond
  - If installing from source, you will need the Python Imaging Library, python-dateutil, redis-py, simplejson, M2Crypto, PycURL, and python-paste.  If installing from Git, you will additionally need xml2rfc 2.x.

    ```Bash
    aclocal
    autoconf
    autoheader
    automake --add-missing
    ./configure --prefix=/path/to/prefix
    make install
    ```

  - If installing from RPM, you will need the opendiamond-server and opendiamond-scopeserver packages.

1. Create the directory `~/.diamond`

1. If you have a [[scope server|ScopeServerSetup]], copy the cookie signing public keys to ~/.diamond/CERTS. This file contains public keys of signers we want to accept a [[scope cookie|ScopeCookie]] from.
   - If this is your first Diamond server and do not want to set up a scope server yet, you should generate a self-signed certificate to make it possible to sign your own scope cookies.

            certtool --generate-privkey --outfile ~/.diamond/key.pem
            certtool --generate-self-signed --load-privkey ~/.diamond/key.pem --outfile ~/.diamond/CERTS
     It does not matter much what you fill in, as long as the expiration date is sufficiently far in the future.

1. Edit .diamond/diamond_config and add the following:

        DATAROOT /path/to/diamond/files
        INDEXDIR /path/to/diamond/indexes
        CACHE localhost
        SERVERID fully.qualified.domain.name
   DATAROOT and INDEXDIR are used by the dataretriever. CACHE gives the address of your Redis server. The SERVERID is optional and only needed if diamondd is unable to resolve its own name as used in the scope cookie.

1. If you are running Linux kernel 2.6.32 or above, it is recommended that you enable cgroup support in diamondd.  This will allow diamondd to ensure all processes started by a search are killed when the search terminates.  To do this, create an empty directory /var/lib/diamond/cgroup and arrange for these commands to be executed at system boot:

        mount -t cgroup -o none,name=diamond none /var/lib/diamond/cgroup
        chown DIAMONDUSER /var/lib/diamond/cgroup
   Then add the following to .diamond/diamond_config:

        CGROUPDIR /var/lib/diamond/cgroup

1. Run the dataretriever and diamondd:

        dataretriever -d
        diamondd
1. Now we can create a scope cookie that when passed to the client will allow diamondd to retrieve the list of objects.
 This is very dependent on which dataretriever backend is used. The 'classic' diamond_store backend reads a file in INDEXDIR that lists path names relative to DATAROOT. The filename if this index file should start with GIDIDX and is followed by 16 (hexadecimal) characters. By default, the dataretriever returns this list of objects when accessed by diamondd as `http://localhost:5873/collection/XXXXXXXXXXXXXXXX`, where the X's match the GIDIDX filename.

 A cookie that does not expire for about 3 years which accesses files listed in index file `INDEXDIR/GIDIDX0000000000000000`, would be generated as follows:

        cookiecutter -v -e 100000000 -s <servername> -u http://127.0.0.1:5873/collection/0000000000000000


 The cookie should be placed in `~/.diamond/NEWSCOPE` on the client in order to be read by Diamond applications.

1. Test the server by using a Diamond application to run a search.  If an error is displayed, or if the search starts and then immediately stops, you can debug the server configuration by examining log files in `~/.diamond/logs` on the server or by running `diamondd` with the `-d` option.