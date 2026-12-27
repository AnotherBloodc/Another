# ComfyUI

# ComfyUI 工作流搭建

## 环境配置

### 1.1 核心逻辑

ComfyUI 将 AI 绘画拆分为**模型加载→文本编码→潜空间生成→采样迭代→图像解码→输出保存**六大模块，每个模块对应独立节点，通过连线定义数据流向，完全可视化控制生成全过程。

### 1.2 必备文件放置

- 模型文件：`.ckpt`​/`.safetensors`​格式底模→`ComfyUI/models/checkpoints`
- VAE 独立模型→`ComfyUI/models/vae`
- LoRA 模型→`ComfyUI/models/loras`

### 1.3 基础操作

- 双击空白处：搜索添加节点
- 左键拖拽节点：调整位置
- 点击输出端口→拖拽至输入端口：连接节点
- 右键节点：复制、删除、折叠
- 点击右上角​**Queue Prompt**：运行工作流

## 二、核心模块：模型加载器全解（UNET/CLIP/VAE）

模型加载器是工作流的​**起点核心**​，负责读取 AI 绘画的三大核心组件，分为**集成加载（CheckpointLoaderSimple）**  和**独立加载（UNET/CLIP/VAE 单独加载）**  两种模式，适配不同场景需求。

### 2.1 集成模型加载器：CheckpointLoaderSimple

**功能**​：一键加载包含 UNET、CLIP、VAE 的完整底模，新手首选，无需单独配置。​**参数**​：`ckpt_name`​→选择已放入 checkpoints 文件夹的底模文件。​**输出端口**：

- `MODEL`：输出 UNET 模型，对接采样器
- `CLIP`：输出文本编码器，对接提示词节点
- `VAE`：输出图像解码器，对接潜空间解码节点

### 2.2 独立加载器：精准拆分三大组件

#### 2.2.1 UNET 加载器（Load UNET）

**核心定位**​：AI 绘画的​**生成大脑**​，负责潜空间去噪迭代，决定画面构图、细节、风格的核心生成逻辑。​**功能**​：单独加载 UNET 模型，适配底模拆分、自定义 UNET 微调、混合模型等进阶场景。​**参数**：

- `unet_name`：选择 UNET 模型文件
- `weight_dtype`​：精度设置（默认`default`​，低显存选`fp8_e4m3fn`​节省显存）  
  ​**输出**​：`MODEL`​→直接对接 KSampler 采样器，替代集成加载器的 MODEL 输出。​**关键作用**：脱离 CLIP 和 VAE 独立控制生成核心，支持 UNET 替换、精度优化，避免组件冲突。

#### 2.2.2 CLIP 加载器（Load CLIP）

**核心定位**​：AI 绘画的​**语言翻译官**​，将文本提示词转化为模型可识别的语义向量，决定提示词与画面的匹配度。​**功能**​：单独加载 CLIP 文本编码器，适配多 CLIP 模型切换、SDXL 双 CLIP 加载、提示词精度优化场景。​**参数**：

- `clip_name`：选择 CLIP 模型文件
- `clip_type`​：CLIP 类型（SD1.5 选`stable_diffusion`​，SDXL 选`stable_diffusion_xl`​，选错会报错）  
  ​**输出**​：`CLIP`​→对接 CLIPTextEncode 文本编码节点，处理正向 / 负面提示词。​**关键作用**：独立控制文本编码能力，解决底模内置 CLIP 提示词理解差、多语言支持弱的问题。

#### 2.2.3 VAE 加载器（Load VAE）

**核心定位**​：AI 绘画的​**画面渲染器**​，将潜空间数据解码为肉眼可见的图像，决定画面色彩、清晰度、噪点控制。​**功能**​：单独加载 VAE 模型，替代底模内置 VAE，解决色彩发灰、细节模糊、显存不足等问题。​**参数**​：`vae_name`​→选择 VAE 模型文件（推荐`vae-ft-mse-840000`​通用款）​**输出**​：`VAE`​→对接 VAEDecode 解码节点，将采样后的潜空间转为图像。​**关键作用**：独立优化画面渲染效果，低显存可选用轻量 VAE，提升生成速度与画质。

### 2.3 集成加载 vs 独立加载：场景选择

