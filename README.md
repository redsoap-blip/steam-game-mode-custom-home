# steam-game-mode-custom-home

一组面向 Steam 游戏模式 / 大屏幕模式的独立 CSS Loader 小主题。每个主题只做一件事，装好后会作为独立条目出现在 CSS Loader 的主题列表里，用条目自带的开关启用或停用。

[English README](README.en.md)

## 主题列表

| 主题 | 作用 | 版本 |
| --- | --- | --- |
| [tvdeck Home Bundle](tvdeck%20Home%20Bundle/) | 合并 tvdeck Focus Effect、全局圆角（含尺寸与可选 Card Lift）、Recent Games At Bottom、Titles Above Cards、Hide Friends Playing 与 Transparent Play Bar，并提供明亮背景、焦点效果、圆角尺寸、播放按钮分离、呼出菜单样式/背景、主菜单/QAM 面板透明度与主菜单/QAM 暗化/模糊/面板模糊开关。 | 1.3.36 |
| [Clean Gameview C](Clean%20Gameview%20C/) | 清理游戏内界面：调整播放栏、游戏头图与 Logo，可切换播放栏样式、对齐方式，并可选显示 Steam Cloud 标识。 | 1.7.3 |

> **Home Card Lift 已移除**：独立的 Home Card Lift 主题已并入 `tvdeck Home Bundle` 的 **Card Lift** 选项，其目录与独立发布包均已从本仓库移除；升级时请删除 `~/homebrew/themes/` 下旧的 `Home Card Lift` 文件夹。

> **注意**：`tvdeck Home Bundle` 开启后会隐藏 Recent Games 下方的整个 Home tabs 内容区——原本那排「最近已在此设备上更新」等 shelf 会被整体移除，所以不会再从卡片下面透出或叠在一起。关掉主题即可恢复。

## 安装

### 用 Release 里的 zip（推荐）

1. 从[最新 Release](../../releases/latest) 下载对应主题的 zip。
2. 在 CSS Loader（Decky 插件）里打开 **Themes** → **Install from file**，选择该 zip。
3. 主题会以独立条目出现在列表里并带开关，打开即可。

### 手动安装

把主题目录（例如 `tvdeck Home Bundle/`）整个复制到 Steam Deck 的 `~/homebrew/themes/`，然后重新加载 CSS Loader。每个含 `theme.json` 的目录都会成为列表中的一个独立主题。

## Credits

这些主题派生自 **tvdeck**（https://github.com/redsoap-blip/tvdeck），而 tvdeck 又派生自 K€YOZ 的 **tvOS Deck**（https://github.com/zoyekerako/tvos-deck），两者均以 MIT 协议发布。上游版权声明完整保留在 [LICENSE](LICENSE) 中。

`tvdeck Home Bundle` 用到的隐藏 tab 规则沿用了 [No Home Tabs by Sims](https://deckthemes.com/themes/view?themeId=1f13929d-cb5b-4ab9-985f-a69504e055fe) 的做法，那是 2023 年发布的第三方 DeckThemes 主题，并非本仓库作者发布。

`Clean Gameview C` 基于 [Clean Gameview by SuchMeme](https://deckthemes.com/themes/view?themeId=a9776f60-2724-4ff0-824b-e1f82a04688e)，那是第三方 DeckThemes 主题，并非本仓库作者发布。

本项目还参考了 [Switch Like Home by Sims](https://deckthemes.com/themes/view?themeId=9ac2bf60-66c5-4f50-aa6b-f897465ba328)（v1.4，2024 年）与 [No Friend Playing Icon by Luna-Terra](https://deckthemes.com/themes/view?themeId=88363437-0fc3-44f7-9ae4-0ced63893aca)（2025 年），两者同为第三方 DeckThemes 主题，均非本仓库作者发布。

## License

MIT，见 [LICENSE](LICENSE)。
