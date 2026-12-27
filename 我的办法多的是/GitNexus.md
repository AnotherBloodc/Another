# GitNexus

> 项目开源地址：[https://github.com/abhigyanpatwari/GitNexus](https://github.com/abhigyanpatwari/GitNexus)

---

## 一、前置环境准备

### 1. 基础依赖

|依赖|说明|下载地址|
| ------| ------------------------------------------------------| ----------|
|**Node.js 18+**|GitNexus 必须依赖的运行环境，推荐 LTS 稳定版|[https://nodejs.org/zh-cn/](https://nodejs.org/zh-cn/)|
|**Git**|用于部分依赖的拉取|[https://git-scm.com/](https://git-scm.com/)|
|**终端工具**|Windows PowerShell 或 Git Bash，建议以管理员身份运行|系统自带|

> ⚠️ 安装 Node.js 时务必勾选 ​ **「Add to PATH」** ，避免后续环境变量问题。

### 2. 环境校验

打开终端，依次执行：

bash复制

```bash
node -v          # 验证 Node.js 版本
npm -v           # 验证 npm 版本
git --version    # 验证 Git 版本
```

均能正常输出版本号即环境准备完成。

---

## 二、全局安装 GitNexus

### 1. 执行安装命令

```bash
npm install -g gitnexus --legacy-peer-deps
```

> `--legacy-peer-deps` 用于跳过依赖版本校验，解决 Windows 常见的依赖冲突问题。

终端输出 `added XXX packages in XXs` 即安装成功。

### 2. 配置环境变量（若命令未找到）

安装后若执行 `gitnexus --version` 提示「无法识别命令」，需手动配置：

1. **获取 npm 全局安装路径：**   
   bash复制

   ```bash
   npm config get prefix
   ```

   输出示例：`C:\Users\你的用户名\AppData\Roaming\npm`

2. **打开系统属性：**  `Win + R`​ → 输入 `sysdm.cpl` → 「高级」→「环境变量」

3. **添加路径：**  在「用户变量」中找到 `Path` → 双击 → 「新建」→ 粘贴上一步获取的 npm 路径

4. **保存并重启终端**

### 3. 安装验证

```bash
gitnexus --version   # 正常输出 1.6.1 即成功
gitnexus --help      # 验证命令可用性
```

---

## 三、项目代码索引（核心步骤）

GitNexus 必须先对目标项目生成索引，才能解析代码并生成图谱。

### 1. 进入项目根目录

解压代码压缩包，进入​**包含源码文件**​（如 `src/`​、`package.json`）的根目录。

> ⚠️ 需进入真正包含代码的子目录，不要在解压的外层总目录执行。

### 2. 执行索引命令

> **命令参数**  
> 强制重建索引：`--force`​  
> 无Git的项目：`--skip-git`

**基础索引命令**

`gitnexus analyze`

### 3. 索引结果

执行完成后，项目根目录会生成 `.gitnexus` 文件夹，包含代码依赖、调用链等图谱数据。

---

## 四、网页版 GUI 使用教程

### 1. 启动本地服务

在终端中进入已索引的项目目录执行`gitnexus serve`

终端输出 `Server running on http://localhost:4747` 即启动成功

> ⚠️ 服务运行期间请勿关闭终端窗口。

### 2. 访问在线网页版

浏览器打开 GitNexus 官方在线 UI 地址：

🔗 **[https://gitnexus.vercel.app](https://gitnexus.vercel.app)**

### 3. 加载项目图谱

1. 在线 UI 会自动连接本地服务
2. 在顶部下拉框选择已索引的项目名称
3. 加载完成后即可查看交互式代码图谱：

|区域|功能|
| ------| ---------------------------------------------------------------------------|
|**左侧 Explorer**|文件目录树，快速定位代码文件|
|**中间画布**|代码节点与调用关系连线，支持拖拽、缩放|
|**右侧 Query**|内置 AI 问答，可提问如「项目入口文件是哪个？」「XX 函数被哪些地方调用？」|

### 4. 常见问题排查

|问题|解决方案|
| -----------------------------------| ------------------------------------------------------------------------------------|
|打开网页提示 `Cannot GET /`|无需访问本地地址，直接使用官方在线 UI；本地服务仅提供 API 接口，无静态页面|
|网页提示超时（Request timed out）|① 检查终端中 `gitnexus serve`​ 是否正常运行，重启服务；② 验证端口是否被占用：`netstat -ano \| findstr :4747`，结束占用后重启|
|网页显示「No files loaded」|确认已在项目目录执行 `gitnexus analyze`，并在顶部下拉框选择正确的项目名称|

---

## 五、MCP 协议配置（核心）

MCP（Model Context Protocol）是 GitNexus 与 AI 编辑器通信的核心协议。配置成功后，AI 编辑器可以直接调用 GitNexus 的知识图谱能力。

### 1. 理解 MCP 通信流程

```
┌─────────────────┐    MCP/stdio    ┌──────────────────┐    知识图谱    ┌─────────────────┐
│   AI 编辑器      │ ◄─────────────► │  gitnexus mcp    │◄────────────► │  .gitnexus/     │
│  TRAE,Cursor,   │   标准输入输出    │   (MCP Server)   │   读取索引数据  │  项目索引数据     │
│   Claude Code   │                 │                  │               │                 │
└─────────────────┘                 └──────────────────┘               └─────────────────┘
```

AI 编辑器启动 `gitnexus mcp` 作为子进程，通过标准输入输出（stdio）进行通信，无需手动启动服务。

### 2. MCP Server 提供的工具

当 AI 编辑器连接 GitNexus MCP 后，可使用以下工具：

|工具名|功能|典型用法|
| --------| -----------------------------------| --------------------------------|
|`search_symbols`|搜索代码符号|“找到所有 Controller 类”|
|`get_symbol_context`|获取符号上下文（调用者/被调用者）|“谁调用了 login 函数？”|
|`query_execution_flows`|查询执行流程|“用户登录的完整流程是什么？”|
|`impact_analysis`|影响范围分析|“修改这个函数会影响什么？”|
|`list_repos`|列出已索引的项目|“有哪些项目已索引？”|
|`get_process_detail`|获取执行流详情|“这个 API 的处理链路”|

### 3. 获取配置参数

在配置 MCP 之前，先确认你的 Node.js 和 GitNexus 路径：

```bash
where node       # 获取 Node.js 路径，例如：D:\This\NodeJS\node.exe
where gitnexus   # 获取 GitNexus 路径，例如：D:\This\NodeJS\node_global\gitnexus
```

### 4. 通用 MCP 配置 JSON

以下配置适用于所有支持 MCP 的编辑器，只需将 `node`​ 和 `gitnexus` 路径替换为你系统上的实际路径：

json复制

```json
{
  "mcpServers": {
    "gitnexus": {
      "command": "node",
      "args": [
        "D:\\This\\NodeJS\\node_global\\node_modules\\gitnexus\\dist\\cli\\index.js",
        "mcp"
      ]
    }
  }
}
```

> ⚠️ `command`​ 可以直接用 `node`​（如果已在 PATH 中），也可以用完整路径如 `D:\\This\\NodeJS\\node.exe`​。  
> ⚠️ `args[0]`​ 必须指向 gitnexus 的 CLI 入口 JS 文件的​**完整路径**​。 ⚠️ JSON 中路径的反斜杠必须使用双反斜杠 `\\` 转义。

**如何确认你系统上的 gitnexus CLI 入口路径：**

```bash
# 方法1：查看 gitnexus.cmd 内容，找到 index.js 路径
type "$(where gitnexus).cmd"
# 输出中会包含类似："%dp0%\node_modules\gitnexus\dist\cli\index.js"

# 方法2：通过 gitnexus 安装目录推算
# gitnexus.cmd 所在目录 + \node_modules\gitnexus\dist\cli\index.js

# 方法3：搜索确认
dir /s /b "C:\Users\你的用户名\AppData"\gitnexus\dist\cli\index.js 2>nul
dir /s /b "D:\"\gitnexus\dist\cli\index.js 2>nul
```

---

## 六、TRAE AI 编辑器集成

### 1. TRAE 简介

TRAE 是字节跳动推出的 AI 原生 IDE，内置 MCP 支持（v1.3.0+）。它有两种方式配置 MCP：

- **MCP 市场**：内置的 MCP Server 列表，一键添加
- **手动配置**：粘贴 JSON 配置，适合 GitNexus 等不在市场中的工具

### 2. 手动配置 MCP（推荐）

1. **打开 TRAE 编辑器**
2. **进入 MCP 设置**：点击右上角 AI 侧栏 → 设置图标 → 选择「MCP」
3. **点击「添加」**  → 选择「手动配置」
4. **粘贴以下 JSON 配置**（请替换路径为你的实际路径）：

json复制

```json
{
  "mcpServers": {
    "gitnexus": {
      "command": "node",
      "args": [
        "D:\\This\\NodeJS\\node_global\\node_modules\\gitnexus\\dist\\cli\\index.js",
        "mcp"
      ]
    }
  }
}
```

> 💡 将 `args[0]` 中的路径替换为你系统上 gitnexus CLI 入口的实际路径（见第五章第 3 节）。

5. **点击确认保存**

### 3. 在 TRAE 中使用 GitNexus

配置完成后，在 TRAE 的 AI 对话中：

1. **切换到「Builder with MCP」模式**：聊天框 → 智能体 → 选择「Builder with MCP」
2. **直接提问**，AI 会自动调用 GitNexus 工具：

|提问示例|GitNexus 工具|效果|
| --------------------------------------| -------------------------------------------------| -------------------|
|“这个项目的入口文件是哪个？”|search\_symbols|搜索主函数/启动类|
|“login 函数被哪些地方调用？”|get\_symbol\_context|查看函数调用关系|
|“用户注册的完整流程是什么？”|query\_execution\_flows|追踪执行链路|
|“修改 DatabaseUtil 类会影响什么？”|impact\_analysis|影响范围分析|
|“帮我理解这个项目的架构”|search\_symbols + get\_symbol\_context|全局分析|

### 4. TRAE 项目级配置（可选）

也可以在项目根目录创建 `.trae/mcp.json`，实现项目级别的 MCP 配置：

bash复制

```bash
# 在项目根目录执行
mkdir .trae
```

创建 `.trae/mcp.json`：

json复制

```json
{
  "mcpServers": {
    "gitnexus": {
      "command": "node",
      "args": [
        "D:\\This\\NodeJS\\node_global\\node_modules\\gitnexus\\dist\\cli\\index.js",
        "mcp"
      ]
    }
  }
}
```

> 💡 将 `args[0]` 中的路径替换为你系统上 gitnexus CLI 入口的实际路径。

> 项目级配置优先级高于全局配置，适合不同项目使用不同的 MCP Server。

---

## 七、其他 AI 编辑器集成

### 1. Cursor

**方法一：使用 gitnexus setup 自动配置**

bash复制

```bash
gitnexus setup
# 选择 Cursor，自动写入配置
```

**方法二：手动配置**

打开 Cursor → Settings → MCP → Add new MCP Server，粘贴：

json复制

```json
{
  "mcpServers": {
    "gitnexus": {
      "command": "node",
      "args": [
        "D:\\This\\NodeJS\\node_global\\node_modules\\gitnexus\\dist\\cli\\index.js",
        "mcp"
      ]
    }
  }
}
```

> 💡 将 `args[0]` 中的路径替换为你系统上 gitnexus CLI 入口的实际路径。

### 2. Claude Code

**方法一：使用 gitnexus setup 自动配置**

bash复制

```bash
gitnexus setup
# 选择 Claude Code，自动写入配置
```

**方法二：手动配置**

编辑 `~/.claude/settings.json`​ 或项目下的 `.claude/settings.json`：

json复制

```json
{
  "mcpServers": {
    "gitnexus": {
      "command": "node",
      "args": [
        "D:\\This\\NodeJS\\node_global\\node_modules\\gitnexus\\dist\\cli\\index.js",
        "mcp"
      ]
    }
  }
}
```

> 💡 将 `args[0]` 中的路径替换为你系统上 gitnexus CLI 入口的实际路径。

### 3. OpenCode / Codex

bash复制

```bash
gitnexus setup
# 选择对应的编辑器，自动写入配置
```

---

## 八、高级功能：让 AI 自动理解项目架构

MCP 配置完成后，AI 编辑器可以自动理解项目。以下是 GitNexus 提供的核心能力：

### 1. 代码符号搜索（search\_symbols）

搜索项目中的函数、类、变量等符号：

code复制

```
AI 提问：「找到项目中所有的 Controller 类」
AI 提问：「搜索包含 'auth' 的函数」
AI 提问：「有哪些工具类？」
```

### 2. 符号上下文分析（get\_symbol\_context）

360 度查看一个代码符号的完整关系：

code复制

```
AI 提问：「login 函数被谁调用？它又调用了谁？」
AI 提问：「UserService 类的依赖关系是什么？」
AI 提问：「initApp 函数的完整上下文」
```

等价命令行：

bash复制

```bash
gitnexus context <符号名>              # 查看符号上下文
gitnexus context <符号名> --content     # 包含源代码
gitnexus context <符号名> -f <文件路径>  # 通过文件路径消歧
```

### 3. 执行流程查询（query\_execution\_flows）

追踪代码的执行链路，理解数据流：

code复制

```
AI 提问：「用户登录的完整流程是什么？」
AI 提问：「从 HTTP 请求到数据库查询经过了哪些环节？」
AI 提问：「文件上传的处理链路」
```

等价命令行：

bash复制

```bash
gitnexus query "用户登录流程" -r <项目名>
gitnexus query "HTTP request to database" --content  # 包含源码
gitnexus query "文件上传" -g "理解处理逻辑" --limit 10
```

### 4. 影响范围分析（impact\_analysis）

评估修改某个符号后的影响范围（爆破半径分析）：

code复制

```
AI 提问：「修改 DatabaseUtil 类会影响什么？」
AI 提问：「如果我改了 getUserById 函数，哪些模块会受影响？」
AI 提问：「删除这个工具函数是否安全？」
```

等价命令行：

bash复制

```bash
gitnexus impact <符号名>                     # 上游影响（谁依赖它）
gitnexus impact <符号名> -d downstream       # 下游影响（它依赖谁）
gitnexus impact <符号名> --depth 5            # 深度分析
gitnexus impact <符号名> --include-tests      # 包含测试文件
```

---

## 九、高级功能：一键生成项目文档与架构分析

### 1. 自动生成项目 Wiki

GitNexus 可以基于知识图谱自动生成项目文档：

bash复制

```bash
gitnexus wiki
```

**支持的 LLM 提供商：**

|参数|提供商|默认模型|
| ------| -----------------| ----------------------|
|`--provider openai`|OpenAI 兼容 API|minimax/minimax-m2.5|
|`--provider cursor`|Cursor 内置 LLM|-|

**使用自定义 API：**

bash复制

```bash
# 使用 OpenAI API
gitnexus wiki --provider openai --api-key sk-xxx --model gpt-4o

# 使用兼容 OpenAI 的第三方 API
gitnexus wiki --provider openai --base-url https://api.example.com/v1 --api-key your-key --model your-model

# 先预览模块结构，再生成
gitnexus wiki --review

# 发布为 GitHub Gist
gitnexus wiki --gist
```

**首次使用需配置 API Key：**

bash复制

```bash
gitnexus wiki --api-key sk-your-key
# API Key 会保存到 ~/.gitnexus/config.json，后续无需重复输入
```

### 2. 变更影响检测

当代码发生修改后，自动映射到受影响的符号和执行流：

bash复制

```bash
gitnexus detect-changes
```

这会分析 `git diff` 的结果，告诉你哪些已索引的符号和执行流受到了影响。

### 3. Cypher 查询（高级）

直接对知识图谱执行 Cypher 查询语言：

bash复制

```bash
gitnexus cypher "MATCH (n:Symbol) WHERE n.name CONTAINS 'Controller' RETURN n"
```

### 4. 仓库分组

支持跨仓库的影响分析：

bash复制

```bash
gitnexus group --help    # 查看分组命令
```

---

## 十、完整工作流示例

### 场景：接手一个新项目，从零理解到生成文档

bash复制

```bash
# 1. 进入项目目录
cd E:\IDE\IDEA\Mizuki-master

# 2. 生成索引
gitnexus analyze

# 3. 验证索引
gitnexus status

# 4. 启动网页 GUI 查看可视化图谱
gitnexus serve
# 浏览器打开 https://gitnexus.vercel.app

# 5. 命令行查询项目架构
gitnexus query "项目入口和启动流程" --content
gitnexus context "main" --content

# 6. 分析关键模块的影响范围
gitnexus impact "DatabaseUtil" --depth 3

# 7. 自动生成项目 Wiki 文档
gitnexus wiki --review    # 先预览结构
gitnexus wiki             # 生成完整文档

# 8. 配置 MCP 让 AI 编辑器也能使用
# (按第五、六章配置 MCP)
```

### 场景：日常开发中的 AI 辅助

code复制

```
你在 TRAE/Cursor 中打开项目，AI 已通过 MCP 连接 GitNexus：

你：「这个项目的核心模块有哪些？」
AI：（调用 search_symbols）项目核心模块包括：AuthService、UserService、DatabaseUtil...

你：「我想重构 DatabaseUtil，会有什么影响？」
AI：（调用 impact_analysis）修改 DatabaseUtil 会影响 12 个上游符号：
    - UserService.queryUser()
    - OrderService.getOrder()
    - ...

你：「帮我生成这个项目的架构文档」
AI：（调用 search_symbols + get_symbol_context）基于知识图谱分析，项目架构如下：
    - 表现层：Controller（5个）
    - 业务层：Service（8个）
    - 数据层：Repository（4个）
    - 工具层：Util（3个）
    ...
```

---

## 十一、常见问题排查

|问题|解决方案|
| ---------------------------| ---------------------------------------------------------------------------------------------|
|`gitnexus` 命令未找到|配置环境变量，将 npm 全局路径添加到 Path（见第二章）|
|索引失败 / 超时|使用 `gitnexus analyze --force` 强制重建|
|MCP 连接失败|① 检查 node.exe 路径是否正确；② 检查 gitnexus CLI 入口 JS 路径；③ 在终端手动运行 `gitnexus mcp` 测试|
|TRAE 显示 MCP Server 错误|确认 JSON 配置中路径使用了双反斜杠 `\\` 转义|
|AI 没有调用 GitNexus 工具|确认已切换到「Builder with MCP」模式，且 MCP Server 状态为已连接|
|`gitnexus wiki` 报错|需要配置 LLM API Key：`gitnexus wiki --api-key sk-xxx`|
|VECTOR index unavailable|Windows 暂不支持向量索引，语义搜索使用精确扫描模式（功能不受影响，仅大项目搜索稍慢）|
|`gitnexus serve` 端口被占用|`netstat -ano \| findstr :4747` 查找占用进程，结束后重启|

---

## 十二、命令速查表

|命令|功能|
| ------| ---------------------------------------|
|`gitnexus analyze [path]`|索引项目|
|`gitnexus analyze --force`|强制重建索引|
|`gitnexus analyze --skip-git`|无 Git 项目索引|
|`gitnexus serve`|启动本地服务（网页 GUI）|
|`gitnexus mcp`|启动 MCP Server（AI 编辑器集成）|
|`gitnexus setup`|一键配置 MCP（Cursor/Claude Code 等）|
|`gitnexus list`|列出所有已索引项目|
|`gitnexus status`|查看当前项目索引状态|
|`gitnexus doctor`|检查运行环境|
|`gitnexus query <关键词>`|查询执行流程|
|`gitnexus context <符号名>`|查看符号上下文|
|`gitnexus impact <符号名>`|影响范围分析|
|`gitnexus wiki`|生成项目 Wiki 文档|
|`gitnexus detect-changes`|检测代码变更影响|
|`gitnexus cypher <查询>`|Cypher 图查询|
|`gitnexus clean`|删除当前项目索引|
|`gitnexus remove <目标>`|删除指定项目索引|
