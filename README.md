# GakuStage-Assets

这里提供 GakuStage 的内置 Live 演出资源和舞台封面。

## 1.4.0 全量 Live 资源

1. 完全退出游戏。从 1.2 或 1.3 升级时，先运行 [旧版卸载工具](https://github.com/54yq/GakuStage/releases/download/v1.4.0/GakuStage-CleanLegacy.exe)。工具会备份旧版插件和资源，并保留配置、外部舞台和游戏原生 Octo 缓存。
2. 下载全量包的两个分卷并放在同一目录，用 7-Zip 打开 .001，解压到游戏的 `GakuLoader/plugins/`。[.001](https://github.com/54yq/GakuStage-Assets/releases/download/v1.4.0/GakuStage-v1.4.0-assets-full.7z.001) · [.002](https://github.com/54yq/GakuStage-Assets/releases/download/v1.4.0/GakuStage-v1.4.0-assets-full.7z.002)
3. 将 [GakuStage 1.4.0 极简包](https://github.com/54yq/GakuStage/releases/download/v1.4.0/GakuStage-v1.4.0-minimal.zip) 解压到同一目录并覆盖同名文件。启动游戏，在摄影模式中接入内置 Live。

[全量资源发布说明](https://github.com/54yq/GakuStage-Assets/releases/tag/v1.4.0)

## v1.2.3 资源包

| 资源包 | 内容 |
| --- | --- |
| `assets-full` | 全量曲库及舞台封面，包含下列两组内容 |
| `assets-all-live` | 全员 Live 演出资源及对应封面 |
| `assets-solo-unit` | 个人曲、小队曲和其他内置舞台的演出资源及对应封面 |
| `assets-supplement` | 《我要说了哦。》换人演出、六个独立舞台站位、白天中庭音源索引 |

### v1.2.3 旧版安装

1. 退出游戏并安装主仓库的 `GakuStage-v1.2.3-minimal.zip`。
2. 下载选定资源包。分卷包需将全部分卷放在同一目录，用 7-Zip 打开 `.001`。[GakuStage-Assets v1.2.3](https://github.com/54yq/GakuStage-Assets/releases/tag/v1.2.3)
3. 将包内的 `GakuStage.Assets/` 和 `GakuStage.UI/` 解压到游戏的 `GakuLoader/plugins/`。部分原生依赖由游戏本地 Octo 缓存提供。
4. 将 1.2.3 补充包解压到同一目录并覆盖同名文件。已有 1.2.0 基础资源包的用户可直接叠加补充包。
