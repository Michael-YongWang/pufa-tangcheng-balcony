# CLAUDE.md — 给后续会话的上下文

## 这个项目是什么

浦发唐城封阳台报价对比站。静态 GitHub Pages 网站，部署在 `index.html`，数据在 `data/*.json`。

- **目的**：把各家销售给的封阳台/封窗报价 PDF 拍平成一张可对比的表
- **用户**：浦发唐城三期/四期的业主邻居，主要在手机上看
- **核心要求**：
  1. 数据准确性优先——每个字段必须能回溯到 PDF 页码
  2. AI 整理免责声明必须在每页显著位置

## 技术栈（不要改）

- Alpine.js + Tailwind CSS，全部 CDN，**无构建步骤**
- 单页 `index.html` + hash 路由（`#/list`、`#/detail/:seriesId/:layoutId`、`#/compare?ids=...`）
- 数据：`data/phase-N.json`
- JSON 而非 YAML
- 不要引入 Node / Vite / Jekyll / Actions

## 数据模型

```
phase-N.json
├── phase: "三期" | "四期"
├── meta: { communityName, collectedAt }
└── brands: [
      { id, name, _source: { file, page }, series: [
          { id, name,
            spec: { profileGrade, wallThicknessMm, ... },
            specSource: { profileGrade: { file, page }, ... },
            quotes: [
              { layoutId, layoutLabel, glass, totalPrice,
                includes[], bonus, variantNote,
                _source, _priceAsOf }
            ],
            _confidence: "high" | "medium" | "low",
            _note: "..."
          }
      ]}
    ]
```

`data/index.json` 里维护 layoutId 字典——**新增户型时先在这里加 slug**，再在 quote 里引用。

## 录入新报价的流程（重要）

**铁律：PDF 中没明确写的字段，填 `null`。不猜测、不补全、不"合理推测"。**

### 第一轮：解析

1. 用户把 PDF 路径告诉你（PDF 在本地工作目录，不在 repo）
2. 用 Read tool 配 `pages` 参数分批读（一次最多 20 页）
3. 按 `data/schema.json` 输出 JSON 片段
4. 每个字段挂 `_source: { file: "xxx.pdf", page: 5 }`
5. 给 series 标 `_confidence`：
   - `high`：PDF 文字层清晰，关键字段全部对上
   - `medium`：部分字段从图片/表格里读出来，可能有偏差
   - `low`：PDF 损坏、PPTX 读不全、报价单缺失 → 必须明确告知用户

### 第二轮：自检（必做）

输出 JSON 后，**主动**回 PDF 对应页面，把以下关键字段逐项再核对一遍：

- 品牌名 / 型材系列名
- 铝棒牌号、壁厚
- 玻璃配置（厚度、间隔、Low-E、夹胶层数）
- 五金品牌
- 按户型总价（**这里最容易出错——表格 OCR 容易串行串列**）
- 质保年限
- 报价是否含拆旧/运输/吊装/安装

把发现的不一致或不确定列出来交用户审阅。**不要默默自动修正。**

### 第三轮：用户校对

把 JSON 片段交给用户，让他逐字段过一遍，再合并到 `phase-N.json` 的 `brands` 数组。

## 户型 slug 字典（已定义）

放在 `data/index.json` 的 `layouts` 字段：

- `112-flat` — 112/115 平面户型
- `112-L` — 112/115 L 转角
- `102-L` — 102 L 单转角
- `102-U` — 102 U 双转角
- `164-L` — 164 L 转角

新增前先看字典；如果是不同小区（如沪上木岛 PDF 是唐颐名邸的 96/106/108/124/133），用 `tangyi-NNN` 这种命名规则。

## 已知报价单缺失/不完整的情况

- **伊盾"双层中空"PDF**：仅产品规格，报价单缺失。`quotes` 暂时为空数组，`_note` 标注待索取。
- **沪上木岛**：PPTX 文件，Claude 可能读不全。如果读取失败，标 `_confidence: "low"` 并明确告知用户。

## 字段 → 中文显示名映射

UI 维护在 `index.html` 的 `LABELS` 对象里。新增 schema 字段时**同时**更新 LABELS。

## 免责声明

完整文案见 `README.md`。在以下位置必须出现：
- 列表页顶部 sticky banner（可折叠的一行警告 + 完整版）
- 详情页底部（完整版）
- 对比页底部（完整版）
- `<title>` 和 `<meta description>` 含"AI 整理"字样

修改 UI 时不要不小心删掉这些。
