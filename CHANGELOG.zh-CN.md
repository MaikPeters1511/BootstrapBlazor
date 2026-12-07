<h1 align="center">Bootstrap Blazor 组件库</h1>

<div align="center">
<h2>一套基于 Bootstrap 和 Blazor 的企业级组件库</h2>


[![Nuget](https://img.shields.io/nuget/v/BootstrapBlazor.svg?color=red&logo=nuget&logoColor=green)](https://www.nuget.org/packages/BootstrapBlazor/)
[![Nuget](https://img.shields.io/nuget/dt/BootstrapBlazor.svg?logo=nuget&logoColor=green)](https://www.nuget.org/packages/BootstrapBlazor/)
[![Commit Date](https://img.shields.io/github/last-commit/ArgoZhang/BootstrapBlazor/main.svg?logo=github&logoColor=green&label=commit)](https://github.com/ArgoZhang/BootstrapBlazor)

</div>

---

### 发布周期

- 主版本号：与 Microsoft .NET 主版本号一致
- 次版本号：每个月增加 1
- 修订版本号：每周一发布正式版

--- 

## Unreleased

### Features
* feat(Bootstrap): 更新 `bootstrap` 到 `v6.0.0-alpha.1` by @MaikPeters1511 in https://github.com/MaikPeters1511/BootstrapBlazor/pull/1
* feat(Bootstrap): 更新 `bootstrap` 到 `v6.0.0-alpha.2`
* fix(Tag): `Color` 重新生效，颜色与 `Alert` 一样来自 Bootstrap 6 的主题
* fix(Motronic): `info` 的文字和浅色背景改为与背景色一致的紫色（原为 Bootstrap 的青色）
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

## Release 2023-10-16 V7.11.1

### Bugs
* fix(MenuLink): 修复 `MenuLink` 地址为 `/` 时始终高亮问题 by @ray-gilbert in https://github.com/dotnetcore/BootstrapBlazor/pull/2204
* fix(CountUp): 修复不显示数字 `0` 问题 by @ArgoZhang in https://github.com/dotnetcore/BootstrapBlazor/pull/2236
* fix(Upload): 修复重新上传后无法预览问题 by @ArgoZhang in https://github.com/dotnetcore/BootstrapBlazor/pull/2240
* bug(Table): 修复固定表头模式下最后一列无法拖动调整宽度问题 by @ArgoZhang in https://github.com/dotnetcore/BootstrapBlazor/pull/2266

### Features
* feat(QueryPageOptions): 增加 `IsVirtualScroll` 参数用于判断是否为虚拟滚动请求数据 by @ArgoZhang in https://github.com/dotnetcore/BootstrapBlazor/pull/2211
* feat(Responsive): 增加 `ExtraExtraSmall` 阈值 `<375px` by @ArgoZhang in https://github.com/dotnetcore/BootstrapBlazor/pull/2215
* feat(Bootstrap): 更新 `bootstrap` 到 `v5.3.2` by @ArgoZhang in https://github.com/dotnetcore/BootstrapBlazor/pull/2217
* feat(DockView): 增加 `Reset` 实例方法用于重置布局 by @ArgoZhang in https://github.com/dotnetcore/BootstrapBlazor/pull/2220
* feat(Dock): 增加 `GetLayoutConfig` 实例方法用于服务器端获得当前布局 `json` 配置 by @ArgoZhang in https://github.com/dotnetcore/BootstrapBlazor/pull/2223
* feat(ColorPicker): 更新样式适配 `InputGroup` by @ArgoZhang in https://github.com/dotnetcore/BootstrapBlazor/pull/2226
* feat(Marquee): 新增 `Marquee` 滚动条幅组件 by @azlis in https://github.com/dotnetcore/BootstrapBlazor/pull/2225
* feat(Layout): 增加 `AllowDragTab` 参数用于控制多标签是否允许拖动功能 by @ArgoZhang in https://github.com/dotnetcore/BootstrapBlazor/pull/2230
* feat(MaterialDesign): 增加 `TableAdvancedSort` 图标 by @ArgoZhang in https://github.com/dotnetcore/BootstrapBlazor/pull/2238
* feat(BootstrapInputGroupLabel): 增加 `ShowRequiredMark` 参数用于控制是否显示必填标记符号 by @ArgoZhang in https://github.com/dotnetcore/BootstrapBlazor/pull/2242
* feat(Carousel): 增加 `PlayMode` 参数用于控制走马灯播放模式 by @ArgoZhang in https://github.com/dotnetcore/BootstrapBlazor/pull/2252
* feat(Chart): 增加 X 轴 Y 轴刻度等颜色设置 by @azlis in https://github.com/dotnetcore/BootstrapBlazor/pull/2248
* feat(Tooltip): 更新样式适配 `InputGroup` by @ArgoZhang in https://github.com/dotnetcore/BootstrapBlazor/pull/2254
* feat(Popover): 更新样式适配 `InputGroup` by @ArgoZhang in https://github.com/dotnetcore/BootstrapBlazor/pull/2256
* feat(Switch): 更新样式适配 `InputGroup` by @ArgoZhang in https://github.com/dotnetcore/BootstrapBlazor/pull/2259
* feat(Select): 增加 `GroupItemTemplate` 参数用于自定义分组项 `UI` by @ArgoZhang in https://github.com/dotnetcore/BootstrapBlazor/pull/2264
* feat(Stack): 新增布局组件 `Stack` 对应 `css` `flex` 布局 by @Vision-Zhang in https://github.com/dotnetcore/BootstrapBlazor/pull/2250
* feat(InputNumber): 增加全局配置用户设置全站 `<input type="number" />` 步长 by @ArgoZhang in https://github.com/dotnetcore/BootstrapBlazor/pull/2268

## New Contributors
* @ray-gilbert made their first contribution in https://github.com/dotnetcore/BootstrapBlazor/pull/2204

**Full Changelog**: https://github.com/dotnetcore/BootstrapBlazor/compare/v7.11.0...v7.11.1