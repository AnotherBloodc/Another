# 安装WSL2,Ubuntu20.04

只支持Win10 Win11

## 第一部分：安装 WSL2

### 方法一

#### 1.PowerShell 命令行快速安装 WSL2

> 在 PowerShell（管理员模式）中运行

```powershell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```

#### 2.启用虚拟机平台功能

> WSL2 依赖 Windows 虚拟机功能,需要额外启用

```powershell
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

#### 3.将 WSL 默认版本设置为 WSL2（视情况而定）

> - **Windows 11** 默认已安装 WSL2，不需要执行该命令。
> - **Windows 10 用户** 需要执行此命令，否则默认使用 WSL1。

```powershell
wsl --set-default-version 2
```

### 方法二

按下 **​`Win + R`​**​ 组合键，输入以下命令，然后点击 **确定** 或直接按 **​`Enter`​**。​​

```bash
appwiz.cpl
```

![](https://raw.giteeusercontent.com/AnotherBloodc/PicGOs/raw/master/IMG/20261117005417125.png)

进入 **程序和功能** 界面，点击 **启用或关闭 Windows 功能**

- 找到并勾选以下两项，然后点击 ​**确定**​，系统将开始应用更改。随后会弹出提示要求重启计算机，点击 **立即重新启动(N)**  以完成设置。：
  - **适用于 Linux 的 Windows 子系统**
  - **虚拟机平台 / Windows 虚拟机监控程序平台**

![](https://raw.giteeusercontent.com/AnotherBloodc/PicGOs/raw/master/IMG/20261117005446985.png)

> - 如果你使用的是 Windows 11，还需要勾选：
>   - **Windows Hypervisor Platform**（有些系统可能没有）
>   - **Hyper-V**（如果你的 Windows 版本支持）

![](https://raw.giteeusercontent.com/AnotherBloodc/PicGOs/raw/master/IMG/20261117005541377.png)

#### 将 WSL 默认版本设置为 WSL2（视情况而定）

```powershell
wsl --set-default-version 2
```

> - **Windows 11** 默认已安装 WSL2，不需要执行该命令。
> - **Windows 10 用户** 需要执行此命令，否则默认使用 WSL1。

‍

## 第二部分：WSL2 安装 Ubuntu-20.04 至 D盘

> `D盘`​ 创建 **WSL** 文件夹，并在该文件夹下创建 **Ubuntu-20.04** 文件夹。

#### 1.**下载并导出 Ubuntu-20.04**

1. 首先，查看可用的 WSL 发行版：
   ```powershell
   wsl --list --online
   ```

![image](https://gitee.com/AnotherBloodc/typora/raw/master/IMG/20260205220315921.png)

2. 安装 **Ubuntu-20.04** ：

```powershell
wsl --install -d Ubuntu-20.04
```

![](https://raw.giteeusercontent.com/AnotherBloodc/PicGOs/raw/master/IMG/20261117005618903.png)

3. 安装完毕后会要求你创建一个新用户，按照提示输入用户名和密码即可，然后按 `Ctrl + D` 退出即可。

4. 从系统内导出 **Ubuntu-20.04** 为 `.tar` 文件
   ```powershell
   wsl --export Ubuntu-20.04 D:\WSL\Ubuntu-20.04\Ubuntu-20.04.tar
   ```
5. 从系统内取消注册原有的 Ubuntu-20.04，如果你已经安装了 Ubuntu-20.04（默认在 `C` 盘），可以将其从 WSL 注销：
   ```powershell
   wsl --unregister Ubuntu-20.04
   ```

6. 将刚刚从系统内导出的 Ubuntu-20.04 导入到 D 盘 完成 C盘到D盘的转移
   > 运行以下命令，将 Ubuntu-20.04 重新导入到 D:\WSL\Ubuntu-20.04：
   >

   ```powershell
   wsl --import Ubuntu-20.04 D:\WSL\Ubuntu-20.04 D:\WSL\Ubuntu-20.04\Ubuntu-20.04.tar --version 2
   ```

> 在 `D:\WSL\Ubuntu-20.04`​ 目录下，WSL2 发行版的文件存储在一个 **虚拟磁盘映像文件（ext4.vhdx）**  中，该文件用于存储整个 Ubuntu-20.04 文件系统，如下图所示
>
> ‍
