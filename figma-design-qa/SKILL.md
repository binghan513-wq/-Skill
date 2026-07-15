---
name: figma-design-qa
description: "Use this skill for a design QA / acceptance walkthrough (走查/验收/还原度/design QA) that compares a live client build against Figma design specs. Triggers: '走查', '设计走查', '验收', '还原度', '对比设计稿和线上', 'Figma 走查报告', 'design QA', 'compare design vs live'. Both the design mockups AND the live client screenshots live inside the SAME Figma file, paired by naming convention OR by visual matching. Produces a self-contained HTML report: overview dashboard, per-screen side-by-side images with numbered annotation boxes, and a findings table graded by four severity levels (阻塞/严重/一般/优化). Design-side values are read as ground truth (tokens); live-side values are estimated from the bitmap screenshot with a stated confidence — never fabricate precise numbers."
disable-model-invocation: false
---

# Figma 设计走查 / 验收还原度检查（Design QA → HTML 报告）

在项目验收阶段，把**线上客户端的真实样子**与 **Figma 设计稿**逐屏对比，走查还原问题，产出一份**自包含 HTML 报告**图文并茂地讲清楚给研发。

设计约束：
- 设计稿与线上客户端截图**都在同一个 Figma 文件里**，走查是"Figma 内左右对比"，**不接** Playwright / 线上环境。
- 线上侧是**位图截图**：只能拿像素、拿不到 computed style。因此**设计侧取程序化真值**（token：hex/字号/间距/圆角），**线上侧只能从图上估并标注置信度**。
- 两侧靠**命名约定**或**视觉配对**（帧名是通用命名如 `Frame 21xxx` / `image 97xxx` 时，命名配对会失败，必须退到视觉配对）。
- 严重度用**四级**：阻塞 / 严重 / 一般 / 优化（另可用「通过」标记复核后确认符合设计的项）。

## 铁律（MUST / MUST NOT）

- 你 MUST 逐 frame / 逐 section 调 `get_metadata`，MUST NOT 对整页大节点一次性拉取——整页节点会撑爆传输（实测可达 140 万字符导致连接中断）。
- 你 MUST 让设计值来自程序化真值（`get_variable_defs` / `get_metadata`）。
- 你 MUST NOT 让 LLM 从截图"猜"精确颜色/字号当成真值；线上值 MUST 标注 `confidence`，MUST NOT 编造精确数字。
- 你 MUST 在配对完成后输出配对表并**暂停**让用户确认后再继续——配对是地基，错了整份报告白跑。
- 你 MUST NOT 做整图像素 diff（视口/缩放不一致会误报）——只做语义级逐项比对。
- 生成报告后你 MUST 用 `node --check` 校验注入后的渲染脚本语法通过**才交付**，MUST NOT 只凭"应该好了"。

## 输入

- Figma 文件 URL 或 `fileKey`，以及走查页面/区域的 `node-id`。
- 哪个区块是设计稿、哪个是研发实现（用户指明，或按命名/视觉判断）。

## 工作流

### Step 1 — 配对（地基）
1. 对目标区块**逐 frame / section** 调 `get_metadata`（不要一次拉整页）。若命名通用无法配对，各取一张 section 概览 `get_screenshot`，按功能视觉配对。
2. 输出**配对表**（Markdown：屏名｜设计 node-id｜线上 node-id｜置信度），**暂停**让用户确认/修正后再继续。

### Step 2 — 逐屏取数
- 设计侧：`get_screenshot` + `get_variable_defs`（hex/字号/间距/圆角）+ `get_metadata`（尺寸/层级）。
- 线上侧：`get_screenshot`。
- 两侧 PNG 用返回 URL `curl` 下载后转 **base64**（报告要自包含、离线可开；截图 URL 会过期）。

### Step 3 — 比对（六类，逐项过）
参照 `references/checklist.md`，每项产出一条 finding（字段见下方数据模型）。

### Step 4 — 生成报告（稳注入 + 语法校验）
- 把 findings + 每屏 base64 图组装成 `data` 对象。
- 用 `assets/report-template.html`，把占位符 `__QA_DATA__` 替换为 `json.dumps(data, ensure_ascii=False).replace("<","\\u003c")`。**数据放进 `<script type="application/json">` 标签，绝不拼进可执行 JS**（拼进 JS 曾导致重复注入/解构报错/黑屏）。
- 用 `node --check` 抽出的渲染脚本，语法通过后再写到 `./figma-design-qa-report/report-YYYYMMDD.html` 并打开。

## 错误恢复
- URL 无 `node-id` → 让用户给带节点链接，MUST NOT 猜或传空 `nodeId`。
- `get_metadata` / `get_screenshot` 超时或节点过大 → 退到更小子节点/单画板重试。
- 生成报告黑屏 → 先 `node --check` 定位语法错，再修；数据一律走 JSON 标签，不要拼进脚本。

## 数据模型（注入模板的 JSON）
```json
{
  "meta": { "title": "悟空安全 V1.0 走查", "date": "2026-07-13", "fileKey": "..." },
  "screens": [
    { "id": "s1", "name": "首页",
      "designImg": "data:image/png;base64,...",
      "liveImg": "data:image/png;base64,..." }
  ],
  "findings": [
    { "id": 1, "screenId": "s1", "category": "颜色", "severity": "严重",
      "designValue": "#1A73E8", "liveValue": "≈#2B7CF0", "confidence": "中",
      "suggestion": "主按钮背景应使用 token color/primary (#1A73E8)",
      "side": "live", "bbox": { "x": 0.12, "y": 0.34, "w": 0.30, "h": 0.08 } }
  ]
}
```
`side` 为 `design` 或 `live`，决定编号红框叠在哪张图上；`bbox` 为归一化 0–1 坐标。
