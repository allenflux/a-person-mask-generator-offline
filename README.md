# A Person Mask Generator

简体中文 · [English](README.en.md)

## 简介

从人物照片中提取头发、衣服、身体或背景蒙版。

**主要功能**

- 分别提取头发、衣物、身体或背景蒙版
- 单独选取左右眉毛、眼睛和瞳孔
- 可调检测置信度与识别人脸数量

<a name="catalog"></a>

[查看全部 2 个节点及接线图](#ports)

## 示例

<details>
<summary>为眼睛和眉毛生成蒙版</summary>

用面部关键点圈选双眼和眉毛，把生成的蒙版接入局部重绘。需要更换服饰或背景时，可改用人物分割节点。

相关节点　[A Person Face Landmark Mask Generator](#node-1)

![为眼睛和眉毛生成蒙版](docs-cn/art/workflow.svg)

![A Person Face Landmark Mask Generator 接线图](docs-cn/art/node-001.svg)

</details>

<details>
<summary>背景蒙版预览</summary>

对纯色图只启用 `background_mask`，将置信度设为 `0.4`，再把蒙版转成图像预览。

示例节点　[A Person Mask Generator](#node-2)

![背景蒙版预览](docs-cn/art/node-002.svg)

</details>

<details>
<summary>分别提取人脸、身体和衣物蒙版</summary>

![分别提取人脸、身体和衣物蒙版](readme/ComfyUI-workflow.png)

</details>

<details>
<summary>用面部关键点生成局部蒙版</summary>

![用面部关键点生成局部蒙版](readme/ComfyUI-Workflow-FaceLandmarks.png)

</details>

## ComfyUI 工作流

[背景蒙版预览 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/001-person-background-mask.json)

预览图尺寸应为 `96 × 64` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install a-person-mask-generator-offline@1.1.0 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `A Person Face Landmark Mask Generator`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>A Person Face Landmark Mask Generator</summary>

工作流标识 `APersonFaceLandmarkMaskGenerator`　·　菜单 `A Person Mask Generator - David Bielejeski`

![A Person Face Landmark Mask Generator · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 可选 | `face` | `BOOLEAN` | 布尔值 |
| 可选 | `left_eyebrow` | `BOOLEAN` | 布尔值 |
| 可选 | `right_eyebrow` | `BOOLEAN` | 布尔值 |
| 可选 | `left_eye` | `BOOLEAN` | 布尔值 |
| 可选 | `right_eye` | `BOOLEAN` | 布尔值 |
| 可选 | `left_pupil` | `BOOLEAN` | 布尔值 |
| 可选 | `right_pupil` | `BOOLEAN` | 布尔值 |
| 可选 | `lips` | `BOOLEAN` | 布尔值 |
| 可选 | `number_of_faces` | `INT` | 1 ～ 10 |
| 可选 | `confidence` | `FLOAT` | 0.01 ～ 1.0 |
| 可选 | `refine_mask` | `BOOLEAN` | 布尔值 |
| 输出 1 | `masks` | `MASK` | 遮罩 |

</details>

<a name="node-2"></a>

<details>
<summary>A Person Mask Generator</summary>

工作流标识 `APersonMaskGenerator`　·　菜单 `A Person Mask Generator - David Bielejeski`

![A Person Mask Generator · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 可选 | `face_mask` | `BOOLEAN` | 布尔值 |
| 可选 | `background_mask` | `BOOLEAN` | 布尔值 |
| 可选 | `hair_mask` | `BOOLEAN` | 布尔值 |
| 可选 | `body_mask` | `BOOLEAN` | 布尔值 |
| 可选 | `clothes_mask` | `BOOLEAN` | 布尔值 |
| 可选 | `confidence` | `FLOAT` | 0.01 ～ 1.0 |
| 可选 | `refine_mask` | `BOOLEAN` | 布尔值 |
| 输出 1 | `masks` | `MASK` | 遮罩 |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# a-person-mask-generator-offline

Offline-ready, memory-guarded repackaging of [a-person-mask-generator](https://github.com/djbielejeski/a-person-mask-generator) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`2` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
