# 沉浸式场地 3D 地图 Skill

为 Codex 等支持 Agent Skills 的工具提供一套场地建模和第一人称漫游流程。适用于校园、展馆、园区、街区及室内外场地。

## 安装到 Codex

在 PowerShell 中运行下方命令。它会把完整 Skill 放进本机的 `.codex/skills` 目录。

```powershell
git clone https://github.com/Edge-Dreamer/immersive-site-3d.git (Join-Path $HOME '.codex/skills/immersive-site-3d')
```

如果这个目录里已有 Skill，先检查原目录，再决定如何合并或更新。若当前聊天的技能列表还没刷新，可以新开一个 Codex 聊天。

## 调用示例

> 用 `$immersive-site-3d` 把校门到图书馆做成可以步行的 3D 地图。按我提供的平面图与照片建模，从校门人眼高度进入，支持电脑和手机操作，交付可编辑模型和可本地运行的网页。未拍到的区域标为示意。

## 仓库内容

- [Skill 入口](SKILL.md) 根据现有资料选择建模方式，优先走通代表性路线。
- [资料、实拍和坐标](references/capture-and-model.md) 覆盖比例校准、采集、摄影测量和模型整理。
- [第一人称漫游](references/first-person-walkthrough.md) 覆盖视角、步行、碰撞、触控、光影与性能。
- [验收和交付](references/verification.md) 给出现场核对、真机测试、运行包和可编辑模型的检查方法。

建模工具、场地数据和运行环境按项目选择。效果取决于场地尺寸资料、实拍覆盖和目标设备。
