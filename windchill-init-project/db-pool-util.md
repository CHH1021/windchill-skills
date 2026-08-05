# 数据库连接池工具模板（Hutool）

生成时替换 `{company}`。依赖已导入的 `hutool-all-5.8.41.jar`，使用 Hutool 自带 `PooledDataSource`，无需额外连接池 jar。

---

## codebase/ext/{company}/config/db.setting

```properties
# 数据库连接池配置（Hutool Setting）
# 每个 [group] 对应一个命名数据源；默认使用 [default]

[default]
url = jdbc:oracle:thin:@127.0.0.1:1521:orcl
user = your_db_user
pass = your_db_password
driver = oracle.jdbc.driver.OracleDriver
initialSize = 2
minIdle = 1
maxActive = 10
maxWait = 30000
```

---

## src/ext/{company}/common/db/DbPoolUtil.java

```java
package ext.{company}.common.db;

import cn.hutool.core.util.CharsetUtil;
import cn.hutool.core.util.StrUtil;
import cn.hutool.db.ds.pooled.DbConfig;
import cn.hutool.db.ds.pooled.PooledDataSource;
import cn.hutool.db.handler.BeanListHandler;
import cn.hutool.db.handler.StringHandler;
import cn.hutool.db.sql.SqlExecutor;
import cn.hutool.setting.Setting;
import wt.pom.DBProperties;
import wt.util.WTRuntimeException;

import javax.sql.DataSource;
import java.sql.Connection;
import java.sql.SQLException;
import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

/**
 * 基于 Hutool {@link PooledDataSource} 的数据库连接池工具。
 * <p>
 * 配置文件：{@code codebase/ext/{company}/config/db.setting}（部署后位于 classpath）。
 * 每个 Setting 分组对应一个命名数据源；未指定名称时使用 {@link #DEFAULT_POOL}。
 */
public final class DbPoolUtil {

    /** 默认数据源分组名 */
    public static final String DEFAULT_POOL = "default";

    private static final String SETTING_PATH = "ext/{company}/config/db.setting";
    private static final String JDBC_URL_FORMAT = "jdbc:oracle:thin:@{}:{}:{}";

    private static final Setting SETTING;
    private static final Map<String, PooledDataSource> POOL_CACHE = new ConcurrentHashMap<>();

    static {
        try {
            SETTING = new Setting(SETTING_PATH, CharsetUtil.CHARSET_UTF_8, true);
            SETTING.autoLoad(true);
        } catch (Exception e) {
            throw new WTRuntimeException("加载数据库配置失败: " + SETTING_PATH + " | " + e.getMessage());
        }
    }

    private DbPoolUtil() {
    }

    /**
     * 获取默认数据源。
     */
    public static DataSource getDataSource() {
        return getDataSource(DEFAULT_POOL);
    }

    /**
     * 获取命名数据源（按 db.setting 分组名）。
     */
    public static DataSource getDataSource(String poolName) {
        String name = StrUtil.blankToDefault(poolName, DEFAULT_POOL);
        return POOL_CACHE.computeIfAbsent(name, DbPoolUtil::createPool);
    }

    /**
     * 从默认池获取连接（调用方负责关闭，建议 try-with-resources）。
     */
    public static Connection getConnection() throws SQLException {
        return getConnection(DEFAULT_POOL);
    }

    /**
     * 从命名池获取连接。
     */
    public static Connection getConnection(String poolName) throws SQLException {
        return getDataSource(poolName).getConnection();
    }

    /**
     * 使用 Windchill {@link DBProperties} 的 host/port/service/driver 构建 Oracle JDBC URL，
     * 并以传入账号创建（或覆盖）命名连接池。适用于对接本机 Windchill 库。
     *
     * @param poolName 池名称
     * @param user     数据库用户
     * @param password 数据库密码
     */
    public static synchronized DataSource initFromWindchillPom(String poolName, String user, String password) {
        String name = StrUtil.blankToDefault(poolName, DEFAULT_POOL);
        try {
            DBProperties dbProperties = DBProperties.getDBProperties();
            String jdbcUrl = StrUtil.format(JDBC_URL_FORMAT,
                    dbProperties.getProperty("wt.pom.jdbc.host"),
                    dbProperties.getProperty("wt.pom.jdbc.port"),
                    dbProperties.getProperty("wt.pom.jdbc.service"));
            String driver = dbProperties.getProperty("wt.pom.jdbc.driver", "oracle.jdbc.driver.OracleDriver");
            int maxActive = Integer.parseInt(dbProperties.getProperty("wt.pom.maxDbConnections", "10"));

            DbConfig config = new DbConfig();
            config.setUrl(jdbcUrl);
            config.setUser(user);
            config.setPass(password);
            config.setDriver(driver);
            config.setInitialSize(2);
            config.setMinIdle(1);
            config.setMaxActive(maxActive);
            config.setMaxWait(30000);

            closePool(name);
            PooledDataSource ds = new PooledDataSource(config);
            POOL_CACHE.put(name, ds);
            return ds;
        } catch (Exception e) {
            throw new WTRuntimeException("按 Windchill DBProperties 初始化连接池失败: " + e.getMessage());
        }
    }

    /**
     * 查询单值字符串。
     */
    public static String queryString(String sql, Object... params) {
        return queryString(DEFAULT_POOL, sql, params);
    }

    public static String queryString(String poolName, String sql, Object... params) {
        try (Connection conn = getConnection(poolName)) {
            return SqlExecutor.query(conn, sql, new StringHandler(), params);
        } catch (SQLException e) {
            throw new WTRuntimeException("执行查询失败: " + sql + " | " + e.getMessage());
        }
    }

    /**
     * 查询并映射为 Bean 列表。
     */
    public static <T> List<T> queryBeanList(Class<T> beanClass, String sql, Object... params) {
        return queryBeanList(DEFAULT_POOL, beanClass, sql, params);
    }

    public static <T> List<T> queryBeanList(String poolName, Class<T> beanClass, String sql, Object... params) {
        try (Connection conn = getConnection(poolName)) {
            return SqlExecutor.query(conn, sql, new BeanListHandler<>(beanClass), params);
        } catch (SQLException e) {
            throw new WTRuntimeException("执行查询失败: " + sql + " | " + e.getMessage());
        }
    }

    /**
     * 执行新增/更新/删除。
     */
    public static int execute(String sql, Object... params) {
        return execute(DEFAULT_POOL, sql, params);
    }

    public static int execute(String poolName, String sql, Object... params) {
        try (Connection conn = getConnection(poolName)) {
            return SqlExecutor.execute(conn, sql, params);
        } catch (SQLException e) {
            throw new WTRuntimeException("执行 SQL 失败: " + sql + " | " + e.getMessage());
        }
    }

    /**
     * 关闭并移除命名连接池。
     */
    public static synchronized void closePool(String poolName) {
        String name = StrUtil.blankToDefault(poolName, DEFAULT_POOL);
        PooledDataSource ds = POOL_CACHE.remove(name);
        if (ds != null) {
            ds.close();
        }
    }

    /**
     * 关闭全部连接池。
     */
    public static synchronized void closeAll() {
        POOL_CACHE.forEach((k, ds) -> {
            try {
                ds.close();
            } catch (Exception ignored) {
                // ignore
            }
        });
        POOL_CACHE.clear();
    }

    private static PooledDataSource createPool(String poolName) {
        String url = SETTING.getByGroup("url", poolName);
        String user = SETTING.getByGroup("user", poolName);
        String pass = SETTING.getByGroup("pass", poolName);
        String driver = SETTING.getByGroup("driver", poolName);
        if (StrUtil.hasBlank(url, user, driver)) {
            throw new WTRuntimeException("数据源 [" + poolName + "] 配置不完整，请在 "
                    + SETTING_PATH + " 中配置 url/user/driver（pass 按环境填写）");
        }

        DbConfig config = new DbConfig();
        config.setUrl(url);
        config.setUser(user);
        config.setPass(StrUtil.nullToEmpty(pass));
        config.setDriver(driver);
        config.setInitialSize(SETTING.getInt("initialSize", poolName, 2));
        config.setMinIdle(SETTING.getInt("minIdle", poolName, 1));
        config.setMaxActive(SETTING.getInt("maxActive", poolName, 10));
        config.setMaxWait(SETTING.getLong("maxWait", poolName, 30000L));
        return new PooledDataSource(config);
    }
}
```

### 使用示例（勿写入工程，仅供 Agent/用户参考）

```java
// 1) 使用 db.setting 默认池
try (Connection conn = DbPoolUtil.getConnection()) {
    // ...
}

// 2) 快捷查询
String v = DbPoolUtil.queryString("select 1 from dual");

// 3) 按 Windchill POM 信息初始化（账号自行传入，勿写死在代码）
DbPoolUtil.initFromWindchillPom("default", "dbUser", "dbPassword");
```
