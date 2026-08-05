---
name: windchill-create-button
description: >-
  Creates Windchill custom UI buttons/actions (actions.xml, actionmodels.xml,
  resource bundles, JSP, FormProcessor, SimpleValidationFilter). Use when the
  user asks to add a Windchill button, action, menu item, toolbar action,
  wizard entry, or custom-actions / actionmodels configuration.
---

# Windchill 创建按钮

在 Windchill 二次开发项目中新增 UI 按钮。

**强制原则：**

1. 使用前先盘点现有 XML，列出文件与内部组件，并标注中文。
2. 自定义按钮的 actionModel **只写在** 可组合的自定义组件库文件中。
3. OOTB / 业务挂载点 **只引用** `<submodel>`，不直接散落自定义 `<action type="ext…">`。

模板见 [templates.md](templates.md)；盘点输出格式见 [inventory.md](inventory.md)。

---

## 占位符

- `{company}`：公司/项目包名前缀（从现有 `ext.*` 包扫描得出）
- `{objecttype}`：自定义 objecttype 名
- `{actionName}`：按钮 action 名（camelCase）
- `{Module}` / `{module}`：模块名
- `{componentModel}`：可组合组件 model 名
- `{hostModel}`：外部挂载点 model 名

---

## 工作流（必须按序）

### Step 0 — 收集需求

问清（未知则先问再动手）：

- 按钮中文名 / 英文名
- 出现位置（部件详情 / 子菜单 / Header / 表格工具栏…）
- 类型：JSP 弹窗 / Wizard+Processor / 覆盖 OOTB
- 是否要 Filter（组权限、管理员等）

🔴 **CHECKPOINT · 🛑 STOP**：四项有任一未知 → 只提问，不扫描、不改文件。

### Step 1 — 盘点现有 XML（先展示给用户）

扫描并**在回复中完整列出**（中文标注），未展示盘点结果前不要改文件：

1. `custom-actions.xml` / `custom-actionModels.xml` 入口及其 `<include>`
2. `codebase/config/actions/ext/{company}/` 下全部 actions / actionmodels
3. 每个文件内的组件：
   - **actions**：`objecttype` → `action`（中文说明、url/processor/filter）
   - **actionmodels**：`model` → 子项（`action` / `submodel`，中文说明）
4. 标出哪些是**可组合组件**（自定义组件库里的 model），哪些是**外部挂载点**（OOTB model，只应放 `<submodel>`）

输出格式严格按 [inventory.md](inventory.md)。

🔴 **CHECKPOINT · 🛑 STOP**：盘点结果未在回复中完整展示前，禁止改任何 XML/RB/JSP/Java。

### Step 2 — 选型与挂载方案

| 类型 | 何时用 | 写哪里 |
|------|--------|--------|
| A. JSP 弹窗 | 工具页/简单页 | actions + 组件库 model + RB + JSP |
| B. Wizard + Processor | 向导提交 | A + FormProcessor |
| C. 覆盖 OOTB | 替换标准动作 | 同名 objecttype/action，换 class/url |
| D. 仅改位置 | action 已存在 | 只改组件库组合，或外部挂载点加/换 submodel |

挂载规则：

```
定义 action（actions.xml）
    ↓
放入自定义组件 model（组件库 actionModels）← 可自由组合 action
    ↓
外部挂载点只写 <submodel name="组件名"/>     ← 解耦
```

🔴 **CHECKPOINT · 🛑 STOP**：选型（A/B/C/D）与挂载方案未向用户说明前，禁止进入 Step 3 改文件。

### Step 3 — 落地清单

```
新增按钮进度:
- [ ] 1. 已向用户展示 XML 盘点（含中文）
- [ ] 2. 定义/复用 action（Ext-*-actions.xml）
- [ ] 3. 新 actions 文件 → include 到 custom-actions.xml
- [ ] 4. 将按钮放入自定义组件库 actionModel（禁止直接塞进 OOTB model）
- [ ] 5. 需要新组件组时新建 <model>；需要新组合时新建组合 model 或调整现有组件
- [ ] 6. 外部挂载点仅增加/调整 <submodel>
- [ ] 7. RB + RB_zh_CN
- [ ] 8. JSP / Processor / Filter（按选型）
- [ ] 9. 部署提醒
```

### Step 4 — 交付

简短列出：改动文件、组件 model 名、外部挂载的 submodel、部署注意点。不要扩写无关功能。

---

## 解耦架构（自定义组件库）

### 组件库文件（按钮 actionModel 唯一归属）

组件库路径（按项目已有命名适配）：

