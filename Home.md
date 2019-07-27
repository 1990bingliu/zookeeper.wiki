## zookeeper简介
zookeeper，它是一个分布式服务框架，是Apache Hadoop 的一个子项目，它主要是用来解决分布式应用中经常遇到的一些数据管理问题，如：统一命名服务、状态同步服务、集群管理、分布式应用配置项的管理等。

上面的解释有点抽象，简单来说zookeeper=文件系统+监听通知机制。

zookeeper是java开发的，开源项目

## zookeeper几种节点
```
ZooKeeper节点的类型分为以下几类：

    1. 持久节点：节点创建后就一直存在，直到有删除操作来主动删除该节点

    2. 临时节点：临时节点的生命周期和创建该节点的客户端会话绑定，即如果客户端会话失效（客户端宕机或下线），这个节点自动删除 

    3. 时序节点：创建节点是可以设置这个属性，ZooKeeper会自动为给定的节点加上一个数字后缀，作为新的节点名。数字后缀的范围是整型的最大值

     4. 临时性时序节点：同时具备临时节点与时序节点的特性，主要用于分布式锁的实现
```

## 安装zookeeper

1. 安装java 环境，检查一下 `java -version`

2. 官方下载并解压
```
wget http://mirror.bit.edu.cn/apache/zookeeper/zookeeper-3.4.14/zookeeper-3.4.14.tar.gz
tar -zxvf zookeeper-3.4.14.tar.gz
cd zookeeper-3.4.14
```

3. 配置zoo.cfg
```
cp conf/zoo_sample.cfg conf/zoo.cfg
gedit conf/zoo.cfg
```
配置信息
```
tickTime 单位为微秒，用于session注册和客户端和ZooKeeper服务的心跳周期。session超时时长最小为 tickTime的两倍
dataDir ZooKeeper的状态存储位置，看名字就知道书数据目录。在你的系统中检查这个目录是否存在，如果不存在手动创建，并且给予可写权限。
clientPort 客户端连接的端口。不同的服务器可以设置不同的监听端口，默认是2181
```

4. 启动zookeeper
```
$ bin/zkServer.sh start
```

5. 检测是否成功启动，用zookeeper客户端连接服务端
```
$ bin/zkCli.sh
```

