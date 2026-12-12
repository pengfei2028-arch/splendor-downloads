# Splendor 1.5.1

Splendor 将电脑里的三维场景同步到 PICO 头显。可以在头显中按真实比例查看模型、观察接触阴影，或播放来自设计软件的动画。

**本页只提供三个电脑插件。** 本轮在 PICO 版 Splendor 1.5.1 RC5 上联测，PICO 商店上架状态尚未确认。请先核对头显应用版本，再选择自己使用的软件。

若头显仍运行 1.02，请保留原有的 [Blender 3.22.0 配套版本](https://github.com/pengfei2028-arch/splendor-downloads/releases/tag/v1.02)。升级前请先备份工程、插件和保存的模型。

| 软件 | 插件 | 下载 |
| --- | --- | --- |
| Blender | 3.25.0 | [MeshSyncBlender_v3.25.0.zip](https://github.com/pengfei2028-arch/splendor-downloads/releases/download/v1.5.1/MeshSyncBlender_v3.25.0.zip) |
| Maya | 1.2.1 | [Splendor-Maya-1.2.1.zip](https://github.com/pengfei2028-arch/splendor-downloads/releases/download/v1.5.1/Splendor-Maya-1.2.1.zip) |
| Cinema 4D | 1.2.1 | [Splendor-Cinema4D-1.2.1.zip](https://github.com/pengfei2028-arch/splendor-downloads/releases/download/v1.5.1/Splendor-Cinema4D-1.2.1.zip) |

Blender 直接安装 ZIP。Maya 和 Cinema 4D 需要先解压，再按各自的目录结构安装。每个 ZIP 都带有中英双语说明。

- [安装和第一次同步](docs/GettingStarted.zh-CN.md)
- [更新说明与实测范围](Release/RELEASE_NOTES.md)
- [版本清单](Release/release-manifest.json) · [SHA-256 校验值](Release/SHA256SUMS.txt)

## 使用提示

新安装默认关闭头显操作写回，升级时请核对已经保存的偏好设置。电脑和头显可通过同一局域网连接。局域网限制设备互访时请改用 USB。

本仓库用于分发 Splendor 和使用说明。GitHub 自动生成的源码归档只包含这个下载仓库里的文件，请使用上表中的插件 ZIP。
