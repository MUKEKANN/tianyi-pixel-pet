# 天依像素姬 · Codex Pixel Pet

一个适用于 Codex 桌面端的非官方像素桌宠，采用 v2 精灵图契约，包含增强的状态动作与完整的 16 向注视帧。注视帧仅在 Codex 提供有效注视目标时显示，不代表会跟随普通系统鼠标。

![动作总览](preview.png)

## 安装

1. 在 [Releases](https://github.com/MUKEKANN/tianyi-pixel-pet/releases/latest) 下载 `tianyi-pixel-pet-v2.0.0.zip`。
2. 解压后，将 `tianyi-pixel-pet` 文件夹复制到 `%USERPROFILE%\.codex\pets\`。
3. 最终目录应包含：

   ```text
   %USERPROFILE%\.codex\pets\tianyi-pixel-pet\pet.json
   %USERPROFILE%\.codex\pets\tianyi-pixel-pet\spritesheet.webp
   ```

4. 重启或刷新 Codex，在宠物选择器中选择“天依像素姬”；也可以使用 `/pet` 唤醒或收起宠物。

如果已经安装旧版，直接覆盖同名文件即可。

## 动作与触发

| 动作 | 触发方式 | 动画表现 |
| --- | --- | --- |
| `idle` | 没有其他聊天活动时 | 呼吸、眨眼、轻点头与发梢摆动 |
| `running-right` | 向右拖动宠物 | 8 帧向右奔跑 |
| `running-left` | 向左拖动宠物 | 8 帧向左奔跑 |
| `waving` | 该宠物首次被唤醒 | 抬手、挥腕、眨眼并回位 |
| `jumping` | 鼠标移入或悬停宠物 | 下蹲、腾空、举手、落地 |
| `failed` | 任务失败、取消或进入 Blocked | 沮丧、坐下、趴倒并恢复 |
| `waiting` | 需要审批、回答、授权或决定 | 侧耳、询问、歪头和鼓励点头 |
| `running` | 任务正在运行或加载 | 节奏手势、专注思考与确认点头 |
| `review` | 任务完成且仍有未读活动 | 左右检查、思考并满意确认 |
| 16 向注视 | Codex 提供注视目标时，例如受支持平台的 Computer Use 光标或浮层回复框光标 | 每 22.5° 切换一次注视方向 |

### Windows 注视限制

截至 2026-08-14，当前 Windows 版 Codex 不会把普通系统鼠标位置作为宠物的注视目标。因此，移动桌面鼠标不会触发这 16 个方向帧；鼠标悬停宠物会触发 `jumping`，拖动宠物会触发左右奔跑。

图集中仍完整包含并通过校验的 16 个方向帧，供 Codex 在收到支持的注视目标时使用。这个触发行为由 Codex 桌面端控制，`pet.json` 没有开启全局鼠标跟随的配置项，无法通过替换宠物包启用。

任务状态映射与 `/pet` 用法可参考 [OpenAI Pets 文档](https://learn.chatgpt.com/docs/pets)。开启“减少动态效果”时，宠物可能只显示静态帧。

## 规格

- Codex pet contract：v2
- 精灵表：1536 × 2288 RGBA WebP
- 网格：8 列 × 11 行
- 单格：192 × 208
- 内容：9 组标准动作、16 个顺时针注视方向
- 校验：图集结构、透明背景、动作循环、方向语义与独立视觉 QA 均通过

## 文件

- `pet.json`：宠物元数据
- `spritesheet.webp`：可直接安装的 v2 精灵表
- `preview.png`：完整动作与方向总览
- `动作触发说明.md`：中文触发方式与安装说明

## 声明

这是非官方同人桌宠项目，与角色权利方及 OpenAI 无隶属或背书关系。相关角色名称与形象权利归各自权利人所有。
