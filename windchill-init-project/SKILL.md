---
name: windchill-init-project
description: >-
  Scaffolds a minimal Windchill customization project (no business code) with
  object-centric src packages (part/bom/doc/epm/change/promotion/baseline),
  Ant build, actions/xconf stubs, RESTEasy (JAX-RS) via rest_service.xconf,
  WTObjectUtil, Hutool jar + DbPoolUtil, deploy commands, and a project folder
  guide. Use when initializing a new Windchill project, creating a bare
  PLM定制骨架, or when the user asks to 初始化 Windchill 项目.
---

# Windchill 初始化项目骨架

生成**无业务实现**的二次开发工程：以 Windchill 对象为主的 `src` 包结构、构建与配置、RESTEasy（JAX-RS）、基础工具类、Hutool 连接池。

- 模板：[templates.md](templates.md)、[wtobject-util.md](wtobject-util.md)、[db-pool-util.md](db-pool-util.md)
- **src 结构（对象向）**：[src-structure.md](src-structure.md)
- 文档：[structure-doc.md](structure-doc.md)

---

## 强制原则

1. **零业务实现**：只建对象向包结构 + 通用基础类；空目录用 `.gitkeep`，不写业务逻辑。
2. **src 只建对象包**：按 [src-structure.md](src-structure.md) 仅创建 `part`/`bom`/`doc`/`epm`/`changeNotice`/`promotionRequest`/`baseline`/`common`；**不创建** workflow、integration、migration、demo、`mvc` 等。
3. **可部署**：生成后按输出命令即可 `ant` + `xconfmanager` + 重启。
4. **RESTEasy 必注册**：提供 JAX-RS 资源示例，并在 `rest_service.xconf` 登记；**不生成** Spring `custom.xml` / `@RestController` / HelloController。
5. **命令必输出**：回复中完整列出部署命令（含 `declarations.xconf` 片段）。
6. **文档必生成**：根目录 `项目文件夹介绍.md`。
7. **文案中性**：不得出现具体客户/项目名称、业务系统名或源工程痕迹。

---

## 占位符（先问再生成）

| 占位符 | 含义 | 示例 |
|--------|------|------|
| `{ProjectName}` | 工程目录/显示名 | `demo_plm_dev_1.0` |
| `{company}` | 包名前缀（小写） | `demo` |
| `{ArchivePrefix}` | 打包 zip 前缀 | `DemoPLM` |
| `{targetDir}` | 生成路径（绝对路径） | 用户指定 |
| `{wcVersion}` | Windchill 版本（文档） | `13.1.2.0` |

🔴 **CHECKPOINT · 🛑 STOP**：`{ProjectName}` / `{company}` / `{targetDir}` 任一未知 → 只提问，不创建目录、不写文件。

---

## 工作流

```
初始化进度:
- [ ] 1. 收集占位符
- [ ] 2. 创建工程根目录与 codebase/db/bin/wtCustom
- [ ] 3. 按 src-structure.md 创建对象向 src/ext/{company} 树（空目录 .gitkeep）
- [ ] 4. 写入基础 Java / build / actions / xconf / RESTEasy / db.setting
- [ ] 5. 复制 hutool-all-5.8.41.jar
- [ ] 6. 写入 项目文件夹介绍.md
- [ ] 7. 向用户输出完整执行命令
```

### Step 0 — 收集占位符

- **输入**：用户给的工程名、包名、生成路径、可选 ArchivePrefix / wcVersion
- **输出**：规范化五元组。`{company}` 转全小写；`{ArchivePrefix}` 未给则用 `{company}` 的 PascalCase；`{wcVersion}` 未给则 `13.1.2.0`。缺 `{ProjectName}` / `{company}` / `{targetDir}` 则停在本步（见检查点）。

### Step 1 — 工程根与 codebase

```
{ProjectName}/
├── build.xml
├── README.md
├── 项目文件夹介绍.md
├── src/ext/{company}/          ← 见 Step 2
├── codebase/
│   ├── config/actions/custom-actions.xml
│   ├── config/actions/custom-actionModels.xml
│   ├── config/actions/ext/{company}/Ext-customComponents-actionModels.xml
│   ├── ext/{company}/config/functions_service.xconf
│   ├── ext/{company}/config/listener_service.xconf
│   ├── ext/{company}/config/rest_service.xconf
│   ├── ext/{company}/config/db.setting
│   ├── netmarkets/jsp/ext/{company}/.gitkeep
│   └── WEB-INF/lib/hutool-all-5.8.41.jar
├── db/.gitkeep
├── bin/.gitkeep
└── wtCustom/.gitkeep
```

不要创建：业务 JSP/SQL/jar、`.idea`、`codebase/config/mvc/`（含 custom.xml）、OOTB `mvc.xml` 副本。

🔴 **CHECKPOINT · 🛑 STOP**：回复中未列出规范化后的 `{company}`（小写）和将写入的 `{targetDir}` 前，禁止创建目录或写文件。

### Step 2 — 创建对象向 src 结构（必须）

严格按 [src-structure.md](src-structure.md)：

- **创建**：`common`、`part`、`bom`、`doc`、`epm`、`changeNotice`、`promotionRequest`、`baseline`
- **不创建**：`mvc`、`workflow`、`changeReview`、`integration`、`migration`、`sys`、`demo`、`lab`、`queue`、根级 `listener`/`filter` 等
- 空叶子目录写 `.gitkeep`；有模板的路径写 Java

