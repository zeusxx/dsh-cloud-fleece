# 云绒 · Cloud Fleece

一款为 DeepSeek Harness 设计的明暗双主题。浅色用奶白、绶带蓝和樱粉，深色用蓝紫和暖金。输入框上方的小公仔会在你开始聊天后移到侧栏。

**[下载云绒 1.0.0 安装包](https://github.com/zeusxx/dsh-cloud-fleece/releases/download/v1.0.0/cloud-fleece-1.0.0.zip)** · [English](README.md) · [更新记录](CHANGELOG.md) · [设计来源与许可](THIRD-PARTY-NOTICES.md)

| 浅色 · 小憩 | 深色 · 抱星星等你 |
| --- | --- |
| ![浅色新会话，趴在袖口上小憩](preview/light.png) | ![深色新会话，抱着星星等待](preview/welcome-dark.png) |
| **浅色 · 揉揉眼睛** | **深色 · 托着脸听你说** |
| ![浅色对话，左下角揉眼睛](preview/conversation-light.png) | ![深色对话，左下角托着脸听你说](preview/dark.png) |

## 安装

1. 确认 DSH 已启用皮肤中心。下载上面的 `cloud-fleece-1.0.0.zip` 并解压。GitHub 自动生成的源码压缩包使用不同的目录名。
2. 把解压得到的整个 `cloud-fleece` 文件夹放进当前 DSH 配置目录的 `skins` 下，确认文件位置为 `skins/cloud-fleece/skin.json`。如有旧版，先将原目录备份到 `skins` 之外。
3. 刷新 DSH，在「设置 → Web 扩展 → 皮肤」选择「云绒」，先试穿，再按需应用。要恢复原主题，重新选择之前的皮肤即可。

## 显示与兼容性

- 明暗模式和字号跟随 DSH。公仔只用会话列表余下的空位，空位不超过 88 像素时收起。窗口宽度小于 720 像素时不显示侧栏公仔，高度小于 540 像素时不显示欢迎页公仔。
- 插画随包提供，无需联网加载。主题不含可执行脚本、插件或字体。界面、中文和代码优先使用本机的 Anthropic Sans Web Text、HarmonyOS Sans SC 和 Maple Mono NF CN，没有这些字体时会使用后备字体。
- 截图和测试使用独立的 DSH Web 0.2.2-rc.5、皮肤中心 0.4.22 和示例对话。其他版本或桌面端的布局可能不同。

样式和文档采用 [MIT 许可](LICENSE)。插画由 AI 生成。请一并保留[设计来源说明](THIRD-PARTY-NOTICES.md)与 [OnePage 许可](licenses/OnePage-MIT.txt)。
