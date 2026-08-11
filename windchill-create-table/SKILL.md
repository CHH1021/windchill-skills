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

未知则先问再动手：

- 表格中文标题、列（标准属性 / IBA / 系统列）
- 行对象类型与数据查询方式
- 页面上下文：业务对象本身 / 流程任务 WorkItem（需从 PBO 解析）
- 是否行内按钮；若有：目标 URL/JSP、弹窗尺寸还是新标签
- 是否现在挂 actionmodel（可由用户自挂）

### Step 1 — 盘点项目约定

扫描后按现有风格落地（不引入异项目命名）：

1. `custom-actions.xml` / `custom-actionModels.xml` 的 include
2. 同模块已有 actions、RB
3. 已有 Builder 与 JSP 路径习惯
4. DataUtility 的 xconf 入口

### Step 2 — 落地清单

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

### Step 3 — 实现要点

#### Builder

- ID：`ext.{company}.{module}.builder.{Builder}`
- `table.setTypes(...)` 与 `{RowType}` 一致
- 新列易被视图缓存藏掉时：`table.setConfigurable(false)`
- 需详情跳转的列：`column.setInfoPageLink(true)`
- WorkItem 上下文：`pageOid` → `WorkItem.getPrimaryBusinessObject()` → 业务对象；同时兼容直接打开业务对象

#### 行内按钮（推荐）

- 不要用 `nmActions` + `setActionModel` 作为可见按钮方案
- `DefaultDataUtility` 返回 `PushButton`：
  - `URLFactory.getHREF({TargetJsp}, params, true)` 拼 URL
  - 弹窗：`window.open(url, '{PopupName}', 'height=...,width=...,...')` + `return false`
  - xconf：`DataUtility` service，selector = DU_ID

#### Action / JSP

- action：`windowType="page"`，url 指向 JSP
- JSP：`begin_comp.jspf` / `end_comp.jspf` + `mvc:getComponentURL`

#### 收尾（rule）

- Java：类/方法 Javadoc（`@author`、`@date`、`@param`/`@return` 含类型）
- 文档：根目录 `*项目分析文档.md` 同步定制点与变更记录

### Step 4 — 部署提醒

1. 编译部署 class  
2. 改了 xconf → `xconfmanager -p` + 重启 MethodServer  
3. 改了 actions → 刷新/重启使 action 生效  

---

## 常见坑

| 现象 | 原因 / 处理 |
|------|-------------|
| 表格数据为空 | 上下文是 WorkItem 却当业务对象取；改为 PBO 解析 |
| 行按钮不显示 | 用了 `nmActions`；改 PushButton DataUtility |
| 新列偶发消失 | `setConfigurable(true)` + 旧视图；改为 `false` 或重置视图 |
| DataUtility 不生效 | 未 xconf 注册或未 `xconfmanager -p` |
| 新开标签而非弹窗 | `window.open` 用了 `_blank`；改为命名窗体 + height/width |

---

## 参考

- 代码模板：[templates.md](templates.md)
- 关联：`windchill-create-button`、用户级 `windchill-core` / `windchill-java`
