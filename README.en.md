# A Person Mask Generator

[简体中文](README.md) · English

## About

Create masks for hair, clothing and facial features, down to individual eyebrows, pupils and lips.

**Features**

- Isolate hair, clothing, body or background
- Select each eyebrow, eye and pupil independently
- Set detection confidence and the number of faces

<a name="catalog"></a>

[Browse all 2 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Mask the eyes and eyebrows</summary>

1. Load a portrait.
2. Select eyes and eyebrows.
3. Adjust detection confidence.
4. Export the inpainting mask.

Nodes · [A Person Face Landmark Mask Generator](#node-1)

![Mask the eyes and eyebrows (Chinese diagram)](docs-cn/art/workflow.svg)

![A Person Face Landmark Mask Generator wiring diagram](docs-cn/art/node-001.svg)

</details>

<details>
<summary>Background mask</summary>

Only `background_mask` is enabled on a solid image, with confidence set to `0.4` and the mask converted to an image for preview.

Example node · [A Person Mask Generator](#node-2)

![Background mask](docs-cn/art/node-002.svg)

</details>

<details>
<summary>Isolate face, body and clothing masks</summary>

![Isolate face, body and clothing masks](readme/ComfyUI-workflow.png)

</details>

<details>
<summary>Create local masks from facial landmarks</summary>

![Create local masks from facial landmarks](readme/ComfyUI-Workflow-FaceLandmarks.png)

</details>

## ComfyUI workflow

[Background mask · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/001-person-background-mask.json)

The preview should measure `96 × 64` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install a-person-mask-generator-offline@1.1.0 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `A Person Face Landmark Mask Generator`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>A Person Face Landmark Mask Generator</summary>

Workflow ID `APersonFaceLandmarkMaskGenerator` · Menu `A Person Mask Generator - David Bielejeski`

![A Person Face Landmark Mask Generator · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Optional | `face` | `BOOLEAN` | Boolean |
| Optional | `left_eyebrow` | `BOOLEAN` | Boolean |
| Optional | `right_eyebrow` | `BOOLEAN` | Boolean |
| Optional | `left_eye` | `BOOLEAN` | Boolean |
| Optional | `right_eye` | `BOOLEAN` | Boolean |
| Optional | `left_pupil` | `BOOLEAN` | Boolean |
| Optional | `right_pupil` | `BOOLEAN` | Boolean |
| Optional | `lips` | `BOOLEAN` | Boolean |
| Optional | `number_of_faces` | `INT` | 1 to 10 |
| Optional | `confidence` | `FLOAT` | 0.01 to 1.0 |
| Optional | `refine_mask` | `BOOLEAN` | Boolean |
| Output 1 | `masks` | `MASK` | Mask |

</details>

<a name="node-2"></a>

<details>
<summary>A Person Mask Generator</summary>

Workflow ID `APersonMaskGenerator` · Menu `A Person Mask Generator - David Bielejeski`

![A Person Mask Generator · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Optional | `face_mask` | `BOOLEAN` | Boolean |
| Optional | `background_mask` | `BOOLEAN` | Boolean |
| Optional | `hair_mask` | `BOOLEAN` | Boolean |
| Optional | `body_mask` | `BOOLEAN` | Boolean |
| Optional | `clothes_mask` | `BOOLEAN` | Boolean |
| Optional | `confidence` | `FLOAT` | 0.01 to 1.0 |
| Optional | `refine_mask` | `BOOLEAN` | Boolean |
| Output 1 | `masks` | `MASK` | Mask |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
