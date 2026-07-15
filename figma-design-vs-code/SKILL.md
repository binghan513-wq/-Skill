---
name: figma-design-vs-code
description: "Use this skill for a design-to-code walkthrough (设计稿对比代码/设计走查代码/代码还原度/Code Connect 走查/design vs code/design to code review) that compares Figma design specs against the actual front-end source code (React/Vue). Triggers: '设计稿对比代码', '设计走查代码', '代码还原度', 'Code Connect 走查', 'design vs code', 'design to code review', '对比设计稿和代码'. Unlike the screenshot-based design QA, BOTH sides yield exact values: design-side token truths (hex/font/spacing/radius from get_variable_defs) and code-side actual values read from source (Read/Grep) with file:line. Pairing is anchored on Figma Code Connect (get_code_connect_map). Adds a dimension the screenshot flow cannot check: token landing consistency (does code use var(--token)/tailwind token, or a hardcoded literal). Produces a self-contained HTML value-comparison report grouped by component."
disable-model-invocation: false
---

# Figma 设计稿 ↔ 前端代码 对比走查（Design vs Code → HTML 报告）

把 **Figma 设计稿的 token 真值**与**前端代码里的实际样式值**逐组件精确对照，产出一份**自包含 HTML 报告**：设计值 / 代码值 / token 落地 / `file:line` / 修复建议的值级对照表 + 看板 + 筛选。

与截图版 `figma-design-qa` 的本质区别：
- 截图版实现侧是**位图**，只能从图上估、标 `confidence`。
- 本 skill 实现侧是**源码**，能取到**精确值**（CSS/样式/组件属性）。因此比对升级为三元精确对照：**设计 token 真值 ↔ 代码实际值 ↔ `file:line`**，**不再用置信度**。
- 新增一个截图版没有的维度——**token 落地一致性**：代码是硬编字面值 `#fcbf57`，还是用了 `var(--button-default)` / tailwind token。

设计约束：
- 技术栈：**Web 前端 React / Vue**。
- 配对地基：**Figma Code Connect 优先**（`get_code_connect_map` 拿 node → 代码组件 `src`+`name`），未命中再退建议 / 手动。
- 报告形态：**值级对照表为主**，不把代码跑起来渲染像素并排。
- 严重度四级：阻塞 / 严重 / 一般 / 优化（另可用「通过」标记复核后确认一致的项）。

## 铁律（MUST / MUST NOT）

- 配对 MUST 优先 `get_code_connect_map`；未命中用 `get_code_connect_suggestions` / 让用户指认 / 手动，MUST 输出配对表并**暂停**让用户确认后再继续——配对是地基，错了整份报告白跑。
- 你 MUST 逐 frame / 逐 section 调 `get_metadata`，MUST NOT 对整页大节点一次性拉取——整页节点会撑爆传输（实测可达 140 万字符导致连接中断）。
- 设计值 MUST 来自程序化真值（`get_variable_defs` / `get_metadata`）。
- 代码值 MUST 来自实际源码（`Read` / `Grep`）并给 `file:line`；MUST NOT 猜。CSS 变量 / token MUST 解析到定义（在 theme/tokens/variables/tailwind.config 里查到字面值再比）。
- 静态读不出的运行时动态值 MUST 标 `status=需人工确认`，MUST NOT 编造。
- MUST NOT 修改研发代码——只读比对。
- 生成报告后你 MUST 用 `node --check` 校验注入后的渲染脚本语法通过**才交付**，MUST NOT 只凭"应该好了"。

## 输入

- Figma 文件 URL 或 `fileKey`，以及走查区域的 `node-id`。
- 前端代码仓库根路径；可选框架提示（React / Vue）。

## 工作流

