# 简介

RedisInsight：监控Redis

使用基于浏览器的管理界面检查Redis数据、监控健康状况并执行运行时服务器配置，以进行Redis部署。

RedisInsight提供以下功能：

* 易于使用基于浏览器的界面来搜索键、查看和编辑数据
* 唯一支持Redis集群的GUI工具
* 支持基于SSL/TLS的连接
* 运行内存分析

# 安装下载

https://redis.com/redis-enterprise/redis-insight/#insight-form

填写表单，就可以下载二进制可执行文件。Linux，Windows，Mac OS都支持



```shell
# 对于Linux，可能要在~/.bashrc设置如下环境变量：
# 监听地址，端口，家目录，日志路径
# 家目录：默认情况下，将应用程序数据（例如本地数据库、日志文件和快照文件）存储在机器主目录中的~/.redisinsight和Docker容器的/db目录中。
export RIHOST=0.0.0.0
export RIPORT=8001
export RIHOMEDIR=8001
export RILOGDIR=8001


chmod a+x /usr/local/src/redisinsight-linux64-1.10.1
# 后台启动进程
nohup redisinsight-linux64-1.4.0 &

# 启动之后，浏览器访问http://192.168.86.100:8001/，勾选后点击CONFIRM。进入RedisInsight，添加要监控的redis集群
```