- 新手快速出图：用​**CheckpointLoaderSimple**，一键配置，零出错
- 进阶调试 / 画质优化：用​**UNET+CLIP+VAE 独立加载**，精准控制每个组件
- 多模型混合 / LoRA 叠加：优先独立加载，避免组件兼容问题

## 三、全流程实操：从零搭建标准文生图工作流

以**独立模型加载**为例，精准拆解每一步节点添加、连接、参数设置，确保 1:1 复现。

### 第一步：添加三大独立模型加载器

1. 双击空白处，搜索​**Load UNET**→添加，选择对应 UNET 模型
2. 双击空白处，搜索​**Load CLIP**→添加，选择对应 CLIP 模型，匹配底模类型
3. 双击空白处，搜索​**Load VAE**→添加，选择对应 VAE 模型

### 第二步：添加文本编码节点（提示词处理）

1. 双击空白处，搜索​**CLIPTextEncode**​→添加​**2 个**（分别处理正向、负面提示词）
2. 连接：Load CLIP 的`CLIP`​端口→分别连接两个 CLIPTextEncode 的`CLIP`端口
3. 输入提示词：
   - 正向：高质量，8K, 超清，少女，白发，蓝眼睛，花海背景，二次元风格
   - 负面：low quality, blurry, deformed, ugly, bad anatomy, 模糊，畸变，低清

### 第三步：添加潜空间初始化节点

1. 双击空白处，搜索​**Empty Latent Image**→添加
2. 参数设置：
   - 宽度 / 高度：SD1.5→512×512；SDXL→1024×1024
   - batch\_size（批量）：1（单次生成 1 张，低显存不建议调高）
   - 作用：生成初始噪声潜空间，作为生成起点

### 第四步：添加核心采样节点（KSampler）

1. 双击空白处，搜索​**KSampler**→添加（生成核心节点）
2. 端口连接：
   - Load UNET 的`MODEL`​→KSampler 的`model`
   - 正向 CLIPTextEncode→KSampler 的`positive`
   - 负面 CLIPTextEncode→KSampler 的`negative`
   - Empty Latent Image→KSampler 的`latent_image`
3. 关键参数（通用最优值）：
   - seed：-1（随机生成，固定数字可复现结果）
   - steps：20-30（步数越高细节越丰富，速度越慢）
   - cfg：7-8（提示词引导强度，过高过拟合，过低偏离提示词）
   - sampler\_name：dpmpp\_2m（通用最优采样器）
   - scheduler：karras（优化采样节奏，提升画质）
   - denoise：1.0（文生图固定 1.0，图生图可调 0.5-0.8）

### 第五步：添加图像解码与输出节点

1. 双击空白处，搜索​**VAEDecode**→添加
   - 连接：KSampler 的`latent`​→VAEDecode 的`samples`
   - Load VAE 的`vae`​→VAEDecode 的`vae`
2. 双击空白处，搜索​**Save Image**→添加
   - 连接：VAEDecode 的`image`​→Save Image 的`images`
   - 作用：将生成的图像保存至`ComfyUI/output`文件夹

### 第六步：运行与调试

1. 检查所有端口连接无报错（红色为错误，绿色为正常）
2. 点击右上角​**Queue Prompt**，等待生成完成
3. 调试技巧：
   - 画面偏离提示词：调高 CFG 至 8-10
   - 画面模糊：增加 steps 至 30，更换高清 VAE
   - 显存不足：降低分辨率，UNET 精度设为 fp8

## 四、工作流优化：进阶技巧与常见问题

### 4.1 进阶拓展

- 添加​**LoraLoader**​：叠加 LoRA 模型，Load UNET 输出→LoraLoader 的`model`​，Load CLIP 输出→LoraLoader 的`clip`，调整权重 0.6-1.0
- SDXL 双 CLIP 配置：添加两个 CLIP 加载器 + 两个 CLIPTextEncode，分别对接采样器正负向
- 图生图改造：替换 Empty Latent Image 为​**Load Image+VAEEncode**，将图片转为潜空间输入

### 4.2 常见问题解决

1. 节点报错：检查模型路径、CLIP 类型、端口连接是否正确
2. 画面发灰：更换高清 VAE 模型，避免使用底模内置 VAE
3. 生成缓慢：降低分辨率、步数，开启 fp8 精度
4. 提示词不生效：检查 CLIP 连接，确保正向提示词包含质量词
