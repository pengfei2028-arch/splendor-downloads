# Splendor 1.6.0

Splendor 将电脑里的三维场景同步到 PICO 头显。可以在头显中按真实比例查看模型、观察接触阴影，或播放来自设计软件的动画。

**只需下载你使用的软件对应的 Windows 插件。** 头显应用请在 PICO 商店查看，具体可用版本以所在地区的实际上架情况为准。

| 软件 | 插件版本 | 更新日期（北京时间） | 下载 |
| --- | --- | --- | --- |
| Blender | 3.26.0 | 2026-12-15 | [MeshSyncBlender_v3.26.0.zip](https://github.com/pengfei2028-arch/splendor-downloads/releases/download/v1.6.0/MeshSyncBlender_v3.26.0.zip) |
| Maya | 1.2.1 | 2026-12-13 | [Splendor-Maya-1.2.1.zip](https://github.com/pengfei2028-arch/splendor-downloads/releases/download/v1.5.1/Splendor-Maya-1.2.1.zip) |
| Cinema 4D | 1.2.1 | 2026-12-13 | [Splendor-Cinema4D-1.2.1.zip](https://github.com/pengfei2028-arch/splendor-downloads/releases/download/v1.5.1/Splendor-Cinema4D-1.2.1.zip) |

**本次只更新 Blender 插件。** 使用 Blender 5.3.1、插件 3.26.0 和头显端 Splendor 1.6.0，可在编辑原生 3D 高斯（3DGS）时实时预览点的移动、删除、调色和时间轴动画。Maya 和 Cinema 4D 继续使用 1.2.1，已安装的用户无需重新下载。

头显端 1.5.1 仍可同步普通模型。若头显仍运行 1.02，请保留原有的 [Blender 3.22.0 配套版本](https://github.com/pengfei2028-arch/splendor-downloads/releases/tag/v1.02)。升级前请先备份工程、插件和保存的模型。

- [安装和第一次同步](docs/GettingStarted.zh-CN.md)
- [更新说明与实测范围](Release/RELEASE_NOTES.md)
- [版本清单](Release/release-manifest.json) · [SHA-256 校验值](Release/SHA256SUMS.txt)

## 使用提示

Blender 直接安装 ZIP。Maya 和 Cinema 4D 需要先解压。新安装默认关闭头显操作写回，升级时请核对已经保存的偏好设置。电脑和头显可通过同一局域网连接。局域网限制设备互访时请改用 USB。

本仓库用于分发 Splendor 和使用说明。GitHub 自动生成的源码归档只包含这个下载仓库里的文件，请使用上表中的插件 ZIP。
