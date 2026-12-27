# 安装Nodejs

### 安装镜像：`docker pull node:24-alpine`

创建本地目录，代码+数据，确保路径存在

`mkdir -Force D:\ThisAnother\Docker\Node\Data`

### 创建容器

```docker
docker run -d --name node -p 5173:5173 -v D:/ThisAnother/Docker/Node/Code:/code -v D:/ThisAnother/Docker/Node/Data:/data --restart unless-stopped node:24 sh -c "tail -f /dev/null" sh -c "chown -R node:node /projects && tail -f /dev/null"
```

|参数|作用（和 Redis/MySQL 对比）|
| ----------| -------------------------------------------------------------------------|
|`--name [容器名字]`|给容器命名（对应 Redis 的`--name Redis`​、Git 的`--name git-server`），方便后续操作|
|`-p [本地端口]`​: `[容器端口]`|端口映射（对应 Redis 的`-p 6379:6379`），本地 3000 端口访问容器内 Node 服务|
|`-v [本地代码目录]:[容器目录]`|代码目录挂载 ，本地写的代码同步到容器|
|`-v [本地数据目录]:[容器目录]`|数据目录挂载（可选），存放 Node 项目的日志 / 缓存等，避免数据丢失|
|`--restart unless-stopped`|自启策略（和 Redis/Git 一致），Docker / 主机重启后容器自动启动|
|`node:[镜像名字]`|指定镜像（对应 Redis 的`redis:latest`）|
|`sh -c "tail -f /dev/null"`|核心！让容器前台运行（对应 Redis 的`redis-server`前台启动），避免容器启动后立刻退出|

### 查看容器状态（显示Up即为正常运行）

`docker ps | findstr node-server`

### 进入容器，验证Node/NPM环境（和本地装Node无区别）

`docker exec -it node sh`

### 容器内执行（验证环境）

`node -v  # 输出Node版本（如v20.11.1）`​  
​`npm -v   # 输出NPM版本（如10.2.4）`​  
​`exit     # 退出容器`

### 初始化Node项目（本地会同步生成package.json）

`npm init -y`

### 封装脚本，本地终端直接调用

在`D:\ThisAnother\Docker\Node`​目录新建`node.bat` 文件，内容

```docker
@echo off
docker run --rm -v "%cd%":/app -w /app -p 8081:8081 node:24 npm %*
```

在`D:\ThisAnother\Docker\Node`​目录新建`npm.bat` 文件，内容

```docker
docker run --rm -v "%cd%":/app -w /app node:24 npm %*
```

验证是否成功：`node.bat -v`​ 或者 `npm.bat -v`

将Node目录加载进环境变量即可像本地Node环境一样运行

‍
