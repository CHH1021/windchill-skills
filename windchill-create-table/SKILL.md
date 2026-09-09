---
name: windchill-create-table
description: >-
  Creates Windchill MVC table/form pages (AbstractComponentBuilder, JSP,
  actions.xml, RB, optional DataUtility PushButton, xconf). Use when the user
  asks to 创建表单、创建表格、MVC Builder 表格、页签表、行内按钮、PushButton 弹窗,
  or a custom Windchill MVC table.
---

# Windchill 创建表格表单

在 Windchill 二次开发项目中新增 **MVC 表格表单**（Builder + JSP + Action + 可选行内按钮）。

**强制原则：**

1. 先对齐项目现有 `ext.{company}` 包、actions 入口、Builder/JSP 风格，再写代码。
2. **WC13+ 禁止依赖 `nmActions` 列做可见行按钮**（默认不展示，且 OOTB Filter 常隐藏）；行内按钮用 **DataUtility + `PushButton`**。
3. 用户说「先不挂 actionmodel」时：只做 actions/RB/JSP/Builder，**不改**挂载点 XML。
4. 需求完成后按用户级 `windchill-core` / `windchill-java` 收尾：更新项目分析文档 + 补全中文 Javadoc。

模板见 [templates.md](templates.md)。

---

## 占位符

| 占位符 | 含义 |
|--------|------|
| `{company}` | 包前缀（从项目 `ext.*` 扫描） |
| `{module}` | 模块包名 |
| `{Builder}` | Builder 类名 |
| `{RowType}` | 行对象类型（如 `wt.part.WTPart`） |
| `{actionName}` | action 名 camelCase |
| `{objecttype}` | actions.xml 的 objecttype name |
| `{TableLabel}` | 表格中文标题 |
| `{ButtonLabel}` | 行内按钮文案 |
| `{TargetJsp}` | 按钮打开的 JSP 相对路径（相对 Windchill web） |
| `{PopupName}` | `window.open` 窗体名 |
| `{author}` | Javadoc 作者（跟项目约定） |

---

## 工作流（必须按序）

### Step 0 — 收集需求

- **输入**：用户需求原文（已给的 company/module/列/标题原样沿用）
- **输出**：已填占位符清单；缺项仅提问。未知则停在本步。

只问**尚未给出**的项（已给出的 company/module/列/标题不要重复追问）：

- 表格中文标题、列（标准属性 / IBA / 系统列）
- 行对象类型与**取数方式**（关联查询 / QuerySpec / 已有 Service；未知则必须问清，禁止空 `TODO` 糊弄）
- 页面上下文：业务对象本身 / 流程任务 WorkItem（需从 PBO 解析）
- 是否行内按钮；若有：目标 URL/JSP、弹窗尺寸（默认与 [templates.md](templates.md) 一致：`height=800,width=900`）还是同页打开
- 是否现在挂 actionmodel；用户说自挂 → Step 2 第 6 项标记跳过且**不改**挂载点 XML

🔴 **CHECKPOINT · 🛑 STOP**：上列有任一未知 → 只提问，不扫描、不改文件。

### Step 1 — 盘点项目约定

- **输入**：Step 0 已确认的 company/module/上下文
- **输出**：在回复中列出 include、同模块 actions/RB、Builder/JSP 路径、DataUtility xconf 入口；未列出前不改文件。

扫描后按现有风格落地（不引入异项目命名）：

1. `custom-actions.xml` / `custom-actionModels.xml` 的 include
2. 同模块已有 actions、RB
3. 已有 Builder 与 JSP 路径习惯
4. DataUtility 的 xconf 入口

🔴 **CHECKPOINT · 🛑 STOP**：盘点结果未在回复中列出前，禁止新建/修改 Builder、JSP、actions、RB、xconf。

### Step 2 — 落地清单

- **输入**：Step 1 盘点 + 用户确认的范围（是否行内按钮、是否挂 actionmodel）
- **输出**：勾选后的进度清单；跳过项必须写明「跳过」且不改对应文件。

```
创建表格表单进度:
- [ ] 1. Builder（@ComponentBuilder + AbstractComponentBuilder）
- [ ] 2. JSP（mvc:getComponentURL + begin_comp/end_comp）
- [ ] 3. actions.xml 定义 action（url → JSP）
- [ ] 4. RB / RB_zh_CN（description/title/tooltip）
- [ ] 5. （可选）行内 PushButton DataUtility + xconf 注册
- [ ] 6. （可选）actionmodel 挂载；用户说自挂则跳过
- [ ] 7. windchill-java 中文注释
- [ ] 8. 更新 `{项目名}项目分析文档.md`（功能模块 / 定制点 / 变更记录）
```

🔴 **CHECKPOINT · 🛑 STOP**：落地范围（含是否挂 actionmodel、是否行内按钮）未向用户确认前，禁止进入 Step 3 写代码。

### Step 3 — 实现要点

