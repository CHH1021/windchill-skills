# src 包结构（Windchill 对象向）

在 `src/ext/{company}/` 下只创建**以 Windchill 对象为主**的包。  
不创建流程业务、集成、迁移、演示等业务向目录。

规则：

1. **有真实源码的路径**：写入模板 Java，不要再放 `.gitkeep`。
2. **其余空目录**：叶子目录放 `.gitkeep`。
3. **禁止**：业务实现类；禁止创建未列出的业务包。
4. **仅一个公司包**：只生成 `src/ext/{company}/`。

---

## 完整目录树

```
src/ext/{company}/
├── common/                                # 跨对象通用基础（非业务）
│   ├── bean/.gitkeep
│   ├── constants/
│   │   ├── Comm.java
│   │   ├── DBConnConstants.java
│   │   └── IBAConstants/.gitkeep
│   ├── db/
│   │   ├── DbPoolUtil.java
│   │   ├── DataSourceConfig.java
│   │   └── impl/.gitkeep
│   ├── filter/
│   │   └── AdminFilter.java
│   ├── rest/
│   │   ├── Result.java
│   │   └── HelloResource.java             # RESTEasy / JAX-RS 示例
│   └── utils/
│       ├── WTObjectUtil.java
│       ├── bom/.gitkeep
│       ├── excel/
│       │   ├── bean/.gitkeep
│       │   └── service/.gitkeep
│       └── fileupload2/.gitkeep
├── part/                                  # WTPart
│   ├── builder/.gitkeep
│   ├── common/.gitkeep
│   ├── dataUtility/.gitkeep
│   ├── helper/.gitkeep
│   ├── listener/.gitkeep
│   ├── processor/.gitkeep
│   ├── resource/.gitkeep
│   ├── rest/.gitkeep
│   └── validator/.gitkeep
├── bom/                                   # 部件结构 / BOM
│   ├── bean/.gitkeep
│   ├── processor/.gitkeep
│   ├── resource/.gitkeep
│   ├── service/
│   │   └── impl/.gitkeep
│   └── validator/.gitkeep
├── doc/                                   # WTDocument
│   ├── helper/.gitkeep
│   ├── processor/.gitkeep
│   ├── resource/.gitkeep
│   └── validator/.gitkeep
├── epm/                                   # EPMDocument / CAD
│   ├── helper/.gitkeep
│   ├── processor/.gitkeep
│   ├── resource/.gitkeep
│   └── validator/.gitkeep
├── changeNotice/                          # WTChangeOrder2 等变更对象
│   ├── processor/.gitkeep
│   └── resource/.gitkeep
├── promotionRequest/                      # PromotionNotice
│   ├── processor/.gitkeep
│   └── resource/.gitkeep
└── baseline/                              # 基线对象
    └── resource/.gitkeep
```

---

## 明确不创建

下列业务/支撑向包**不要**创建：

- `mvc`（Spring）、`workflow`、`changeReview`、`listener`、`filter`（根级）、`queue`
- `integration`、`migration`、`sys`、`demo`、`lab`
- `common/codingRule` 及各模块下过度细分的业务子包（如 `partCodingRule`、`bomRelease` 等）

后续若业务需要，再按域扩展即可。

---

## 附带生成的 common 类

### Comm.java / DBConnConstants.java / DataSourceConfig.java

同前（见下方模板）；与 `AdminFilter`、`Result`、`HelloResource`、`WTObjectUtil`、`DbPoolUtil` 一并生成。

### src/ext/{company}/common/constants/Comm.java

```java
package ext.{company}.common.constants;

/**
 * 通用字符与基础常量。
 */
public final class Comm {
    private Comm() {
    }

    public static final String EMPTY = "";
    public static final String PERIOD = ".";
    public static final String COMMA = ",";
    public static final String SLASH = "/";
    public static final String UNDERLINE = "_";
    public static final String COLON = ":";
    public static final String VERTICAL_BAR = "|";
    public static final String LINE_BREAK = "\n";
    public static final String YYYY_MM_DD = "yyyy-MM-dd";
    public static final String YYYY_MM_DD_HH_MM_SS = "yyyy-MM-dd HH:mm:ss";
}
```

### src/ext/{company}/common/constants/DBConnConstants.java

```java
package ext.{company}.common.constants;

/**
 * 数据源连接名常量（与 DbPoolUtil / db.setting 分组对应）。
 */
public final class DBConnConstants {
    private DBConnConstants() {
    }

    public static final String WT_CONN = "default";
    public static final String EXTERNAL_CONN = "external";
}
```

### src/ext/{company}/common/db/DataSourceConfig.java

```java
package ext.{company}.common.db;

import javax.sql.DataSource;

/**
 * 数据源配置接口。
 */
public interface DataSourceConfig {
    DataSource getDataSource();
}
```

---

## Agent 创建方式

创建上表全部目录 → 叶子写 `.gitkeep` → 再写入带源码的文件。  
抽查：`part`、`bom`、`doc`、`epm`、`common/rest/HelloResource.java` 存在；且**不存在** `mvc`、`workflow`、`integration`、`demo`。
