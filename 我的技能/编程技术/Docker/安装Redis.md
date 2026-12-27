# 安装Redis

启动Docker

安装Redis镜像：`docker pull redis:latest`

安装Redis服务：

```docker
docker run --name Redis -p 6379:6379 -v D:/This/Docker/Redis/redis.conf:/etc/redis/redis_6379.conf -v D:/This/Docker/Redis/Data:/data/ -d redis:latest redis-server /etc/redis/redis_6379.conf
#--name:在Docker中指定此容器的名字
#-p:在Docker中指定此容器端口
#-v:将自己电脑中Redis的配置文件目录映射进Docker的容器目录中,以 [盘:/本机文件目录]:[Docker容器目录] 格式进行映,要去掉 [] 括号
#-d:用Docker容器在本机目录中映射的Redis的配置文件进行启动
```

> 以上命令不能换行

‍
