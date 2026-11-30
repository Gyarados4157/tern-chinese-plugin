# Tern Chinese Plugin (`zh-cn`)

[Tern](https://stencil.so/tern) 简体中文汉化插件（`v0.4.4`，完整适配 **Tern 0.9.39+**）— **全面汉化原生设置弹窗（分类、标题、说明文案、分节补充脚注、分段选项、操作按钮与提示文案）、命令面板与标签栏**，并向命令面板注入全部 **248 项内置动作中文直达命令**，附带覆盖 **344 项设置的交互式中文设置中心**与**中文快捷键管理**。

A Simplified Chinese (`zh-CN`) localization plugin for [Tern](https://stencil.so/tern) (`v0.4.4`, aligned with **Tern 0.9.39+**) that translates the native Settings dialog (sidebar, all 14 pages, descriptions, section footnotes, hints, segmented options, and action buttons), Command Palette scope tabs & footer, and tab-bar buttons via CSS, alongside an interactive Chinese Settings Center, Keybind Manager, and Chinese Command Menu.

![Tern 原生设置界面汉化效果](docs/preview.png)

---

## 核心特性 / Features

1. **原生设置弹窗全量汉化（v0.4.4 适配 Tern 0.9.39+，含分节脚注与三端跨平台对齐）**
   - **分节补充脚注与跨平台专属项补齐（v0.4.4）**：保留并逐条汉化全部 14 个设置页的分节补充脚注（`.pf-fn > p`），针对 Windows / Linux / macOS 不同平台下脚注条数差异做首尾锚点防错位；补齐 Git 仓库条件分组（`Git-flow 初始化`、`大文件存储 LFS`、`稀疏检出`）以及 macOS 专属项（`快捷键 › 修饰键 / 安全键盘输入`、`常规 › macOS 权限`、`外观 › 字体加粗平滑`）。
   - **修复 0.9.39 竖排换行与抗升级防空白（v0.4.3）**：针对 Tern 0.9.39 新增 `.pf-lbl > .h { max-width: 60ch }` 与 `font-size: 0` 叠加导致 `60ch = 0px` 单字竖排问题，重置宿主 `max-width: none` 并在伪元素上恢复宽度上限；同时将 `font-size: 0` 精准收敛到已映射选择器上，未来新版新增或动态生成的设置项自动保留原生英文显示，彻底告别升级后“空白行”。
   - **同步对齐 0.9.39 新布局与新特性**：适配「常规」页合并后的 `标签与分屏`（含 `新分屏块放置位置`、`焦点移出标签边缘时` 三态选项）与「外观」页重组后的 `配色主题`、`字体与文本`（含 `响铃波纹动效`、`复古显像管关机动画`）、`界面风格`（含 `停靠栏 Dock` 布局、`平铺下横向滑动切标签`、`液态玻璃` 材质）及 `程序原生界面`（含 `对话内容列宽`、`欢迎页开场动效`）。
   - **渲染性能优化**：合并公共伪元素排版规则、收敛 `:has()` 与直接子代选择器作用域，并在 `.pf-row` 中跳过快捷键列表（`.pf-key`），大幅降低设置页切换与滚动样式重算开销。
   - 汉化左侧导航栏全部 14 个分类（常规、智能体、外观、终端、命令镜头、数据库、笔记本、Carly 助手、快捷键、Git、插件、会话、主机、高级）。
   - 汉化右侧 14 个设置页的**标题、说明文案、提示信息、分段选项按钮与操作按钮**，同时保留动态信息（如当前版本号、当前绘制设备、当前会话统计、已安装插件名称与远程主机名称）；连接远程主机时汉化 `客户端 / 远程主机`（`At client / At host`）作用域切换按钮。
   - **跨平台防错位**：针对 Windows / macOS / Linux 不同平台下的设置项差异（如 Windows 无 `Browser` 与 `Three-finger swipes`、无/有 `Global hotkeys`、`Desktop integration`、`Middle-click paste`、`Thicken text`、`System title bar` / `System traffic lights`）采用结构特征与前后兄弟锚点定位，搜索设置时自动退出分类作用域。
2. **命令面板 & 标签栏汉化**
   - 汉化命令面板全部 8 个作用域页签（`全部 / 命令 / 文件 / 搜索 / 分支 / 提交 / 会话 / 主机`）与底栏提示（`↑ ↓ 选择`、`↵ 执行`、`esc 关闭`）及标签栏按钮文字（`新建标签页`、`文件`）。
   - 原生命令面板直接注册全部 **248 项内置命令中文入口** + 插件自带快捷命令，直接输入中文即可搜索触发。
3. **独立中文设置中心 & 快捷键管理（344 项配置 + 248 项功能）**
   - 在命令面板搜索 **`中文设置中心`** 或 **`中文菜单：全部功能…`** 即可打开带完整中文说明的独立交互面板：
     - 支持中英文关键词检索、仅看已修改项、一键恢复默认值；
     - 所有开关/枚举/主题/数值/JSON 修改均实时写入 `settings.json`；
     - 如习惯使用独立中文设置中心替代原生设置，可在面板顶栏开启 **「接管 Ctrl+,」**。

---

## 安装与更新 / Installation

在本地安装了 Tern 的终端中运行（或直接在 `Settings › Plugins › Install…` 填入 `github.com/maosasagawa/tern-chinese-plugin`）：

```bash
# 安装
tern plugin install github.com/maosasagawa/tern-chinese-plugin
tern plugin reload

# 从旧版本强制更新到最新
tern plugin install github.com/maosasagawa/tern-chinese-plugin --force
tern plugin reload
```

卸载：

```bash
tern plugin remove zh-cn
```

## License

[MIT](./LICENSE)
