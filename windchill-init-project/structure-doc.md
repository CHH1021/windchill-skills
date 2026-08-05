# 项目文件夹介绍.md 生成模板

Agent 必须把下列内容写入目标工程根目录的 `项目文件夹介绍.md`，并替换全部占位符。  
（复制正文时不要带本文件的说明标题；从「# {ProjectName} 项目文件夹介绍」起作为目标文件全文。）

---

# {ProjectName} 项目文件夹介绍

> 本工程为 Windchill 二次开发**最小骨架**，不含业务模块。生成后请先按文末命令完成首次部署。

## 1. 基本信息

| 项 | 值 |
|----|----|
| 工程名 | `{ProjectName}` |
| Windchill 版本 | `{wcVersion}` |
| Java 包根 | `ext.{company}` |
| 构建工具 | Ant（`build.xml`） |
| REST | RESTEasy / JAX-RS（`rest_service.xconf`） |

## 2. 目录树

用一个 fenced code block 输出下列树（生成时写成真实文件里的代码块）：

	{ProjectName}/
	├── build.xml                          # Ant 构建（all/fc/javac/xconf/makeJar/archive）
	├── README.md                          # 简要说明与部署摘要
	├── 项目文件夹介绍.md                   # 本文件
	├── src/ext/{company}/                 # 客制化 Java（仅 Windchill 对象向包）
	│   ├── common/                        # 通用基础：filter/rest/utils/db/constants
	│   │   └── rest/HelloResource.java    # RESTEasy 示例
	│   ├── part/ bom/ doc/ epm/           # 部件、BOM、文档、CAD
	│   └── changeNotice/ promotionRequest/ baseline/
	├── codebase/                          # 部署到 WT_HOME 的配置与前端资源
	│   ├── config/
	│   │   └── actions/
	│   │       ├── custom-actions.xml
	│   │       ├── custom-actionModels.xml
	│   │       └── ext/{company}/
	│   │           └── Ext-customComponents-actionModels.xml
	│   ├── ext/{company}/config/
	│   │   ├── functions_service.xconf    # Filter 等 service 注册
	│   │   ├── listener_service.xconf     # 监听器注册（占位）
	│   │   ├── rest_service.xconf         # RESTEasy 资源注册
	│   │   └── db.setting                 # 连接池配置
	│   ├── netmarkets/jsp/ext/{company}/
	│   └── WEB-INF/lib/hutool-all-5.8.41.jar
	├── db/
	├── bin/
	└── wtCustom/

## 3. 文件夹职责说明

| 路径 | 职责 | 何时扩展 |
|------|------|----------|
| `src/ext/{company}/` | 客制化 Java 根包 | 仅对象向：part/bom/doc/epm/变更/签审/基线 |
| `src/.../common/` | 跨对象通用基础 | 勿堆业务 |
| `src/.../common/rest/HelloResource.java` | RESTEasy 示例资源 | 新接口仿照此类，并登记 xconf |
| `src/.../part` 等 | Windchill 对象代码占位 | 按 processor/resource/helper 等扩展 |
| `src/.../common/utils/WTObjectUtil.java` | 持久化对象工具；类型用内部名称 | 按需扩展 |
| `src/.../common/db/DbPoolUtil.java` | Hutool 连接池 | 配合 `db.setting` |
| `codebase/.../config/db.setting` | JDBC/池参数 | 按环境填写，勿提交生产口令 |
| `codebase/config/actions/` | UI Action / ActionModel | 新按钮 include；组件库用 submodel |
| `codebase/ext/{company}/config/rest_service.xconf` | JAX-RS 资源注册 | 新增 Resource 后在此 Property |
| `codebase/ext/{company}/config/*.xconf` | Filter / 监听 / REST | 改后 `xconfmanager -p` |
| `codebase/WEB-INF/lib/` | 第三方依赖 | 必含 hutool-all |
| `build.xml` | 构建与打包 | 一般只改 archive 包名 |

## 4. RESTEasy 注册说明

1. 编写资源类：继承 `com.ptc.core.rest.AbstractResource`，使用 `jakarta.ws.rs.*` 注解。  
2. 在 `rest_service.xconf` 增加 Property（类全名）。  
3. 确保 `declarations.xconf` 已引用该 xconf，并执行 `xconfmanager -p` 后重启。

骨架已含：

- 类：`ext.{company}.common.rest.HelloResource`
- 路径：`/api/ext/{company}/hello`
- 注册：`codebase/ext/{company}/config/rest_service.xconf`

访问时加上环境 REST 前缀（常见为 `/Windchill/servlet/rest`）。

## 5. xconf 注册（首次必做）

编辑 `%WT_HOME%\declarations.xconf`，在 `</Configuration>` 前加入：

（生成文件时用 xml 代码块包裹下列片段）

	<!-- custom config start -->
	<ConfigurationRef xlink:href="codebase/ext/{company}/config/functions_service.xconf"/>
	<ConfigurationRef xlink:href="codebase/ext/{company}/config/listener_service.xconf"/>
	<ConfigurationRef xlink:href="codebase/ext/{company}/config/rest_service.xconf"/>
	<!-- custom config end -->

然后执行：`xconfmanager -p`。

## 6. 部署与常用命令

在 **Windchill Shell** 中执行（输出文件中用 bat 代码块）：

	REM 1. 代码放到 %WT_HOME%\deploy
	cd /d %WT_HOME%\deploy
	ant all

	REM 2. 资源打 jar
	cd /d %WT_HOME%
	ant -f codebase/MakeJar.xml

	REM 3. 首次注册 declarations.xconf 后
	xconfmanager -p

	REM 4. 重启
	windchill stop
	windchill start

增量开发常用：

| 命令 | 用途 |
|------|------|
| `ant fc` | 只复制 codebase/src 等到 WT_HOME |
| `ant javac` | 只编译 Java |
| `ant xconf` | 执行 xconfmanager -p |
| `ant resourcebuild` | 重建资源 |
| `ant archive` | 打 `{ArchivePrefix}-deploy-yyyyMMdd.zip` |

## 7. 后续扩展建议

1. 按钮/菜单：写 Ext-*-actions.xml 并 include；组件库用 submodel 挂载。
2. 对象域代码：在 `part`/`doc`/`epm` 等包下扩展。
3. 新 REST 接口：新增 `*Resource` → 登记 `rest_service.xconf` → `xconfmanager -p` → 重启。
4. 监听器：写入 `listener_service.xconf` 后传播配置并重启。

## 8. 明确不包含

本骨架**不包含** Spring MVC 注册/测试、具体业务模块、集成适配、业务 SQL 与业务第三方 SDK。
