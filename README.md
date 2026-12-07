# Tern Chinese Plugin (`zh-cn`)

> [!NOTE]
> Tern 官方已自 **0.9.40** 起原生内置简体中文，但目前仍存在部分漏译、中英混排（如 `Files & Editor` 新页、百余项快捷键、部分说明与脚注），旧版汉化方式也容易在新旧版本间产生错位。
> 本插件会按 Tern 版本自动切换：**0.9.40+ 下只补全官方漏译与混排项，不覆盖原生已有中文；0.9.33–0.9.39 下保持完整全量汉化**。

[Tern](https://stencil.so/tern) 简体中文汉化与补全插件（`v0.5.0`，精确兼容 **Tern 0.9.33–0.9.37 / 0.9.38–0.9.39 / 0.9.40+**）。通过纯 CSS 结构特征自动区分版本，并附带交互式中文设置中心与快捷键管理。

A Simplified Chinese (`zh-CN`) localization & gap-completion plugin for [Tern](https://stencil.so/tern) (`v0.5.0`). Tern added native `zh-Hans` starting in **0.9.40**, though untranslated pages/strings and mixed-language hints remain. This plugin automatically adapts by version: acting as a surgical gap-filler on **0.9.40+** without overriding native Chinese, while preserving full 14-page localization for **0.9.33–0.9.39**.

![Tern 原生设置界面汉化效果](docs/preview.png)

---

## 核心特性 / Features

1. **三代版本自动隔离，精确兼容不错位（v0.5.0）**
   - **Tern `0.9.40+`（15 页设置 / 原生中文精准补全层）**：自动识别新增的 `Files & Editor` 第 4 项导航与 9 页签命令面板，**完全跳过旧版覆盖规则**，只精准补译官方 `zh-Hans` 词库遗漏与中英混排部分：
     - 完整补全 `Files & Editor`（`文件与编辑器`）侧栏、标题、`文件面板` / `阅读与显示`（Markdown 打开方式、行号、代码/文本自动折行）及外部编辑器说明与脚注；
     - 补全 `常规`（打开链接说明、自动更新说明与脚注、omp / ovnfs / ABKit 说明）、`外观`（布局/标签栏说明、小组件栏样式 4 按钮、Markdown 标题自动按钮）、`终端`（原生输入框说明与脚注、`安全` 权限按钮）、`数据库`（只读快捷键说明、`添加…` 按钮）、`会话 / 主机 / 高级` 遗漏副标题与中英混排脚注；
     - 补全 `键盘` 页漏译的 **100+ 条快捷键名称**（`编辑器` 58 项、`Git` 28 项、`数据库` 最近项 18 项及新增的跨会话查找窗格 / 浏览器前进后退 / 屏幕共享全屏等）；
     - `window.luau` 自动检测 `tern.i18n`：在 `0.9.40+` 原生中文下只补全官方缺失的新命令，不再重复刷屏；英文系统首次安装可一键或自动开启原生简体中文。
   - **Tern `0.9.38–0.9.39`（14 页全量汉化 + 48 组分节脚注）**：完整适配重组后的常规/外观页、`max-width: 60ch/66ch` 防竖排与抗升级防空白架构，以及三端跨平台锚点。
   - **Tern `0.9.33–0.9.37`（14 页旧布局精确兼容）**：通过结构特征区分旧版独立 `Shell` 节与位于 S2 首行的 `外观模式`，老版本同样零错位。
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
