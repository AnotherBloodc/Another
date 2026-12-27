# 安装MySql

拉取mysql镜像

`docker pull mysql`​  
#等价于  
​`docker pull mysql:latest`

> `latest`​ 标签通常指向 MySQL 最新的**稳定版主版本**

安装mysql容器

```docker
docker run -d --name mysql -p 3306:3306 -v D:\This\Docker\MySQL\conf:/etc/mysql/conf.d -v D:\This\Docker\MySQL\data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=123456 -e MYSQL_CHARACTER_SET_SERVER=utf8mb4 -e MYSQL_COLLATION_SERVER=utf8mb4_unicode_ci --restart unless-stopped mysql:8.0
```

进入mysql

`docker exec -it mysql bash`

查看镜像版本

`docker images | findstr mysql`
