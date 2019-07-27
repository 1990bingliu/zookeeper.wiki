### 常用的操作命令

1. 查看节点内容`$ ls /`
```
[zk: localhost:2181(CONNECTED) 56] ls /
[zookeeper]
```
与linux文件目录系统类似 `/`为根节点

2. 创建一个新的znode `$ create /<new_node> '<data>'`
```
[zk: localhost:2181(CONNECTED) 58] create /username bing
Created /username
```
创建临时节点，加参数 `-e` 及 `$ create -e /<node> <data>` 
创建顺序节点，加参数 `-s` 顺序节点会在自动在节点名后增加一串递增的数字，常用于分布式锁

当客户端连接断开后，则自动删除

3. 获取节点数据 `$ get /<node_name>`
```
[zk: localhost:2181(CONNECTED) 59] get /username
bing
cZxid = 0x14
ctime = Sat Jul 27 17:36:12 CST 2019
mZxid = 0x14
mtime = Sat Jul 27 17:36:12 CST 2019
pZxid = 0x14
cversion = 0
dataVersion = 0
aclVersion = 0
ephemeralOwner = 0x0
dataLength = 4
numChildren = 0
```

4. 重新设置字符串 `$ set /username cat`
```
[zk: localhost:2181(CONNECTED) 60] set /username cat
cZxid = 0x14
ctime = Sat Jul 27 17:36:12 CST 2019
mZxid = 0x15
mtime = Sat Jul 27 17:38:14 CST 2019
pZxid = 0x14
cversion = 0
dataVersion = 1
aclVersion = 0
ephemeralOwner = 0x0
dataLength = 3
numChildren = 0

[zk: localhost:2181(CONNECTED) 61] get /username
cat
cZxid = 0x14
ctime = Sat Jul 27 17:36:12 CST 2019
mZxid = 0x15
mtime = Sat Jul 27 17:38:14 CST 2019
pZxid = 0x14
cversion = 0
dataVersion = 1
aclVersion = 0
ephemeralOwner = 0x0
dataLength = 3
numChildren = 0
```

4. 删除某个znode `$ delete /<node_name>`
```
[zk: localhost:2181(CONNECTED) 64] delete /username
[zk: localhost:2181(CONNECTED) 65] ls /
[zookeeper]
```
delete只能删除没有子节点的数据，如需要递归删除则应使用 `rmr /<node>`