### Step 1 — 配对（地基，Code Connect 优先）
1. 对目标区块**逐 frame** 调 `get_metadata`（不要一次拉整页），拿到组件节点清单。
2. 对每个组件节点 `get_code_connect_map` → 拿 `codeConnectSrc`(代码路径) + `codeConnectName`，命中即权威配对。
3. 未命中：`get_code_connect_suggestions` 取建议，或让用户指认；再不行退到按组件名 / 路径关键词匹配。
4. 输出**配对表**（组件/屏名｜设计 `node-id`｜代码组件 `src:name`｜配对来源 CodeConnect/建议/手动｜置信度），**暂停**让用户确认/修正后再继续。

### Step 2 — 逐组件取数
- **设计侧真值**：`get_variable_defs`（hex/字号/间距/圆角 token）+ `get_metadata`（尺寸/层级）+ `get_context_for_code_connect`（组件 props/variants 结构，用于对齐状态维度）。
- **代码侧真值**：`Read` / `Grep` 映射到的组件文件，抽取**实际样式值**，覆盖 React/Vue 常见写法：Tailwind class（回查 `tailwind.config`）、CSS Modules、styled-components、内联 `style`、CSS 变量。**CSS 变量 / token MUST 解析到定义**再比。记录 `file:line`。
- **token 落地判定**：代码用了 token 变量（`var(--x)` / `theme()` / tailwind token）还是硬编字面值 → 生成 `tokenUsage`（用token / 硬编 / token值不符）。

### Step 3 — 比对（六类，逐项过，双侧精确）
参照 `references/checklist.md`，每条产出一条 finding（字段见下方数据模型）。双侧都精确 → **不用 confidence**；遇到运行时动态计算、静态读不出的值，`status` 标 **"需人工确认"**，MUST NOT 编造。

### Step 4 — 生成报告（值级对照表 + 稳注入 + 语法校验）
- 把 findings + 组件清单组装成 `data` 对象。
- 用 `assets/report-template.html`，把占位符 `__QA_DATA__` 替换为 `json.dumps(data, ensure_ascii=False).replace("<","\\u003c")`。**数据放进 `<script type="application/json">` 标签，绝不拼进可执行 JS**（拼进 JS 曾导致重复注入/解构报错/黑屏）。
- 用 `node --check` 抽出的渲染脚本，语法通过后再写到 `./figma-design-vs-code-report/report-YYYYMMDD.html` 并打开。

## 错误恢复
- URL 无 `node-id` → 让用户给带节点链接，MUST NOT 猜或传空 `nodeId`。
- `get_code_connect_map` 未命中 → 退 `get_code_connect_suggestions` / 手动指认，别硬配。
- `get_metadata` 超时或节点过大 → 退到更小子节点/单画板重试。
- CSS 变量查不到定义 → 标 `status=需人工确认`，别拿变量名当值比。
- 生成报告黑屏 → 先 `node --check` 定位语法错，再修；数据一律走 JSON 标签，不要拼进脚本。

## 数据模型（注入模板的 JSON）
```json
{
  "meta": { "title": "…设计↔代码对比", "date": "2026-07-15", "fileKey": "…", "repo": "…" },
  "components": [
    { "id": "c1", "name": "PrimaryButton", "nodeId": "7425:34199",
      "codeSrc": "src/components/Button/index.tsx", "codeName": "Button",
      "designThumb": "data:image/png;base64,…(可选)" }
  ],
  "findings": [
    { "id": 1, "componentId": "c1", "category": "颜色", "severity": "严重",
      "designValue": "button-default #fcbf57",
      "codeValue": "#FCC059", "tokenUsage": "硬编(未用 var(--button-default))",
      "status": "不符", "codeRef": "src/components/Button/index.tsx:42",
      "suggestion": "改用 token 变量 var(--button-default)，值对齐 #fcbf57" }
  ]
}
```
`category` 六类：颜色 / 字体 / 布局间距 / 尺寸 / 文案 / 组件状态。
`tokenUsage` 取值：`用token…` / `硬编…` / `token值不符…`（前缀决定报告里的着色）。
`status` 取值：一致 / 不符 / 缺失 / 需人工确认。
