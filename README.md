# 高画质 3D 世界构建 Skill

适用于校园、展馆、园区、街区及虚构世界。帮助支持 Agent Skills 的工具把场地资料变成可编辑的三维场景，搭配可拖动旋转、平移和缩放的实时查看器。

## 安装到 Codex

在 PowerShell 中运行下方命令。已有克隆时在其目录运行 `git pull --ff-only`。

```powershell
git clone https://github.com/Edge-Dreamer/immersive-site-3d.git (Join-Path $HOME '.codex/skills/immersive-site-3d')
```

豆包工作可在技能管理里尝试导入仓库 ZIP 解压后的完整文件夹，保留 `SKILL.md` 和 `references/`。安装后在新任务中选择 `immersive-site-3d`。

## 调用示例

> 用 `$immersive-site-3d` 根据我给的资料做一个高画质的 3D 校园。先把正门和广场做成最终画质样区，用全景、斜视和近景确认几何、自然光照和材质，再扩到全场。网页可以流畅旋转、平移和缩放，兼顾鼠标与触屏。交付可编辑模型和本地可运行的查看器，并记录实际测试设备。

## 仓库内容

- [Skill 入口](SKILL.md) 建模路线、画质样区和交付步骤。
- [资料、实拍和坐标](references/capture-and-model.md) 比例、坐标、资料来源和扫描处理。
- [场景美术和建模](references/scene-art-direction.md) 模型细节、材质、布光与常见粗糙问题。
- [交互查看器和性能](references/interactive-viewer.md) 相机和手势、分区加载及优化。
- [质量验收和交付](references/verification.md) 关键截图、流畅度实测及交付内容。

生成质量取决于参考资料、建模工具和目标设备。技能要求以最终查看器的截图和实际设备的性能测量验收。
