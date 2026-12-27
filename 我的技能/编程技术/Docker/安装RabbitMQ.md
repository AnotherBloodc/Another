# 安装RabbitMQ

#### 拉取docker镜像

`docker pull rabbitmq:management`

#### 安装RabbitMQ容器

```docker
docker run -id --name rabbitmq -v D:\This\Docker\RabbitMQ:/var/lib/rabbitmq -p 15672:15672 -p 5672:5672 -e RABBITMQ_DEFAULT_USER=admin -e RABBITMQ_DEFAULT_PASS=admin rabbitmq:management
```

在这条命令中，我们做了以下配置

- -id：以交互模式启动容器并在后台运行。
- --name=rabbitmq：为容器指定一个名称。
- -v /usr/local/docker/rabbitmq:/var/lib/rabbitmq：将主机目录 (可指定位置 D:/...)  挂载到容器内的 /var/lib/rabbitmq，用于持久化数据。
- -p 15672:15672：映射 RabbitMQ 管理页面端口。
- -p 5672:5672：映射 RabbitMQ 消息接收端口。
- -e RABBITMQ_DEFAULT_USER=admin：设置默认用户名。
- -e RABBITMQ_DEFAULT_PASS=admin：设置默认密码。
