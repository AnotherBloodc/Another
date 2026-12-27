# NodeJS

# 安装目录修改

> 目录不能出现中文，权限不足可使用管理员打开cmd运行

#### 修改全局包安装目录（npm install -g 安装的包）

`npm config set prefix "D:\This\NodeJS\node_global"`

#### 修改 npm 缓存目录（下载临时缓存）

`npm config set cache "D:\This\NodeJS\node_cache"`

#### 新增用户变量 Path

`D:\This\NodeJS\node_global`

#### 验证配置是否生效

`npm config get prefix`

`npm config get cache`

#### 恢复默认路径

`npm config delete prefix`

`npm config delete cache`

# NPM

#### 查询

查看版本

 `npm list`​ or  `npm list <包名>`

查看本地项目包 *(需要切换至需要查询的项目的路径)*

`npm ls`

查看全局包 *(可在任意路径查询)*

`npm ls -g`

查询单个包详细信息 *(版本、依赖、发布时间等)*

`npm view <包名>`

#### 修改

切换淘宝镜像

> 淘宝镜像：`http://registry.npmmirror.com`

`npm config set <源路径>`

#### 删除

卸载包或者依赖

`npm uninstall `​ *​`<条件>`​* ​` <包名>`

‍

‍

#
