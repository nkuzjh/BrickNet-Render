# BrickNet-Render · Agent 说明

项目规范在 `../lego-dochub/AGENTS.md`，先读它。

## 职责
- 渲染器：把 LDraw 装配体转成 Blender 场景并渲染。
- 本机没有单独的 conda 环境；`brickbench` 环境里装的是 PyPI 版 `bricknet-render`，不是本仓库的代码。

## 运行注意事项
- 需要 Python 3.13+ 和 Blender/`bpy` 5.1+；用独立安装的 Blender 时不要另装 `bpy`。
- 零件网格用 `python -m bricknet_render fetch-glbs` 下载，放在 BrickNet 的 user-data 目录；设 `BRICKNET_DATA` 可以换位置。

## 测试命令
来源文档里没有给出测试命令。

## 上游说明
上游没有自带 agent 说明。
