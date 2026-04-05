# face-to-many

将任意人脸图像转换为多种艺术风格：3D 渲染、像素艺术、视频游戏、粘土动画、表情符号、玩具风格。

在 Replicate 上运行此模型：

https://replicate.com/fofr/face-to-many

或在 ComfyUI 中使用：

https://github.com/fofr/cog-face-to-many/blob/main/face-to-many-ui.json

![Arnold](https://replicate.delivery/pbxt/R1ayGe5efoQbaoRzgDEJdLsIZ20lWRiprvoW1F4uKAZIha6kA/ComfyUI_00001_.png)

## 功能特性

- **多种风格转换**：支持 6 种内置风格，也可使用自定义 LoRA
- **人脸保真度**：基于 InstantID 技术，转换后仍保留原始人脸特征
- **深度控制**：使用 ControlNet 深度图保持图像结构
- **灵活参数**：可调节降噪强度、提示词权重、LoRA 强度等

## 支持的风格

| 风格 | 描述 |
|------|------|
| `3D` | 3D 渲染风格 |
| `Emoji` | Memoji 表情符号风格 |
| `Video game` | PS1 游戏像素风格 |
| `Pixels` | 像素艺术风格 |
| `Clay` | 粘土动画风格 |
| `Toy` | 玩具/迷你模型风格 |

## 模型参数

| 参数 | 默认值 | 范围 | 描述 |
|------|--------|------|------|
| `image` | — | — | 输入人脸图像（必填） |
| `style` | `3D` | 见上表 | 转换风格 |
| `prompt` | `a person` | — | 正向提示词 |
| `negative_prompt` | `""` | — | 负向提示词 |
| `denoising_strength` | `0.65` | 0–1 | 去噪强度，越高越偏离原图 |
| `prompt_strength` | `4.5` | 0–20 | CFG 提示词强度 |
| `control_depth_strength` | `0.8` | 0–1 | 深度 ControlNet 强度 |
| `instant_id_strength` | `1.0` | 0–1 | InstantID 人脸保真强度 |
| `lora_scale` | `1.0` | 0–1 | LoRA 风格强度 |
| `seed` | 随机 | — | 随机种子，用于复现结果 |
| `custom_lora_url` | — | — | 自定义 LoRA URL（来自 Replicate） |

### 使用自定义 LoRA

支持来自 Replicate 的自定义训练 LoRA，URL 格式须为：

```
https://replicate.delivery/pbxt/[id]/trained_model.tar
https://pbxt.replicate.delivery/[id]/trained_model.tar
```

## 技术架构

- **推理框架**：[ComfyUI](https://github.com/comfyanonymous/ComfyUI)
- **模型打包**：[Cog](https://github.com/replicate/cog)
- **基础模型**：AlbedoBase XL v1.3
- **人脸保真**：[InstantID](https://github.com/InstantID/InstantID)
- **结构控制**：ControlNet（深度图）
- **风格迁移**：LoRA（由 [artificialguybr](https://twitter.com/artificialguybr) 制作）
- **运行环境**：Python 3.10.6，CUDA 12.1

## 所需 ComfyUI 自定义节点

- [ComfyUI Controlnet Aux](https://github.com/Fannovel16/comfyui_controlnet_aux/tree/6d6f63c)
- [ComfyUI InstantID](https://github.com/cubiq/ComfyUI_InstantID/tree/0fcf494)
- [ComfyUI IPAdapter Plus](https://github.com/cubiq/ComfyUI_IPAdapter_plus/tree/4e898fe)
- [ComfyUI Essentials](https://github.com/cubiq/ComfyUI_essentials/tree/c9236fe)
- [Efficiency Nodes ComfyUI](https://github.com/jags111/efficiency-nodes-comfyui/tree/1ac5f18)

## 本地开发

### 1. 克隆仓库

```sh
git clone --recurse-submodules https://github.com/fofr/cog-face-to-many.git
cd cog-face-to-many/ComfyUI
```

### 2. 创建并激活虚拟环境

```sh
python3 -m venv . && source bin/activate
```

### 3. 安装依赖

```sh
pip install -r requirements.txt
```

### 4. 下载模型权重

下载基础模型：

```sh
wget "https://huggingface.co/frankjoshua/albedobaseXL_v13/resolve/main/albedobaseXL_v13.safetensors?download=true" \
  -O models/checkpoints/albedobaseXL_v13.safetensors
```

下载人脸识别模型：

```sh
git clone https://huggingface.co/DIAMONIK7777/antelopev2 models/insightface/models/antelopev2
```

下载 InstantID IP-Adapter：

```sh
wget "https://huggingface.co/Aitrepreneur/InstantID-Controlnet/resolve/main/checkpoints/ip-adapter.bin?download=true" \
  -O models/instantid/instantid-ip-adapter.bin
```

下载 InstantID ControlNet：

```sh
wget "https://huggingface.co/Aitrepreneur/InstantID-Controlnet/resolve/main/checkpoints/ControlNetModel/diffusion_pytorch_model.safetensors?download=true" \
  -O models/controlnet/instantid-controlnet.safetensors
```

### 5. 安装自定义节点

```sh
./scripts/clone_plugins.sh
```

### 6. 启动服务

```sh
python3 main.py
```

### 在 Cog 容器中运行 Web UI

**GPU 机器上**：启动 Cog 容器并暴露端口：

```sh
sudo cog run -p 8188 bash
```

**容器内**：启动 ComfyUI 服务：

```sh
cd ComfyUI/
python main.py --listen 0.0.0.0
```

**本地机器**：通过 GPU 机器 IP 访问：

```
http://<gpu-machines-ip>:8188
```

## LoRA 致谢

本项目中的 3D、视频游戏、像素艺术、粘土动画和玩具风格 LoRA 均由 **artificialguybr** 创作。如果你喜欢这些作品，欢迎支持作者：

- Patreon：https://www.patreon.com/user?u=81570187
- Ko-fi：https://ko-fi.com/artificialguybr
- Twitter：https://twitter.com/artificialguybr

## 许可证

详见 [LICENSE](./LICENSE) 和 [weights_licenses.md](./weights_licenses.md)。
