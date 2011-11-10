# Welcome to Accord Wiki!
- NOTE : This page is under construction.
- Currently, the infomarion for accord is available from : http://www.osrg.net/accord

## Getting Started

* Requirements
 * One or more x86-64 machines.
 * Linux kernel 2.6.27 or later
 * glibc 2.9 or later
 * The corosync and corosync lib package.
 * The BerkeleyDB lib package.

* Compile-time dependencies
 * GNU Autotools
 * pkg-config
 * corosync devel package
 * git (when compiling from source repo)
 * svn (when compiling from source repo)
 * nss devel packages (when compiling corosync from source)
 * groff packages (when compiling corosync from source)

* accord dependencies
 * BerkeleyDB (libdb) 4.8 or later

* Test-time dependencies (For running make check)
 * libglib2.0-dev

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

## Project Members
* OZAWA Tsuyoshi <ozawa.tsuyoshi@lab.ntt.co.jp>
* MORITA Kazutaka <morita.kazutaka@lab.ntt.co.jp>