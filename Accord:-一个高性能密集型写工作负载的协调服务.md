_2015年11月13日。popbjc在研究Sheepdog，所以也看到这个Accord。英文不好给自己翻译一下。_

_<http://www.osrg.net/accord/>_

#Accord: A high-performance coordination service for write-intensive workloads  
#_Accord: 一个高性能密集型写工作负载的协调服务_

##_Overview 概述_
Accord is a high-performance coordination service like Apache ZooKeeper that uses Corosync Cluster Engine as a total-order messaging infrastructure. It features:   
_Accord 是一个高性能协调服务就像 Apache ZooKeeper，使用 Corosync Cluster Engine 作为全顺序消息传递基础结构。特性如下：_

1. Accord is a distributed, transactional, and fully-replicated (No SPoF) Key-Value Store with strong consistency.   
_Accord 是一个分布式的、事务性的、全复制的（无单点故障）强一致性的键-值存储。_

2. Accord can be scale-out up to tens of nodes.  
_Accord 能够扩展到几十个节点。_

3. Accord servers can handle tens of thousands of clients.
_Accord 服务器能能够处理成千上万的客户端_

4. Any clients can issue I/O requests, and any servers can accept and process I/O requests.
_任意客户端能够发出 I/O 请求，并且任意服务器能够接收并处理 I/O 请求。_

5. The changes for a write request from a client can be notified to the other clients.
_来自客户端的一个写请求的修改能够通知到其他的客户端。_

6. Accord detects events of client's joining/leaving, and notifies joined/left client information to the other clients.
_Accord 发现客户端加入或离开事件，并通知已加入或离开的客户端信息到其他客户端。_

The difference between Accord and ZooKeeper is:  
Accord和ZooKeeper的不同之处：

1. Accord focuses on write-intensive workloads unlike ZooKeeper. ZooKeeper forwards all write requests to a master server. It can be bottleneck in write-intensive workloads. The below benchmark demonstrates that the write-operation throughput of Accord is much higher than one of ZooKeeper (up to 18 times better throughput at persistent mode, and up to 20 times better throughput at in-memory mode).  
_Accord 针对写密集型工作负载不同于 ZooKeeper。ZooKeeper 转发全部写请求到主服务器。这会造成写密集型工作负载的瓶颈。下面的基准测试结果论证了 Accord 写操作吞吐量比 ZooKeeper 高出很多（在持久模式下达到18倍的吞吐量）。_

2. More flexible transactions are supported. Not only write, del operations, cmp, copy, but also read operations are supported in transaction operations.  
_支持更灵活的事务处理。不仅仅只有写，删除操作，比较处理，复制，而且读操作支持事务处理。_
3. In-memory mode and persistent mode supported.  
_支持内存中和持久模式。_
4. Message size is unbounded, and partial update is supported.  
_消息尺寸无限，并且支持局部更新。_
You can use read/write/del/transaction APIs to build high-performance distributed systems. API Documents is available from here  
_你能够使用读、写、删除、事务处理 API 建立一个高性能分布式系统。API 文档通过这个链接<http://www.osrg.net/accord/api.txt>。_

