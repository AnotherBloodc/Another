# 安装Git

1.首先安装Git镜像

`docker pull alpine/git`

2.创建Git容器，执行时把全部命令放在一行，避免docker无法识别换行

docker run -d --name git-server -p 22:22 -v /data/git:/git alpine/git

`docker run -d --name git -p 2222:22 -v D:/ThisAnother/Docker/Git:/git alpine/git`

`docker run -d --name git-server -p 2222:22 -v D:\ThisAnother\Docker\Git:/git --restart unless-stopped --entrypoint sh alpine/git -c "apk add --no-cache openssh-server && adduser -D -H -s /bin/sh git && ssh-keygen -A && chmod 700 /git/.ssh && chmod 600 /git/.ssh/authorized_keys && chown -R git:git /git && echo 'PermitRootLogin no' >> /etc/ssh/sshd_config && echo 'PasswordAuthentication no' >> /etc/ssh/sshd_config && echo 'AuthorizedKeysFile /git/.ssh/authorized_keys' >> /etc/ssh/sshd_config && /usr/sbin/sshd -D"`  

> docker run：创建容器  
> -d：指定后台运行，不占用当前窗口  
> --name [ **值** ]：指定这个容器的名字  
> -p：端口映射，将主机 2222 端口映射到容器 22 端口（SSH 默认端口），后续 SSH 连接用`ssh -p 2222 git@localhost`​  
> -v [ **D:\ThisAnother\Docker\Git** ] : [  **/git** ]：将左侧本地目录与右侧容器内同步用  **:**  分割，对/git的操作会同步到本地，数据持久化  
> --restart unless-stopped：除非手动`docker stop`​，否则 Docker 重启 / 主机重启后，容器自动启动，保证 Git 服务器长期运行  
> --entrypoint sh：`alpine/git`​镜像默认`ENTRYPOINT`​是`git`​，直接加后续命令会被解析为git的命令，改为`sh`后续命令会被 shell 解析  
> alpine/git：指定要使用的 Docker 镜像（轻量级 Alpine 系统 + Git）

> 备注  
> 容器初始化脚本是 “链式操作”，前面的步骤是后面步骤的基础，必须保证前一步成功才能继续，否则容器配置会出错  
> 为了确保前面的命令执行成功后执行后面的命令，可以在每一条命令后加上  **&&**   
> -c " [ shell脚本 ] "：表示执行后续引号内的 shell 脚本，所有命令用`&&`连接（前一个执行成功才会执行后一个）。

|分段|详细解释|
| ------| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|`apk add --no-cache openssh-server`|Alpine 系统的包管理器命令：<br />`apk add`：安装软件；<br />`--no-cache`：不缓存安装包，减小容器体积；<br />`openssh-server`：SSH 服务器核心包，必须安装才能启动 SSH 服务。|
|`adduser -D -H -s /bin/sh git`|创建 git 系统用户：<br />`-D`：不设置密码（SSH 用公钥认证，无需密码）；<br />`-H`：不创建用户主目录（避免冗余）；<br />`-s /bin/sh`：设置 git 用户的默认 shell（SSH 登录需要）；<br />`git`：要创建的用户名（SSH 服务默认用 git 用户访问 Git 仓库）。|
|`ssh-keygen -A`|生成 SSH 服务的主机密钥：<br />SSH 服务启动时必须有主机密钥，否则会报错；<br />`-A`：自动生成所有常用算法的主机密钥（RSA/ECDSA 等）。|
|`chmod 700 /git/.ssh`|设置`.ssh`目录权限为 700（rwx------）：<br />SSH 服务要求私钥 / 公钥目录必须是 700（只有所有者可读写执行），否则拒绝认证。|
|`chmod 600 /git/.ssh/authorized_keys`|设置公钥文件权限为 600（rw-------）：<br />比 700 更严格，只有所有者可读写，这是 SSH 认证的强制要求（权限宽松会直接报错）。|
|`chown -R git:git /git`|递归修改`/git`目录的所有者和所属组为 git 用户：<br />`-R`：处理目录下所有子文件 / 目录；<br />`git:git`：前者是用户名，后者是用户组；<br />作用：保证 git 用户能读写 Git 仓库和 SSH 密钥文件。|
|`echo 'PermitRootLogin no' >> /etc/ssh/sshd_config`|修改 SSH 配置文件：<br />`>>`：追加内容到文件末尾（不覆盖原有配置）；<br />`PermitRootLogin no`：禁止 root 用户通过 SSH 登录（安全加固）。|
|`echo 'PasswordAuthentication no' >> /etc/ssh/sshd_config`|禁用密码认证：只允许通过 SSH 公钥登录，避免密码暴力破解，是 Git 服务器的标准安全配置。|
|`echo 'AuthorizedKeysFile/git/.ssh/authorized_keys' >> /etc/ssh/sshd_config`|指定公钥文件路径：告诉 SSH 服务，git 用户登录时，去`/git/.ssh/authorized_keys`​找允许登录的公钥（默认路径是`/home/git/.ssh/authorized_keys`​，我们挂载了`/git`，所以需要改）。|
|`/usr/sbin/sshd -D`|启动 SSH 守护进程：<br />`/usr/sbin/sshd`：SSH 服务的主程序；<br />`-D`：前台运行（Docker 容器必须有一个前台进程，否则会立即退出）；<br />作用：保持容器一直运行，提供 SSH 服务。<br />|

3.容器内配置 SSH 密钥（用于 Gitee/GitHub 等远程仓库认证）

进入容器：`docker exec -it git-server sh`

生成SSH密钥对（一路回车，不设置密码）：`ssh-keygen -t rsa -b 4096 -C "another3371@163.com"`

查看并复制公钥（完整复制从ssh-rsa开头到邮箱结尾的内容）：`cat /root/.ssh/id_rsa.pub`

验证与Gitee的SSH连接，输入命令后选择yes确认指纹：`ssh -T git@gitee.com`

退出容器：`exit`

4.创建 Git 封装脚本（docker-git.bat）

在本地任意目录（如 D:\DockerGit）新建docker-git.bat，内容如下  
​`@echo off
docker exec -i git-server git %*`

> 作用：封装 Docker 调用 Git 的命令，让 IDEA 识别为 “Git 可执行文件”；%*表示传递 IDEA 的所有 Git 参数（如 add、commit、push）。

然后可以在idea中将此文件选中为git执行文件，显示 Git 版本号即配置成功。
