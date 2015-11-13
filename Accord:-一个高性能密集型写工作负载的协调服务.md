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
Accord 针对写密集型工作负载不同于 ZooKeeper。ZooKeeper 转发全部写请求到主服务器。这会造成写密集型工作负载的瓶颈。下面的基准测试结果论证了 Accord 写操作吞吐量比 ZooKeeper 高出很多（在持久模式下达到18倍的吞吐量）。

2. More flexible transactions are supported. Not only write, del operations, cmp, copy, but also read operations are supported in transaction operations.  
支持更灵活的事务处理。不仅仅只有写，删除操作，比较处理，复制，而且读操作支持事务处理。
3. In-memory mode and persistent mode supported.  
支持内存中和持久模式。
4. Message size is unbounded, and partial update is supported.  
消息尺寸无限，并且支持局部更新。
You can use read/write/del/transaction APIs to build high-performance distributed systems. API Documents is available from here  
你能够使用读、写、删除、事务处理 API 建立一个高性能分布式系统。API 文档通过这个链接<http://www.osrg.net/accord/api.txt>。

##Performance 性能  
![](http://www.osrg.net/accord/images/accord_benchmark.png)

* Provision 准备
    * Sends 8 bytes write requests from 16 threads by using asynchronous IO.  
使用异步 IO 从16个线程发送8字节写请求。
    * You may think that this data size is too small, however typical data to preserve in coordination services is small. Assuming that an application is a distributed lock manager, for instance, each value-size paired to a key is 64 bit. This data characteristic is also documented in ZooKeeper project site.  
你可以认为这些数据尺寸他小，然而维持协调服务的典型的数据就是小的。假设一个应用是一个分布式的锁定管理员，实例上，每对值和键尺寸是 64bit。这个数据特征也记录在 ZooKeeper 项目网站   http://zookeeper.apache.org/doc/r3.2.1/zookeeperProgrammers.html#Data+Access。
* Result 结果
    *This micro benchmark shows that Accord is up to 18 times better throughput at persistent mode, and up to 20 times better throughput at in-memory mode.  
这个微型的基础测试显示 Accord 在持久模式能够达到 18 倍的吞吐量，并且在内存模式达到20倍的吞吐量。

## Design 设计
![](http://www.osrg.net/accord/images/accord_architecture.png)

* BerkeleyDB (Backend storage) 伯克利DB（后端存储）
* Corosync (Total-order messaging infrastructure) Corosync（券序列消息基础框架）
* Accord (Server Daemon) Accord（服务器守护进程）
* Accord-client (a binary linked with libbdr) Accord-client（一个就像 libdr 的二进制）

## Use case 用例

Accord is specific to write-intensive workloads. So assumed applications are as follows:    
Accord 是指定写密集型工作负载。所以假定用于如下应用：

* Distributed Lock Manager whose lock operations occur at a high frequency from thousands of clients.  
分布式锁定管理器的锁定操作发生在一个高频率来自于数千个客户端
* Metadata management service for distributed storage, including Sheepdog, HDFS, etc...  
元数据管理服务为分布式存储，包括：Sheepdog、HDFS等。
* Replicated Message Queue or logger (For instance, replicated RabbitMQ). and so on.  
复制的消息队列或日志（用于实例、复制的 RabbitMQ消息队列）。等等。

## Installation 安装

### Dependencies 依赖

* Requirements 需求
    * One or more x86-64 machines.一个或以上 x86-64 机器。
    * Linux kernel 2.6.27 or later Linux 内核 2.6.27 或以后
    * glibc 2.9 or laterg libc 2.9 或以后
    * The corosync and corosync lib package.corosync 与 corosync lib 软件包。
    * The BerkeleyDB lib package.BerkeleyDB lib 软件包。
* Compile-time dependencies 编译时依赖
    * GNU Autotools
    * pkg-config
    * corosync devel package
    * git (when compiling from source repo)（当编译来自源代码资源库）
    * svn (when compiling from source repo)（当编译来自源代码资源库）
    * nss devel packages (when compiling corosync from source)（当编译来自源代码资源库）
    * groff packages (when compiling corosync from source)（当编译来自源代码资源库）
* accord dependencies Accord 依赖
    * BerkeleyDB (libdb) 4.8 or later 
* Test-time dependencies (For running make check) 测试时依赖（为了运行 make check）
    * libglib2.0-dev For debian package based systems: 基于Debian包管理系统  
`$ sudo aptitude install corosync libcorosync-dev libdb4.8-dev`  
    * For RPM package based systems: 基于RPM包管理系统  
`$ sudo yum install corosynclib-devel db4-devel`  
If your distribution doesn't provide the corosync packages, or you prefer to compile from source:  
如果你使用的发行版里不提供 corosync 软件包，或者你希望编译源代码。  
`$ svn co http://svn.fedorahosted.org/svn/corosync/branches/flatiron`  
`$ cd flatiron`  
`$ ./autogen.sh`  
`$ ./configure`  
`$ sudo make install`  
`$ cd ..`  

see also: <https://github.com/collie/sheepdog/wiki/Corosync-config>

NOTE: If you run the sheepdog cluster in the same network segment, please specify another "mcastport" parameter which sheepdog uses.  
注意：如果你运行 Sheepdog 群集在同一个网段，请指定另一个的“多播端口（mcastport）”属性给哪一个 Sheepdob使用。
Download and build Accord 下载并建造 Accord

`$ git clone git://github.com/collie/accord.git`  
`$ cd accord`  
`$ make`  

### Usage 用法

* Show help 帮助  
`$ conductor/conductor --help `  
* Run conductor server at the foreground and persistent mode.  
运行指挥服务器在前台并采用持久模式  
`$ conductor/conductor -f /tmp/path/to/backenddb`  
* Run accord server (named conductor) at the foreground and in-memory mode.  
运行 Accord 服务器 （名叫 conductor）在前台并采用内存模式。  
`$ conductor/conductor -f -m`  
* Run accord clients 运行 Accord 客户端  
    * $ACCORD_HOME/tests directory contain benchmark and test code.  
$ACCORD_HOME/tests 目录包括基准测试和测试代码。  
    * Running benchmark, 运行基准测试  
`$ test/acrdbench [hostname] [nr_threads] [nr_requests] [msgsize]  `
`$ test/acrdbench localhost 8 100000 8`

    * Running test 运行测试  
        * For debian package based systems: 基于Debian包管理系统  
`$ aptitude install libglib2.0-dev`  
        * For RPM package based systems: 基于RPM包管理系统  
`$ yum install glib2-devel`  
        * Run test: 运行测试  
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
支持 ZooKeeper 兼容  
    * Adding servers without reboot.  
添加服务器不用重启。
    * Re-writing KVS store for Accord. BDB seems to be bottle neck at not only disk-sync mode, but also in-memory mode.  
为 Accord 重写 KVS 存储。BDB瓶颈好像不只在磁盘同步模式，也存在内存模式。
    * Pluggable Storage.   
可插入存储
    * Improving write performance by creating new cpg groups.  
改善写性能通过创建新的 cpg 组。
    * Adding language bindings (python, java, Erlang, etc...)  
添加语言绑定（python、java、Erlang，等等）
    * Reducing notification latency.  
减轻通知延迟
    * Read-only node (Observer in ZooKeeper) support.  
只读节点（Observer 在 ZooKeeper）支持。
    * More benchmark.  
更多性能测试。

## Source code 源代码

Source code of Accord is available from github.

Accord 源代码访问：https://github.com/collie/accord

## Disclaimer 免责声明

This software is experimental and developing software. Therefore, this software is provided without support and without any obligation on the part of NTT Laboratories to assist in its use, correction, modification or enhancement. There is no guarantee that this software will be included in future software releases, and it probably will not be included. THIS SOFTWARE IS PROVIDED "AS IS" WITH NO WARRANTIES OF ANY KIND INCLUDING THE WARRANTIES OF DESIGN, MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE, OR ARISING FROM A COURSE OF DEALING, USAGE OR TRADE PRACTICE.

## Project Members 项目成员

OZAWA Tsuyoshi <ozawa.tsuyoshi@lab.ntt.co.jp>

MORITA Kazutaka <morita.kazutaka@lab.ntt.co.jp>