抽查：`part`、`doc`、`epm`、`bom`、`common/rest` 存在；且不存在 `mvc`、`workflow`、`integration`。

### Step 3 — 写入文件

按 [templates.md](templates.md) / [wtobject-util.md](wtobject-util.md) / [db-pool-util.md](db-pool-util.md) / [src-structure.md](src-structure.md)：

- actions / actionModels / xconf / `build.xml`（**无** `config/mvc/custom.xml`）
- `AdminFilter`、`Result`、`WTObjectUtil`、`DbPoolUtil`、`db.setting`
- `Comm`、`DBConnConstants`、`DataSourceConfig`
- `HelloResource`（RESTEasy）+ 在 `rest_service.xconf` **启用**登记

提醒用户按环境修改 `db.setting` 的 url/user/pass。

### Step 4 — 复制 Hutool（必须）

| 源 | 目标 |
|----|------|
| 本 Skill `assets/hutool-all-5.8.41.jar` | `{ProjectName}/codebase/WEB-INF/lib/hutool-all-5.8.41.jar` |

复制失败则中止（见失败模式表，不交付缺 jar 的半成品）。

### Step 5 — 文档

按 [structure-doc.md](structure-doc.md) 生成 `项目文件夹介绍.md`。

### Step 6 — 输出执行命令

```text
========== 部署命令（Windchill Shell）==========

# 1) 将工程放到部署目录
# 建立目录 %WT_HOME%\deploy，把 {ProjectName} 内容解压/复制到该目录

# 2) 编译部署
cd /d %WT_HOME%\deploy
ant all

# 3) 资源打入 jar
cd /d %WT_HOME%
ant -f codebase/MakeJar.xml

# 4) 首次部署：编辑 %WT_HOME%\declarations.xconf
# 在 </Configuration> 之前加入：
<!-- custom config start -->
<ConfigurationRef xlink:href="codebase/ext/{company}/config/functions_service.xconf"/>
<ConfigurationRef xlink:href="codebase/ext/{company}/config/listener_service.xconf"/>
<ConfigurationRef xlink:href="codebase/ext/{company}/config/rest_service.xconf"/>
<!-- custom config end -->

# 5) 传播 xconf
xconfmanager -p

# 6) 重启
windchill stop
windchill start

# 7) 验证 RESTEasy（登录后，路径以环境 REST 前缀为准）:
#    .../servlet/rest/api/ext/{company}/hello

# 常用增量命令
ant fc
ant javac
ant xconf
ant resourcebuild
==============================================
```

---

## 失败模式（必须按表执行）

| 触发条件 | 一线修复 | 仍失败兜底 |
|----------|----------|------------|
| `{company}` 含大写、空格或非法包名字符 | 规范为全小写（`DemoCorp` → `democorp`），生成前列出规范化结果 | 用户坚持非法包名 → 中止生成 |
| `{targetDir}` 不存在 | 创建该绝对路径后再写文件 | 无写权限 / 创建失败 → 中止并报告路径 |
| 占位符未齐（缺 `ProjectName` / `company` / `targetDir`） | 只提问，不写文件。`ArchivePrefix` 未给则用 `{company}` 的 PascalCase；`wcVersion` 未给则文档写 `13.1.2.0` 并标明可改 | 用户拒给 `targetDir` → 中止 |
| 用户要求业务 Service / Spring MVC / `@RestController` / `HelloController` / `src/.../mvc` | 仍只生成骨架；拒绝业务类与 Spring MVC；指向 RESTEasy `HelloResource` + `rest_service.xconf` | 用户坚持加业务代码 → 不写这些文件，只回复「明确排除」 |
| 用户要求创建 `mvc` / `workflow` / `integration` 等横切包 | 拒绝；只建 [src-structure.md](src-structure.md) 所列对象包 | 用户坚持 → 不创建这些目录 |
| Hutool jar 复制失败 | 中止后续步骤；报告源 `assets/hutool-all-5.8.41.jar` 与目标 `codebase/WEB-INF/lib/` | 不把缺 jar 的工程当交付完成，也不输出部署命令充完结 |
| 写入 Java / xconf / 文档失败 | 中止并列出已写 / 未写文件 | 不输出部署命令假装成功 |

---

## 明确排除

- Spring MVC 注册与测试（`custom.xml`、`@RestController`、`HelloController`、`src/.../mvc`）
- 业务实现类、客户集成逻辑、厂商 SDK
- 环境账号/密码/服务器地址
- 其他 `ext.*` 旁路包（只生成 `{company}`）

---

## 交付检查

- [ ] 对象向包齐全（part/bom/doc/epm/changeNotice/promotionRequest/baseline/common）
- [ ] 无 `mvc` 包、无 `config/mvc/custom.xml`
- [ ] 含 `HelloResource` 且已在 `rest_service.xconf` 登记
- [ ] `WTObjectUtil` / `DbPoolUtil` / Hutool jar / xconf 齐全
- [ ] `项目文件夹介绍.md` 已生成
- [ ] 回复已输出部署命令
- [ ] 无具体项目/客户特色文案

## 参考

- [src-structure.md](src-structure.md)
- [templates.md](templates.md)
- [wtobject-util.md](wtobject-util.md)
- [db-pool-util.md](db-pool-util.md)
- [structure-doc.md](structure-doc.md)
- [assets/hutool-all-5.8.41.jar](assets/hutool-all-5.8.41.jar)
