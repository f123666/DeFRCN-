# DeFRCN 环境完整部署指南 (基于 RTX 4090)

DeFRCN 作为 FSOD (Few-Shot Object Detection) 的稳定 baseline，环境搭建确实很容易踩坑。因为 CUDA 版本对应不上的问题，我并没有完全根据 [DeFRCN 官方源码](https://github.com/er-muyue/DeFRCN) 提供的流程去安装。

为了方便大家避坑，这里根据我的记忆，整理并展示了在服务器环境下使用 Docker 从头部署的完整流程。

---

##  硬件与项目信息

* **显卡:** RTX 4090
* **源码地址:** [er-muyue/DeFRCN](https://github.com/er-muyue/DeFRCN)

---

##  步骤一：拉取并配置 Docker 环境

我们在服务器上采用用户创建 Docker 容器的方式来跑代码。首先需要去 [Docker Hub (PyTorch tags)](https://hub.docker.com/r/pytorch/pytorch/tags?page=5) 寻找对应 Torch 版本的镜像。

经过测试，能够稳定运行的版本为：`pytorch/pytorch:1.7.1-cuda11.0-cudnn8-devel`

### 1. 创建并启动容器

使用以下命令创建并进入你的 Docker 容器（请根据实际情况替换命令中的**文件目录**和**容器名**）：

```bash
docker run -it -v /data/替换你的文件目录:/workspace --name 替换你的docker名 --shm-size 32G --gpus all pytorch/pytorch:1.7.1-cuda11.0-cudnn8-devel /bin/bash
```
### 2. 检查基础环境

进入容器环境后，默认的 Python 版本应为 **3.8.5**。
你可以通过 `pip list` 命令检查预装的核心依赖，确认是否符合以下版本：

* `torch` == 1.7.1+cu110
* `torchvision` == 0.8.2+cu110
* `torchaudio` == 0.7.2
* `torchelastic` == 0.2.1

---

##  步骤二：安装 Detectron2 (关键避坑)

> **⚠️ 重点注意：**
> 这里是整个环境搭建最容易出问题的地方！**一定要安装对应的 0.3 版本 (`detectron2 0.3+cu110`)**，如果版本不对应，后续训练绝对会出问题。
> 官方的各种历史版本可以前往 [Detectron2 Releases](https://github.com/facebookresearch/detectron2/releases) 查看。

为了避免本地编译出错，推荐直接使用官方提供的编译好的 wheel 链接进行安装：

```bash
python -m pip install detectron2==0.3 -f \
  [https://dl.fbaipublicfiles.com/detectron2/wheels/cu110/torch1.7/index.html](https://dl.fbaipublicfiles.com/detectron2/wheels/cu110/torch1.7/index.html)
```
---

## 

按照以上流程走完，环境应该就没有什么大问题了。如果大家在复现过程中还遇到了其他奇怪的环境报错，我会继续在这篇文章中补充解决方案。