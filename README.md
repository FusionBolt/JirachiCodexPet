# 基拉祈 Codex 桌宠

基于基拉祈平涂立绘制作的 Codex 桌面宠物。仓库保留 Mac 上已安装的两版宠物，清单和透明图集均为原文件；不包含 Live2D 模型，也不修改 Codex 当前宠物设置。

| 版本 | 安装目录 | 区别 |
| --- | --- | --- |
| **基拉祈·清边版（推荐）** | [`jirachi-cel-v3-clean`](pets/jirachi-cel-v3-clean) | 保留平涂配色，优化透明轮廓和肚子上的闭眼弧线。建议先试 96 px。 |
| 基拉祈（原版） | [`jirachi-cel-v3`](pets/jirachi-cel-v3) | 首次安装版，保留用于对比。 |

两个文件夹都包含 `pet.json` 与 1536 × 3536 的透明 `spritesheet.webp`，使用 Codex 桌宠的 v3 格式。

## 外观对照

下图是两版图集按 96、113 和 145 CSS px 渲染的对照，分浅色和深色背景。

![基拉祈原版与清边版尺寸和轮廓对照](docs/jirachi-edge-comparison.png)

## 在 macOS 安装

1. 下载并解压仓库（或 clone 后进入仓库目录）。
2. 将所选的整个宠物目录复制到 `~/.codex/pets/`；不要只复制图集。要同时安装两版，可以各复制一次，两者有不同的 ID。
3. 打开 Codex 的「设置 → 宠物」，点击「刷新」，选择 **基拉祈·清边版**。若同名目录已存在，先备份，避免覆盖个人修改。96 px 是建议的显示大小，不是图集分辨率。

也可以在仓库根目录运行以下命令，它会保留已经安装的同名版本：

```bash
mkdir -p "$HOME/.codex/pets"
version=jirachi-cel-v3-clean  # 或 jirachi-cel-v3
path="$HOME/.codex/pets/$version"
if [ ! -e "$path" ]; then
  cp -R "pets/$version" "$path"
else
  printf '%s\n' '该版本已安装，未覆盖原文件。'
fi
```

这是非官方同人桌宠；基拉祈属于《宝可梦》系列。本仓库未提供第三方角色或素材的再分发授权。
