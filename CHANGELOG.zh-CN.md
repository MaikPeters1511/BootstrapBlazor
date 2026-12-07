# 更新日志

最新发布说明及完整版本历史请查看：

- [GitHub Releases](https://github.com/dotnetcore/BootstrapBlazor/releases)
- [Gitee Releases](https://gitee.com/LongbowEnterprise/BootstrapBlazor/releases)

仓库内按版本整理的中英文发布说明位于 [`ChangeLogs/`](ChangeLogs/)。

[English](CHANGELOG.md)

## Unreleased

### Features
* feat(Bootstrap): 更新 `bootstrap` 到 `v6.0.0-alpha.1` by @MaikPeters1511 in https://github.com/MaikPeters1511/BootstrapBlazor/pull/1
* feat(Bootstrap): 更新 `bootstrap` 到 `v6.0.0-alpha.2`
* fix(Tag): `Color` 重新生效，颜色与 `Alert` 一样来自 Bootstrap 6 的主题
* fix(Motronic): `info` 的文字和浅色背景改为与背景色一致的紫色（原为 Bootstrap 的青色）
* chore: 合并 `dotnetcore/BootstrapBlazor` 主分支（11.2）到 Bootstrap 6 分支
* feat(Collapse): 新增参数 `IsAnimation`，设为 `false` 时面板立即展开和收起（Bootstrap 6 的 `collapse-instant`）
* feat(PasswordStrength): 新增基于 `bootstrap.Strength` 的 `PasswordStrength` 密码强度组件：四段条和文字显示密码输入框的强度（`InputId`、`MinLength`、`ShowText`、`OnStrengthChanged`）
* feat(Nav): 新增参数 `IsOverflow` 和 `OverflowText`：空间不足时放不下的导航项收进“更多”菜单（基于 Bootstrap 6 的 `NavOverflow`）
* feat(ScrollSpy): 新增基于 `bootstrap.ScrollSpy` 的 `ScrollSpy` 滚动监听组件：内容滚动时高亮导航中对应的链接（`Target`、`TopMargin`、`RootMargin`、`IsSmoothScroll`、`OnActivate`、`RefreshAsync`）
* feat(Input): `BootstrapInput`（及其子类）新增 `PrefixIcon`、`PrefixText`、`SuffixIcon`、`SuffixText`：在输入框前后放置图标或文字，基于 Bootstrap 6 的 `form-adorn`
* feat(Avatar): `Avatar` 新增 `Status`（状态点）、`Color` 和 `IsSubtle`；新增 `AvatarStack` 头像堆叠组件（基于 Bootstrap 6 的 `avatar-status`、`avatar-subtle`、`avatar-stack`）
* feat(Slider): `Slider` 使用 Bootstrap 6 的 `Range`（`div.form-range` 包裹 `input.form-range-input`），新增 `IsShowBubble`、`IsShowTicks` 和 `Color`
* docs(Demo): 新增“动效辅助类”示例页（`/motion-helpers`），演示 Bootstrap 6 的 `hover-lift`、`animation-shake`、`animation-pop`、`animation-none`、`transition-none`

### Breaking changes
* `BreakPoint` 枚举和 `Responsive` 组件的断点阈值与 Bootstrap 6 保持一致：`Large` 从 1024px 开始（原为 992px），`ExtraLarge` 从 1280px 开始（原为 1200px），`ExtraExtraLarge` 从 1536px 开始（原为 1400px）；`dialog-xxl` 的宽度不变
* 组件内部使用的间距类已按 Bootstrap 6 的 12 级间距刻度调整（`ms-3` 现为 0.5rem，原为 1rem），映射关系：`2` -> `3`、`3` -> `5`、`4` -> `7`、`5` -> `12`（`1` 不变），组件外观保持不变；您自己标记中的 `m*`、`p*`、`gap-*`、`g-*` 需要按同样方式调整
* Bootstrap 6 需要 Chrome 和 Edge 138、Firefox 147、Safari 26 及以上版本（macOS、iOS、iPadOS），不再提供回退、前缀或 polyfill；更旧的浏览器无法解析颜色，页面显示不正确
* Bootstrap 6 重命名了大量样式，按 Bootstrap 5 编写的代码需要调整（`btn-primary` -> `btn-solid theme-primary`，`text-danger` -> `fg-danger`，`col-sm-6` -> `sm:col-6`，`dropdown-menu` -> `menu`，`modal-body` -> `dialog-body`），详见 `README.zh-CN.md` 中的 “Bootstrap 版本” 章节
* Bootstrap 6.0.0-alpha.2：`.row` 使用 css `gap`，列不再有 gutter 内边距，行不再有负外边距（`g-*`、`gx-*`、`gy-*` 保持不变）。透明度工具类改名（`bg-20` -> `bg-opacity-20`，`fg`、`border`、`underline` 同理），`.chip-input` 和 `Chips` 插件由 `Combobox` 取代
* `Modal` 组件渲染为原生 `<dialog>` 元素
* `Menu`、`Drawer`、`Switch` / `NullSwitch` 以及 `Table` 的卡片视图的样式类名改为 `bb-menu`、`bb-drawer`、`bb-switch`（`bb-switch-core`、`bb-switch-label`）与 `bb-table-card`，因为 Bootstrap 6 自带了与旧类名同名的样式（[#1](https://github.com/MaikPeters1511/BootstrapBlazor/pull/1)、[#2](https://github.com/MaikPeters1511/BootstrapBlazor/pull/2)、[#3](https://github.com/MaikPeters1511/BootstrapBlazor/pull/3)）
* `InputUpload`：`BrowserButtonClass` 与 `DeleteButtonClass` 默认值改为 `btn-solid theme-primary` 与 `btn-solid theme-danger`
* 不再提供单独的 Bootstrap RTL 样式文件
* Bootstrap 6 使用级联层，未分层的样式总是优先；颜色工具类 `bg-*`、`border-*`、`fg-*` 以及间距、显示和可见性工具类（`m*-*`、`p*-*`、`d-*`、`visible`、`invisible`）与 Bootstrap 5 一样仍带有 `!important`，在自定义样式中覆盖它们同样需要 `!important`（[#2](https://github.com/MaikPeters1511/BootstrapBlazor/pull/2)、[#5](https://github.com/MaikPeters1511/BootstrapBlazor/pull/5)、[#6](https://github.com/MaikPeters1511/BootstrapBlazor/pull/6)）
* 按 Esc 键或点击背景关闭弹窗时现在也会调用 `OnClosingAsync`，返回 `false` 时弹窗保持打开（[#7](https://github.com/MaikPeters1511/BootstrapBlazor/pull/7)）
