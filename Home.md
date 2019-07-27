## zook简介
zookeeper，它是一个分布式服务框架，是Apache Hadoop 的一个子项目，它主要是用来解决分布式应用中经常遇到的一些数据管理问题，如：统一命名服务、状态同步服务、集群管理、分布式应用配置项的管理等。

上面的解释有点抽象，简单来说zookeeper=文件系统+监听通知机制。

zookeeper是java开发的，开源项目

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