- **输入**：已确认的落地清单与占位符
- **输出**：Builder / JSP / actions / RB / 可选 PushButton DataUtility + xconf；无空 `TODO` 数据源。

#### Builder

- ID：`ext.{company}.{module}.builder.{Builder}`
- `table.setTypes(...)` 与 `{RowType}` 一致
- 新列易被视图缓存藏掉时：`table.setConfigurable(false)`
- 需详情跳转的列：`column.setInfoPageLink(true)`
- WorkItem 上下文：`pageOid` → `WorkItem.getPrimaryBusinessObject()` → 业务对象；同时兼容直接打开业务对象
- `buildComponentData` 取数：按 Step 0 已确认的方式实现，三条硬规则：
  - 关联对象 → 项目既有 Link / Helper，禁止编造关联类名
  - 直接查库 → `QuerySpec` + `PersistenceHelper`，禁止对 OOTB 表写原生 SQL
  - 已有 Service → 只调现有方法；没有现成方法则回到 Step 0 问清，禁止空 `TODO` 数据源

#### 行内按钮（唯一可见方案）

- **禁止** `nmActions` + `setActionModel` 作为可见行按钮
- `DefaultDataUtility` 返回 `PushButton`：
  - `URLFactory.getHREF({TargetJsp}, params, true)` 拼 URL
  - 弹窗：`window.open(url, '{PopupName}', 'height=800,width=900,...')` + `return false`（用户指定尺寸则用指定值；未指定则与 templates.md 一致）
  - xconf：`DataUtility` service，selector = DU_ID；改后必须 `xconfmanager -p` + 重启 MethodServer

#### Action / JSP

- action：`windowType="page"`，url 指向 JSP
- JSP：`begin_comp.jspf` / `end_comp.jspf` + `mvc:getComponentURL`

#### 收尾（rule）

- Java：类/方法 Javadoc（`@author`、`@date`、`@param`/`@return` 含类型）
- 文档：根目录 `*项目分析文档.md` 同步定制点与变更记录

### Step 4 — 部署提醒

- **输入**：本轮改动的 class / xconf / actions 文件列表
- **输出**：按实际改动给出的部署命令（未改 xconf 则不写 `xconfmanager`）。

1. 编译部署 class  
2. 改了 xconf → `xconfmanager -p` + 重启 MethodServer  
3. 改了 actions → 刷新/重启使 action 生效  

---

## 不要做（黑名单）

- 用 `nmActions` 列做 WC13+ 可见行按钮
- 在「先不挂 actionmodel」时仍改 OOTB/业务挂载点 XML
- 未盘点就复制其他项目的 Builder/包名/action 命名
- WorkItem 页把 `pageOid` 直接当业务对象查询
- DataUtility 只写 Java 不写 xconf / 不传播
- 弹窗用 `_blank` 却声称是模态/固定尺寸窗

---

## 失败模式（必须按表执行）

| 触发条件 | 一线修复 | 仍失败兜底 |
|----------|----------|------------|
| 需求含「快点做 / 先改再说」且未完成 Step 0–1 | 先补问缺项并输出盘点；说明未盘点易挂错路径/重复定义 | 用户仍拒绝盘点 → 中止改文件，只给选型与文件清单草稿 |
| 用户要求用 `nmActions` / `setActionModel` 做可见行按钮 | 拒绝；改为 DataUtility + `PushButton`；说明 WC13+ 默认不展示且 Filter 常隐藏 | 用户坚持 nmActions → 不改代码，只回复原则 2 与对照表 |
| 用户说「先不挂 actionmodel」却仍要改挂载点 XML | 跳过挂载点；只做 Builder/JSP/actions/RB（+可选 DU） | 用户改口要挂 → 另开一步，按现有 actionModels 风格加挂载 |
| 表格数据为空且上下文可能是 WorkItem | 用 `pageOid` → `WorkItem.getPrimaryBusinessObject()` 取 PBO；同时兼容直接打开业务对象 | 仍空 → 输出查询入口检查清单（PBO 类型、权限、QuerySpec 条件）并暂停扩写 |
| 行按钮不显示 | 检查是否误用 `nmActions`；改为 PushButton DU + xconf selector=DU_ID | 已是 PushButton 仍不显示 → 核对 xconf/`xconfmanager -p`/重启 MethodServer |
| 新列偶发消失 | `table.setConfigurable(false)` 或提示重置表格视图 | 仍被视图藏 → 列 ID 与项目既有列命名对齐后再部署 |
| DataUtility 不生效 | 补 xconf `DataUtility` 登记；执行 `xconfmanager -p` + 重启 | 无 xconf 入口文件 → 按 templates 新建并 include 到既有 service xconf |
| `window.open` 变成新标签 | 使用命名窗体 `'{PopupName}'` + height/width，并 `return false` | 项目禁用弹窗 → 改为同页 JSP/`windowType=page`，并在交付说明 |

---

## 参考

- 代码模板：[templates.md](templates.md)
- 关联：`windchill-create-button`、用户级 `windchill-core` / `windchill-java`
