# PicGo

> 图床工具，可以通过HTTP链接访问图片和上传图片，需要用自己的图片仓库

# 安装

## 命令行客户端安装

<span data-type="text" style="font-size: 17px;">系统需要有</span>**Node.js**<span data-type="text" style="font-size: 17px;">和</span>**npm**<span data-type="text" style="font-size: 17px;">环境</span>

通过npm命令安装PicGo：`npm install picgo -g`

> npm install <包名>   *<条件>*
>
>  *-g*:全局安装
>
> 如果没有指定路径，默认安装位置：`C:\Users\{计算机用户名}\AppData\Roaming\picgo`
>
> AppData是一个隐藏目录，记得在查看中打开 **"隐藏的项目"**

安装完成后，可以通过命令行界面使用PicGo，但没有图形化界面，可通过官方网站安装**图形化界面客户端**

**命令行安装插件时，必须进入PicGo的安装路径中使用命令，插件安装后重启PicGo生效**

## 图形化界面客户端安装

访问PicGo的官方网站下载对应版本的安装包，若图形化客户端遇到无法安装插件等问题，可通过命令行进行操作

**如果没有安装命令行客户端，将只能通过图形化界面操控PicGo**

## 插件安装

安装Gitee插件：`npm install picgo-plugin-gitee`

## 使用

### 与Gitee组合(需要安装插件)

![](https://gitee.com/AnotherBloodc/typora/raw/master/IMG/20260205220450652.png)

owner：Gitee名字

repo：仓库名字

path：目录

token：私人令牌

message：分支名字
