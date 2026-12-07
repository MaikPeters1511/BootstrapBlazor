# Changelog

The latest release notes and complete version history are available on:

- [GitHub Releases](https://github.com/dotnetcore/BootstrapBlazor/releases)
- [Gitee Releases](https://gitee.com/LongbowEnterprise/BootstrapBlazor/releases)

Versioned English and Chinese release notes are available in [`ChangeLogs/`](ChangeLogs/).

[简体中文](CHANGELOG.zh-CN.md)

## Unreleased

### Features
* feat(Bootstrap): upgrade to v6.0.0-alpha.1 by @MaikPeters1511 in https://github.com/MaikPeters1511/BootstrapBlazor/pull/1
* feat(Bootstrap): upgrade to v6.0.0-alpha.2
* fix(Tag): `Color` shows again, the colors come from the theme of Bootstrap 6 like those of `Alert`
* fix(Motronic): the text and the subtle colors of `info` are purple like its background, they were the cyan of Bootstrap
* chore: merge `dotnetcore/BootstrapBlazor` main (11.2) into the Bootstrap 6 fork
* feat(Collapse): new parameter `IsAnimation`, `false` opens and closes the items without an animation (the `collapse-instant` of Bootstrap 6)
* feat(PasswordStrength): new `PasswordStrength` component based on `bootstrap.Strength`: four segments and a text show the strength of a password field (`InputId`, `MinLength`, `ShowText`, `OnStrengthChanged`)
* feat(Nav): new parameters `IsOverflow` and `OverflowText`: items that do not fit move into a "More" menu (based on the `NavOverflow` of Bootstrap 6)
* feat(ScrollSpy): new `ScrollSpy` component based on `bootstrap.ScrollSpy`: highlights the matching link of a navigation while the content scrolls (`Target`, `TopMargin`, `RootMargin`, `IsSmoothScroll`, `OnActivate`, `RefreshAsync`)
* feat(Input): `BootstrapInput` (and its subclasses) get `PrefixIcon`, `PrefixText`, `SuffixIcon` and `SuffixText`: an icon or text before or after the input, based on the `form-adorn` of Bootstrap 6
* feat(Avatar): `Avatar` gets `Status` (status dot), `Color` and `IsSubtle`; new `AvatarStack` component for overlapping avatars (based on the `avatar-status`, `avatar-subtle` and `avatar-stack` of Bootstrap 6)
* feat(Slider): `Slider` renders the `Range` of Bootstrap 6 (`div.form-range` around `input.form-range-input`) and gets `IsShowBubble`, `IsShowTicks` and `Color`
* docs(Demo): new page "Motion helpers" (`/motion-helpers`) for the Bootstrap 6 helper classes `hover-lift`, `animation-shake`, `animation-pop`, `animation-none` and `transition-none`

### Breaking changes
* The thresholds of `BreakPoint` and of the `Responsive` component follow Bootstrap 6: `Large` from 1024px (was 992px), `ExtraLarge` from 1280px (was 1200px) and `ExtraExtraLarge` from 1536px (was 1400px); the widths of `dialog-xxl` are unchanged
* The spacing classes of the components follow the new 12-step spacer scale of Bootstrap 6 (`ms-3` is 0.5rem now, was 1rem); the library maps its own usages with the official table `2` -> `3`, `3` -> `5`, `4` -> `7`, `5` -> `12` (`1` stays), so the components look as before. Your own markup with `m*`, `p*`, `gap-*` and `g-*` has to be mapped the same way
* Bootstrap 6 needs Chrome and Edge 138, Firefox 147 and Safari 26 or newer (macOS, iOS and iPadOS) and ships no fallbacks, prefixes or polyfills; older browsers do not resolve the colors and render the pages incorrectly
* Bootstrap 6 renamed many classes; markup written for Bootstrap 5 has to be updated (`btn-primary` -> `btn-solid theme-primary`, `text-danger` -> `fg-danger`, `col-sm-6` -> `sm:col-6`, `dropdown-menu` -> `menu`, `modal-body` -> `dialog-body`). See the "Bootstrap version" section in `README.md`
* Bootstrap 6.0.0-alpha.2: `.row` uses the css `gap`, columns have no gutter padding and rows no negative margins (`g-*`, `gx-*`, `gy-*` stay). The opacity utilities are renamed (`bg-20` -> `bg-opacity-20`, same for `fg`, `border`, `underline`), `.chip-input` and the `Chips` plugin are replaced by `Combobox`
* `Modal` renders a native `<dialog>` element
* `Menu`, `Drawer`, `Switch` / `NullSwitch` and the card view of `Table` use the classes `bb-menu`, `bb-drawer`, `bb-switch` (`bb-switch-core`, `bb-switch-label`) and `bb-table-card`, because Bootstrap 6 ships its own classes with the old names ([#1](https://github.com/MaikPeters1511/BootstrapBlazor/pull/1), [#2](https://github.com/MaikPeters1511/BootstrapBlazor/pull/2), [#3](https://github.com/MaikPeters1511/BootstrapBlazor/pull/3))
* `InputUpload`: the defaults of `BrowserButtonClass` and `DeleteButtonClass` are now `btn-solid theme-primary` and `btn-solid theme-danger`
* there is no separate Bootstrap RTL stylesheet any more
* Bootstrap 6 uses cascade layers, unlayered css always wins against it; the color utilities `bg-*`, `border-*` and `fg-*` and the spacing, display and visibility utilities (`m*-*`, `p*-*`, `d-*`, `visible`, `invisible`) are `!important` again like in Bootstrap 5 and overriding them in custom css needs `!important` ([#2](https://github.com/MaikPeters1511/BootstrapBlazor/pull/2), [#5](https://github.com/MaikPeters1511/BootstrapBlazor/pull/5), [#6](https://github.com/MaikPeters1511/BootstrapBlazor/pull/6))
* `OnClosingAsync` is also called when a dialog is closed with Escape or a click on the backdrop, and returning `false` keeps the dialog open ([#7](https://github.com/MaikPeters1511/BootstrapBlazor/pull/7))
