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


