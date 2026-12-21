# Cloud Fleece · 云绒

A light and dark theme for DeepSeek Harness. Cream, ribbon blue and blush give way to violet and warm starlight. A little clay companion greets you above the composer, then keeps you company in the sidebar.

**[Download Cloud Fleece 1.0.0](https://github.com/zeusxx/dsh-cloud-fleece/releases/download/v1.0.0/cloud-fleece-1.0.0.zip)** · [中文说明](README.zh-CN.md) · [Changelog](CHANGELOG.md) · [Credits](THIRD-PARTY-NOTICES.md)

| Light · A quiet nap | Dark · Waiting with a star |
| --- | --- |
| ![Light welcome screen](preview/light.png) | ![Dark welcome screen](preview/welcome-dark.png) |
| **Light · Waking up** | **Dark · Listening to you** |
| ![Light conversation with the figurine rubbing her eyes](preview/conversation-light.png) | ![Dark conversation with the figurine resting her cheeks in her hands](preview/dark.png) |

## Installation

1. Enable Skin Center in DSH. Download and extract the linked `cloud-fleece-1.0.0.zip`. GitHub's automatic source archives use a different folder name.
2. Place the entire `cloud-fleece` folder under `skins` in your active DSH configuration directory. Check for `skins/cloud-fleece/skin.json`. If replacing an older copy, back it up outside `skins` first.
3. Refresh DSH. In Settings → Web Extensions → Skins, choose Cloud Fleece (云绒), try it on, then apply it if you like. To switch back, select your previous skin.

## Display and compatibility

- Color mode and font sizes follow DSH. The sidebar illustration yields to your conversations and hides when 88 px or less remain. It also hides below a window width of 720 px. The welcome illustration hides below a window height of 540 px.
- All artwork loads locally. The theme includes no scripts, plugins or font files. It prefers Anthropic Sans Web Text, HarmonyOS Sans SC and Maple Mono NF CN, with local fallbacks.
- Tested with DSH Web 0.2.2-rc.5 and Skin Center 0.4.22. Screenshots use an isolated workspace and sample messages. Layouts may vary on desktop or other builds.

Styles and documentation are [MIT licensed](LICENSE). The illustrations were generated with AI. Please retain the [credits and notices](THIRD-PARTY-NOTICES.md) and [OnePage license](licenses/OnePage-MIT.txt).
