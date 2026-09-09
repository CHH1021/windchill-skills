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

🔴 **CHECKPOINT · 🛑 STOP**：上列有任一未知 → 只提问，不扫描、不改文件。「快点做」不豁免。

### Step 1 — 盘点现有 XML（先展示给用户）

扫描并**在回复中完整列出**（中文标注），未展示盘点结果前不要改文件：

1. `custom-actions.xml` / `custom-actionModels.xml` 入口及其 `<include>`
2. `codebase/config/actions/ext/{company}/` 下全部 actions / actionmodels
3. 每个文件内的组件：
   - **actions**：`objecttype` → `action`（中文说明、url/processor/filter）
   - **actionmodels**：`model` → 子项（`action` / `submodel`，中文说明）
4. 标出哪些是**可组合组件**（自定义组件库里的 model），哪些是**外部挂载点**（OOTB model，只应放 `<submodel>`）

输出格式严格按 [inventory.md](inventory.md)。

🔴 **CHECKPOINT · 🛑 STOP**：盘点结果未在回复中按 inventory.md 列出前，禁止改 actions / actionmodels / RB / JSP / Filter。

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

🔴 **CHECKPOINT · 🛑 STOP**：选型（A/B/C/D）与挂载方案未在回复中说明前，禁止进入 Step 3 改文件。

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

推荐路径（按项目已有命名适配）：

`codebase/config/actions/ext/{company}/Ext-customComponents-actionModels.xml`

若项目已有组件库/子菜单汇总文件，优先在此扩展；否则新建上述文件并在 actionModels 入口 include。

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

新增/调整按钮时优先改组件库；挂载点只增减 `<submodel>`。

### 命名建议

- 组件 model：`ext_{domain}_{group}_actions`
- 子菜单组合：`{biz}_submenu`
- 每个 `<model>` / `<action>` 上方必须有中文注释
- 具体命名跟随**当前项目**已有风格，不要引入其他项目的名字

---

## 关键规则

1. **`type` = `objecttype name`**：`<action name="{actionName}" type="{objecttype}"/>`
2. **RB key**：`{objecttype}.{actionName}.description|title|tooltip|moreurlinfo`（可选 `.icon`）
3. **JSP url**：与项目一致，优先 `/netmarkets/jsp/ext/{company}/...`
4. **Filter**：`includeFilter name` = xconf `selector`；改后 `xconfmanager -p` + 重启
5. 不用 legacy `enabledAction`/`validateAction`；用 Filter + Processor
6. **自定义按钮禁止直接写进 OOTB actionModel**；必须进组件库再用 submodel 引用

---

## 不要做（黑名单）

- 未按 inventory.md 列出盘点就改 XML / RB / JSP
- 在 OOTB 或业务挂载点直接写 `<action name="…" type="ext…">`
- 用 legacy `enabledAction` / `validateAction` 代替 Filter + Processor
- 把其他项目的 objecttype / model / 包名抄进当前工程
- Filter 只写 ENABLED 空 stub，却声称已做管理员或组权限
- 新建 actions / actionmodels 文件却不 include 到 `custom-actions.xml` / `custom-actionModels.xml`

---

## 失败模式（必须按表执行）

| 触发条件 | 一线修复 | 仍失败兜底 |
|----------|----------|------------|
| 需求含「快点做 / 先改再说」且未完成 Step 0–1 | 先补问缺项，并按 [inventory.md](inventory.md) 输出中文盘点；说明未盘点易挂错 model / 重复定义 | 用户仍拒绝盘点 → 中止改文件，只给选型 A–D 与文件清单草稿 |
| 用户要求在 OOTB / 业务挂载点直接加 `<action type="ext…">` | 拒绝散落；改为：定义 action → 放入组件库 model → 挂载点只写 `<submodel>` | 用户坚持改 OOTB model → 不改该 XML，只回复原则 2–3 与 ❌ 对照 |
| 按钮不显示 | 检查 action 是否已写入组件库 model，以及外部挂载点是否引用该 `<submodel>` | 仍不显示 → 核对 custom-actions/actionModels 的 include 链、objecttype/action 名、RB key，再刷新/重启 |
| Filter 不生效（`includeFilter name` ≠ xconf `selector`，或未传播） | 两者写成同一字符串；执行 `xconfmanager -p` + 重启 | 无 Filter xconf 入口 → 按 [templates.md](templates.md) 新建并 include。管理员组：复用项目已有 AdminFilter selector，禁止只写 ENABLED 空 stub 却声称已限权 |
| RB 文案缺失或 key 对不上 | 按 `{objecttype}.{actionName}.description\|title\|tooltip` 补 RB / RB_zh_CN | 仍无文案 → 核对 objecttype/action 大小写后重部 |
| 盘点扫描为空或找不到 `custom-actions.xml` | 问清 Windchill 工程根后再扫；禁止拿其他项目 XML 顶替 | 用户给不出工程根 → 中止改文件，只输出盘点模板与待填路径 |

---

## 参考

- [templates.md](templates.md) — XML / RB / Filter 模板  
- [inventory.md](inventory.md) — 盘点输出格式（占位模板，内容来自实时扫描） 
