# Welcome to Accord Wiki!
- NOTE : This page is under construction.
- Currently, the infomarion for accord is available from : http://www.osrg.net/accord

## Getting Started

For debian package based systems:

    $ sudo aptitude install corosync libcorosync-dev libdb4.8-dev

For RPM package based systems:

    $ sudo yum install corosynclib-devel db4-devel

If your distribution doesn't provide the corosync packages, or you prefer to compile from source:

    $ svn co http://svn.fedorahosted.org/svn/corosync/branches/flatiron
    $ cd flatiron
    $ ./autogen.sh
    $ ./configure
    $ sudo make install
    $ cd ..

see also: https://github.com/collie/sheepdog/wiki/Corosync-config


## Roadmap
1. Implementing ZooKeeper Proxy
1. Adding servers without reboot.
1. RHEL 5 support
1. Pluggable Storage

## Mailing list

Currently, Accord project uses under sheepdog ML.

- Mailing list

-- Subscribe: http://lists.wpkg.org/mailman/listinfo/sheepdog
-- Archive: http://lists.wpkg.org/pipermail/sheepdog/

- IRC

-- #sheepdog on freenode


## Project Members
* OZAWA Tsuyoshi <ozawa.tsuyoshi@lab.ntt.co.jp>
* MORITA Kazutaka <morita.kazutaka@lab.ntt.co.jp>