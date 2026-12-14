# a person mask generator

从人物照片中提取头发、衣服、身体或背景蒙版。需要精修五官时，可按面部关键点单独圈选眉毛、眼睛、瞳孔与嘴唇，再把蒙版接到局部重绘节点。

[节点索引](#catalog)　·　[示例工作流 ↗](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/001-person-background-mask.json)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["载入人物照片"] --> B["选择双眼和眉毛"] --> C["调整检测置信度"] --> D["输出局部重绘蒙版"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.1.0**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install a-person-mask-generator-offline@1.1.0 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **A Person Face Landmark Mask Generator**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [A Person Face Landmark Mask Generator](#node-1) | `APersonFaceLandmarkMaskGenerator` | 1 / 11 | `MASK` |
| [A Person Mask Generator](#node-2) | `APersonMaskGenerator` | 1 / 7 | `MASK` |

<a name="node-1"></a>

### A Person Face Landmark Mask Generator

工作流标识 `APersonFaceLandmarkMaskGenerator`　·　菜单 `A Person Mask Generator - David Bielejeski`

```mermaid
flowchart LR
    N["A Person Face Landmark Mask Generator"]
    A["images · IMAGE"] -->|必填| N
    B["face · BOOLEAN<br/>left_eyebrow · BOOLEAN<br/>right_eyebrow · BOOLEAN<br/>left_eye · BOOLEAN<br/>另有 7 项"] -->|可选| N
    N -->|输出| Z["masks · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

<a name="node-2"></a>

### A Person Mask Generator

工作流标识 `APersonMaskGenerator`　·　菜单 `A Person Mask Generator - David Bielejeski`

```mermaid
flowchart LR
    N["A Person Mask Generator"]
    A["images · IMAGE"] -->|必填| N
    B["face_mask · BOOLEAN<br/>background_mask · BOOLEAN<br/>hair_mask · BOOLEAN<br/>body_mask · BOOLEAN<br/>另有 3 项"] -->|可选| N
    N -->|输出| Z["masks · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

<a name="original"></a>

## 原版说明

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
