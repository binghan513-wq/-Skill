# 设计稿 ↔ 代码 六类比对清单

每一类都要产出：**设计值（token 真值）↔ 代码值（实际字面值 + `file:line`）↔ token 落地判定 ↔ 状态**。
双侧都能取到精确值 → 不用 confidence。静态读不出的动态值 → `status=需人工确认`，绝不编造。

通用取值方法：
- **设计侧**：`get_variable_defs`(颜色/字号/间距/圆角 token)、`get_metadata`(尺寸/层级/自动布局)、`get_context_for_code_connect`(组件 props/variants)。
- **代码侧**：`get_code_connect_map` 拿到 `codeConnectSrc` 后 `Read` 该文件；`Grep` 组件名/类名定位样式。CSS 变量 / tailwind token **必须解析到定义**（`var(--x)` 回查 `:root`/theme 文件；tailwind 类回查 `tailwind.config`）。
- **token 落地**：代码用了变量（`var(--x)`/`theme()`/tailwind token）记 `用token`；硬编字面值记 `硬编`；用了变量但变量值和设计不符记 `token值不符`。

---

## 1. 颜色
- 设计：`get_variable_defs` 取 fill/text/border/background 的 hex 或颜色 token（含透明度，如 `#472511cc`）。
- 代码怎么取：
  - Tailwind：`bg-*` / `text-*` / `border-*` 类 → 回查 `tailwind.config` 的 `theme.colors` 拿字面值。
  - CSS Modules / 普通 CSS：`color` / `background(-color)` / `border-color` 的值。
  - styled-components：模板字符串里的颜色，或 `props.theme.*` → 回查 theme 定义。
  - 内联 `style={{color:...}}`。
- 比：hex 是否一致（大小写、透明度都要对）；再比 token 落地（是硬编 `#fcbf57` 还是 `var(--button-default)`）。

## 2. 字体
- 设计：family / 字号 / 字重 / 行高 / 字间距 token（如 PingFang SC 14 Regular 行高22；标题 DingTalk JinBuTi 30）。
- 代码怎么取：`font-family` / `font-size` / `font-weight` / `line-height` / `letter-spacing`，或 tailwind `text-*` `font-*` `leading-*` `tracking-*`（回查 config）。
- 比：逐属性对齐；注意行高在设计里常是紧排（100）。

## 3. 布局间距
- 设计：`get_metadata` 读自动布局的 padding / itemSpacing(gap) / 相邻 margin / cornerRadius。
- 代码怎么取：`padding` / `margin` / `gap` / `border-radius`，或 tailwind `p-*` `m-*` `gap-*` `rounded-*`（回查 config 的 spacing 刻度）。
- 比：数值是否对齐设计的 4/8 栅格；tailwind 刻度换算成 px 再比。

## 4. 尺寸
- 设计：`get_metadata` 的 width / height / 约束（固定/hug/fill）。
- 代码怎么取：显式 `width`/`height`/`min-*`/`max-*`，或 tailwind `w-*` `h-*`；flex 的 `flex-1`/`flex-none` 对应 fill/hug。
- 比：显式尺寸是否一致；约束语义（hug↔auto、fill↔flex-1）是否对应。

## 5. 文案
- 设计：节点文本真值。
- 代码怎么取：JSX/模板字面量，或 i18n key 对应的文案（`t('...')` → 回查语言包）。
- 查：错别字（如设计里「系统内寸占用」应为「内存」）、占位残留、截断、多语言缺失、与设计文案不一致。

## 6. 组件状态
- 设计：`get_context_for_code_connect` 拿 variants（默认/hover/选中/禁用/空态/加载）。
- 代码怎么取：props/条件类/`:hover`/`disabled`/`aria-*`/状态分支，核对每个设计态是否都实现。
- 查：禁用态是否置灰不可点（常见漏：0 值时按钮仍高亮可点）、hover/选中样式是否缺失、空态/加载态是否实现。
