# 思源笔记同步Github

# Gitee 仓库上传 & 使用完整操作笔记

## 环境说明

- 本地文件目录：`E:\FILE\Si_Yuan_File`
- 远程仓库地址：`https://gitee.com/AnotherBloodc/si-yuan.git`
- 工具：Git Bash（已安装 Git）
- 最终统一分支：`main`

---

## 一、首次上传完整步骤（本次实操流程）

### 1. 进入目标目录

打开文件夹 `E:\FILE\Si_Yuan_File`​，空白处右键 → **Git Bash Here**，打开命令行

### 2. 基础账号配置（整台电脑仅需执行一次）

运行

```
git config --global user.name "你的Gitee用户名"
git config --global user.email "你的Gitee绑定邮箱"
```

### 3. 清理旧远程关联（解决 `remote origin already exists`）

目录已初始化过 Git 仓库，无需重复 `git init`，直接执行：

运行

```
# 删除原有远程关联
git remote rm origin
# 重新关联Gitee远程仓库
git remote add origin https://gitee.com/AnotherBloodc/si-yuan.git
```

### 4. 提交本地文件

> 注意：`add`​ 和 `.`​ 之间**必须有空格**

运行

```
# 将目录内所有文件加入暂存区
git add .
# 提交到本地仓库，引号内为备注，可自定义
git commit -m "上传思源笔记文件"
```

### 5. 本地分支重命名（master → main）

运行

```
# 修改当前分支名为 main
git branch -m main
# 推送到远程仓库，并建立本地与远程分支关联
git push -u origin main
```

执行成功后，所有文件已上传至 Gitee `main` 分支。

---

## 二、日常文件更新 / 同步（后续常规操作）

当本地 `E:\FILE\Si_Yuan_File`​ 内文件**新增、修改、删除**后，按以下步骤同步到 Gitee：

1. 进入 `E:\FILE\Si_Yuan_File`，右键打开 Git Bash；
2. 依次执行以下 3 条命令：

运行

```
# 1. 捕获所有文件变动
git add .
# 2. 本地提交，填写本次更新说明
git commit -m "本次更新内容描述"
# 3. 同步到远程Gitee仓库
git push
```

---

## 三、常用辅助命令 & 问题排查

### 1. 查看当前分支

`git branch`

### 2. 查看远程仓库关联信息

`git remote -v`

### 3. 拉取远程仓库最新文件（多设备协作时使用）

若在其他电脑修改了仓库文件，本地同步最新内容

清理本地缓存：`git stash`​  
获取云端项目：`git pull`

### 4. 常见报错修复

1. **​`remote origin already exists`​**

运行

```
git remote rm origin
git remote add origin 仓库地址
```

2. **​`git add.`​** ​ **命令报错**  
   修正格式：`git add .`​（中间加空格）  
   2. **提示** **​`working tree clean`​**

   代表本地无新改动，无需重复提交，直接执行 `git push` 即可。

---

## 四、最终状态总结

1. 本地仓库路径：`E:\FILE\Si_Yuan_File`
2. 远程仓库地址：`https://gitee.com/AnotherBloodc/si-yuan.git`
3. 统一分支：本地 / 远程均使用 `main`
4. 核心使用逻辑：本地改文件 → `add`​ → `commit`​ → `push` 同步云端。
