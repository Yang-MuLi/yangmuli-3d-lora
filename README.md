# 杨炑黎 · Yang Muli 3D LoRA

**Built with Qwen**

杨炑黎是我的原创龙娘角色。本项目提供她的 3D 角色 LoRA，
基于 Qwen-Image 2.1 训练，面向 ComfyUI 文生图。

![杨炑黎生成示例](examples/合格_20261028_101254_06_花园闻香_v01.png)

## 下载

| 版本 | 训练步数 | Rank / Alpha | 下载 |
| --- | ---: | --- | --- |
| v0.5 | 3500 | 8 / 8 | [3500 步版](../../releases/tag/v0.5) |
| v1.0| 8192 | 32 / 64 | [8192 步版](../../releases/tag/v1.0) |

## 在 ComfyUI 中使用

1. 下载 Release 附件并解压，把 `.safetensors` 放入 `ComfyUI/models/loras/`。
2. 打开 Qwen-Image 2.1 文生图工作流，将 `Load LoRA (Model Only)`
   接在模型加载器与采样器之间。
3. 选择杨炑黎 LoRA，强度可从 `1.0` 开始试。
4. 在正向提示词中加入 `yangmuli3d`，再写角色类别、动作和场景。

### 提示词示例

```text
yangmuli3d,a stylized 3D dragon girl, full-body three-quarter view, standing on a quiet bookstore balcony on a cloudy morning.
```

`yangmuli3d,a stylized 3D dragon girl` 是触发词.

## 角色设定

- [角色设定](docs/3D版/角色设定.md")

## 许可

LoRA 权重基于 Qwen-Image 2.1 微调，按 [Qwen Research License](LICENSE)
提供，仅限研究或评估用途。署名见 [NOTICE](NOTICE)。
角色设定、示例图及训练集的使用条款按相应目录内的说明执行。