`codebase/config/actions/ext/{company}/Ext-customComponents-actionModels.xml`

盘点若已存在组件库/子菜单汇总文件 → 只在该文件扩展；不存在 → 新建上述文件，并在 `custom-actionModels.xml`（或项目入口）加 `<include>`，且排在引用方之前。

组件库内只放两类 model：

| 种类 | 含义 |
|------|------|
| 原子/功能组 | 一组相关按钮，供多处引用 |
| 组合菜单 | 拼装多个功能组或 action，作为子菜单展示 |

### 外部挂载点（只调用组件）

```xml
<!-- ✅ 正确：外部只引用组件 -->
<submodel name="{componentModel}"/>

<!-- ❌ 禁止：在 OOTB / 业务挂载点里直接散落自定义 action -->
<action name="{actionName}" type="{objecttype}"/>
```

新增/调整按钮时只改组件库里的 action 归属；外部挂载点只增减 `<submodel>`。

### 命名规则

- 组件 model：`ext_{domain}_{group}_actions`
- 子菜单组合：`{biz}_submenu`
- 每个 `<model>` / `<action>` 上方必须有中文注释
- 命名必须跟随**当前项目**已有风格；禁止引入其他项目的名字

---

## 关键规则

1. **`type` = `objecttype name`**：`<action name="{actionName}" type="{objecttype}"/>`
2. **RB key**：`{objecttype}.{actionName}.description|title|tooltip|moreurlinfo`（可选 `.icon`）
3. **JSP url**：写成 `/netmarkets/jsp/ext/{company}/{module}/{actionName}/...`；若项目已有不同前缀，与现有 JSP 路径对齐后写入
4. **Filter**：`includeFilter name` 与 xconf `selector` 必须同一字符串；类按 [templates.md](templates.md) §6；改后执行 `xconfmanager -p` 并重启
5. **管理员 / 组权限 Filter**：在 `preValidateAction` 中校验当前用户；管理员用站点管理员判断（或项目已有 Admin 工具类）；指定组则查组名/DN，失败返回 `DISABLED`。禁止只生成空 `ENABLED` 桩却声称已做权限控制
6. 不用 legacy `enabledAction`/`validateAction`；用 Filter + Processor
7. **自定义按钮禁止直接写进 OOTB actionModel**；必须进组件库再用 submodel 引用

---

## 失败模式（必须按表执行）

| 触发条件 | 一线修复 | 仍失败兜底 |
|----------|----------|------------|
| 需求含「快点做 / 先改再说」且未完成 Step 1 | 先输出盘点；说明未盘点改文件会导致挂错 model | 用户仍拒绝盘点 → 中止改文件，只给选型与挂载方案草稿 |
| 用户要求在 OOTB/业务挂载点直接写 `<action type="ext…">` | 拒绝散落；改为：组件库加 action → 挂载点只加 `<submodel>` | 用户坚持散落 → 不改 XML，回复解耦架构对照（✅/❌） |
| 盘点扫描不到 `custom-actions.xml` / `ext/{company}` | 扩大搜索：`**/actions/**/*.xml`、`**/actionmodels*.xml`；列出候选路径问用户 | 仍无结果 → 中止落地，请用户给出工程根或 actions 目录 |
| `{company}` / 组件库文件不唯一或不存在 | 展示候选；优先已有组件库；无则新建 `Ext-customComponents-actionModels.xml` 并 include | 用户不选 → 中止写入，保留盘点结果 |
| action 已定义但按钮不显示 | 检查：①组件库是否含该 action ②挂载点是否有对应 `<submodel>` ③ RB key 是否匹配 | 三项皆有仍不显示 → 输出部署清单：`xconfmanager -p` + 清缓存/重启 |
| Filter `includeFilter name` ≠ xconf `selector` | 对齐二者为同一字符串；改 xconf 后提醒 `xconfmanager -p` + 重启 | 无 xconf 条目 → 按 templates 新建 Filter 登记，再部署 |
| RB key 与 objecttype/action 不一致 | 按 `{objecttype}.{actionName}.description\|title\|tooltip` 重写 RB / RB_zh_CN | 多语言缺文件 → 先补齐成对 RB，再交付 |
| 选型 D（仅改位置）但用户同时要求新业务逻辑 | 拆开：本轮只做挂载/submodel；新逻辑另开需求走选型 A/B | 用户坚持一次做完 → 先完成 D，再单列 A/B 清单待确认 |

---

## 参考

- [templates.md](templates.md) — XML / RB / Filter 模板  
- [inventory.md](inventory.md) — 盘点输出格式（占位模板，内容来自实时扫描） 