##Performance 性能  
![](http://www.osrg.net/accord/images/accord_benchmark.png)

* Provision _准备_
    * Sends 8 bytes write requests from 16 threads by using asynchronous IO.  
      _使用异步 IO 从16个线程发送8字节写请求。_
    * You may think that this data size is too small, however typical data to preserve in coordination services is small. Assuming that an application is a distributed lock manager, for instance, each value-size paired to a key is 64 bit. This data characteristic is also documented in ZooKeeper project site.  
      _你可以认为这些数据尺寸他小，然而维持协调服务的典型的数据就是小的。假设一个应用是一个分布式的锁定管理员，实例上，每对值和键尺寸是 64bit。这个数据特征也记录在 ZooKeeper 项目网站_   <http://zookeeper.apache.org/doc/r3.2.1/zookeeperProgrammers.html#Data+Access。>  
* Result 结果  
    *This micro benchmark shows that Accord is up to 18 times better throughput at persistent mode, and up to 20 times better throughput at in-memory mode.  
    _这个微型的基础测试显示 Accord 在持久模式能够达到 18 倍的吞吐量，并且在内存模式达到20倍的吞吐量。_

## Design _设计_  
![](http://www.osrg.net/accord/images/accord_architecture.png)

* BerkeleyDB (Backend storage) _伯克利DB（后端存储）_
* Corosync (Total-order messaging infrastructure) _Corosync（全序列消息基础框架）_
* Accord (Server Daemon) _Accord（服务器守护进程）_
* Accord-client (a binary linked with libbdr) _Accord-client（一个就像 libdr 的二进制）_

## Use case _用例_  

Accord is specific to write-intensive workloads. So assumed applications are as follows:    
_Accord 是指定写密集型工作负载。所以假定用于如下应用：_  

* Distributed Lock Manager whose lock operations occur at a high frequency from thousands of clients.  
_分布式锁定管理器的锁定操作发生在一个高频率来自于数千个客户端_  
* Metadata management service for distributed storage, including Sheepdog, HDFS, etc...  
_元数据管理服务为分布式存储，包括：Sheepdog、HDFS等。_  
* Replicated Message Queue or logger (For instance, replicated RabbitMQ). and so on.  
_复制的消息队列或日志（用于实例、复制的 RabbitMQ消息队列）。等等。_  

## Installation _安装_  

### Dependencies _依赖_  

* Requirements _需求_  
    * One or more x86-64 machines. _一个或以上 x86-64 机器。_  
    * Linux kernel 2.6.27 or later _Linux 内核 2.6.27 或以后_  
    * glibc 2.9 or laterg _libc 2.9 或以后_  
    * The corosync and corosync lib package. _corosync 与 corosync lib 软件包。_  
    * The BerkeleyDB lib package. _BerkeleyDB lib 软件包。_  
* Compile-time dependencies _编译时依赖_  
    * GNU Autotools  
    * pkg-config  
    * corosync devel package  
    * git (when compiling from source repo)_（当编译来自源代码资源库）_  
    * svn (when compiling from source repo)_（当编译来自源代码资源库）_  
    * nss devel packages (when compiling corosync from source)_（当编译来自源代码资源库）_  
    * groff packages (when compiling corosync from source)_（当编译来自源代码资源库） _ 
* accord dependencies _Accord 依赖 _ 
    * BerkeleyDB (libdb) 4.8 or later  
* Test-time dependencies (For running make check) _测试时依赖（为了运行 make check）_
    * libglib2.0-dev For debian package based systems: _基于Debian包管理系统 _ 
`$ sudo aptitude install corosync libcorosync-dev libdb4.8-dev`  
    * For RPM package based systems:_ 基于RPM包管理系统 _ 
`$ sudo yum install corosynclib-devel db4-devel`  
If your distribution doesn't provide the corosync packages, or you prefer to compile from source:  
_如果你使用的发行版里不提供 corosync 软件包，或者你希望编译源代码。_  
`$ svn co http://svn.fedorahosted.org/svn/corosync/branches/flatiron`  
`$ cd flatiron`  
`$ ./autogen.sh`  
`$ ./configure`  
`$ sudo make install`  
`$ cd ..`  

see also: <https://github.com/collie/sheepdog/wiki/Corosync-config>

NOTE: If you run the sheepdog cluster in the same network segment, please specify another "mcastport" parameter which sheepdog uses.  
_注意：如果你运行 Sheepdog 群集在同一个网段，请指定另一个的“多播端口（mcastport）”属性给哪一个 Sheepdob使用。
Download and build Accord 下载并建造 Accord_

`$ git clone git://github.com/collie/accord.git`  
`$ cd accord`  
`$ make`  

### Usage _用法_  

* Show help _帮助_  
`$ conductor/conductor --help `  
* Run conductor server at the foreground and persistent mode.  
_运行指挥服务器在前台并采用持久模式 _ 
`$ conductor/conductor -f /tmp/path/to/backenddb`  
* Run accord server (named conductor) at the foreground and in-memory mode.  
_运行 Accord 服务器 （名叫 conductor）在前台并采用内存模式。_  
`$ conductor/conductor -f -m`  
* Run accord clients _运行 Accord 客户端  _  
    * $ACCORD_HOME/tests directory contain benchmark and test code.  
$ACCORD_HOME/tests _目录包括基准测试和测试代码。_    
    * Running benchmark, _运行基准测试_  
`$ test/acrdbench [hostname] [nr_threads] [nr_requests] [msgsize]  `
`$ test/acrdbench localhost 8 100000 8`

    * Running test _运行测试_  
        * For debian package based systems: _基于Debian包管理系统_  
`$ aptitude install libglib2.0-dev`  
        * For RPM package based systems: _基于RPM包管理系统_  
`$ yum install glib2-devel`  
        * Run test: _运行测试_  
`$ accord/accord`  
`$ make check`  

## API Document APT 文档

* API Document is here   
_API 文档在这里：http://www.osrg.net/accord/api.txt_
* $ACCORD_HOME/test are very useful to understand how to use Accord APIs.  
_$ACCORD_HOME/test 对理解如何使用 Accord API 非常有用_

## TODO Lists 任务列表

* Support RHEL5. 支持 RHEL5  
    * Supporting ZooKeeper compatilibity.  
_支持 ZooKeeper 兼容  _
    * Adding servers without reboot.  
_添加服务器不用重启。_
    * Re-writing KVS store for Accord. BDB seems to be bottle neck at not only disk-sync mode, but also in-memory mode.  
_为 Accord 重写 KVS 存储。BDB瓶颈好像不只在磁盘同步模式，也存在内存模式。_
    * Pluggable Storage.   
_可插入存储_  
    * Improving write performance by creating new cpg groups.  
_改善写性能通过创建新的 cpg 组。_  
    * Adding language bindings (python, java, Erlang, etc...)  
_添加语言绑定（python、java、Erlang，等等）_  
    * Reducing notification latency.  
_减轻通知延迟_  
    * Read-only node (Observer in ZooKeeper) support.  
_只读节点（Observer 在 ZooKeeper）支持。_  
    * More benchmark.  
_更多性能测试。_

## Source code _源代码_

Source code of Accord is available from github.  

_Accord 源代码访问：https://github.com/collie/accord  _

## Disclaimer _免责声明 _   

This software is experimental and developing software. Therefore, this software is provided without support and without any obligation on the part of NTT Laboratories to assist in its use, correction, modification or enhancement. There is no guarantee that this software will be included in future software releases, and it probably will not be included. THIS SOFTWARE IS PROVIDED "AS IS" WITH NO WARRANTIES OF ANY KIND INCLUDING THE WARRANTIES OF DESIGN, MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE, OR ARISING FROM A COURSE OF DEALING, USAGE OR TRADE PRACTICE.  

## Project Members _项目成员_    

OZAWA Tsuyoshi <ozawa.tsuyoshi@lab.ntt.co.jp>  

MORITA Kazutaka <morita.kazutaka@lab.ntt.co.jp>  