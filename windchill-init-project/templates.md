# 初始化项目文件模板

生成时替换 `{ProjectName}`、`{company}`、`{ArchivePrefix}`、`{wcVersion}`。

**src 对象向目录树**见 [src-structure.md](src-structure.md)（必须先建目录，再写入本文件中的源码）。

---

## build.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<project name="build" basedir="." default="archive">
	<description>{ProjectName} building</description>
	<property environment="env" />
	<property name="base" location="." />
	<property name="wthome" location="${env.WT_HOME}" />
	<property name="bin" location="${wthome}/bin" />
	<property name="classpath" location="${env.CLASSPATH}" />
	<property name="wtcodebase" location="${wthome}/codebase" />
	<property name="wtsrc" location="${wthome}/src" />
	<property name="wtcustom" location="${wthome}/wtCustom" />
	<property name="wtsafearea" location="${wthome}/wtSafeArea" />
	<property name="sitemod" location="${wtsafearea}/siteMod" />
	<property name="archivelocation" location="${env.archivelocation}" />
	<property name="class.classpath" value="runtime.class.path" />
	<property name="wtcodebaseext" location="${wthome}/codebase/ext" />
	<target name="all" depends="check_path, i_filecopy, i_javac"/>
	<target name="dev" depends="check_path, i_backup, i_filecopy, i_javac"/>
	<target name="devbuild" depends="check_path,i_filecopy,i_resourcebuild,i_makeJar"/>

	<target name="init_os">
		<condition property="is_win32">
			<os family="windows" />
		</condition>
		<condition property="is_unix">
			<os family="unix" />
		</condition>
	</target>
	<target name="init_win32" depends="init_os" if="is_win32">
		<echo message="initializing win32 commands" />
		<property name="shell" value="cmd.exe" />
		<property name="shopt" value="/c" />
		<property name="ResourceBuild" value="${wthome}\bin\ResourceBuild.bat" />
		<property name="BatchResourceBuild" value="${wthome}\bin\resource_all_win.bat" />
		<property name="xconfmanager" value="${wthome}\bin\xconfmanager.bat" />
		<property name="ant" value="${wthome}\ant\bin\ant.bat" />
		<property name="GenModelClass" value="ant -f ${wthome}\bin\tools.xml class -Dclass.source=${base}/src -Dclass.includes="/>
		<property name="GenSQL" value="ant -f ${wthome}\bin\tools.xml sql_script -Dgen.input="/>
		<property name="MakeJar" value="ant -f ${wthome}\codebase\MakeJar.xml"/>
	</target>
	<target name="init_unix" depends="init_os" if="is_unix">
		<echo message="initializing unix commands" />
		<property name="shell" value="/bin/sh" />
		<property name="shopt" value="" />
		<property name="ResourceBuild" value="${wthome}/bin/ResourceBuild.sh" />
		<property name="BatchResourceBuild" value="${wthome}/bin/resource_all_unix.sh" />
		<property name="xconfmanager" value="${wthome}/bin/xconfmanager" />
		<property name="ant" value="${wthome}/ant/bin/ant" />
		<property name="GenModelClass" value="${wthome}/ant/bin/ant -f ${wthome}/bin/tools.xml class -Dclass.source=${base}/src -Dclass.includes="/>
		<property name="GenSQL" value="${wthome}/ant/bin/ant -f ${wthome}/bin/tools.xml sql_script -Dgen.input="/>
		<property name="MakeJar" value="ant -f ${wthome}/codebase/MakeJar.xml"/>
	</target>

	<target name="check_path" depends="init_win32, init_unix">
		<condition property="path_correct">
			<and>
				<available file="${wthome}/site.xconf" />
				<available file="${wthome}/codebase/wt.properties.xconf" />
			</and>
		</condition>
		<echo message="wt_home=${wthome}"/>
		<fail message="WT_HOME not correct, should work in windchill shell." unless="path_correct" />
	</target>

	<target name="fc" depends="check_path, i_filecopy" />
	<target name="i_filecopy" depends="i_backup">
		<copy todir="${wthome}" verbose="true" overwrite="true">
			<fileset dir="${base}">
				<include name="codebase/**/*" />
				<include name="src/**/*.rbInfo" />
				<include name="src/**/*.java" />
				<include name="db/**/*.sql" />
				<include name="loadFiles/**/*" />
				<include name="loadXMLFiles/**/*" />
				<include name="wtCustom/**/*" />
				<include name="tasks/**/*.xml" />
				<exclude name="**/*.svn" />
				<exclude name="**/*.bak" />
			</fileset>
		</copy>
		<copy todir="${wthome}/codebase" verbose="true" overwrite="true">
			<fileset dir="${base}/src">
				<include name="**/*" />
				<exclude name="**/*.java" />
				<exclude name="**/*.rbInfo" />
				<exclude name="**/*.svn" />
				<exclude name="**/*.bak" />
			</fileset>
		</copy>
	</target>

	<target name="backup" depends="check_path, i_backup" />
	<target name="i_backup" depends="check_backup" unless="already_backup">
		<copy todir="${wtsafearea}/ptcOrig">
			<fileset dir="${wthome}">
				<include name="loadFiles/csvmapfile.txt" />
			</fileset>
		</copy>
	</target>
	<target name="check_backup">
		<condition property="already_backup">
			<available file="${wtsafearea}/ptcOrig/loadFiles/csvmapfile.txt" />
		</condition>
	</target>

	<target name="resourcebuild" depends="check_path, i_resourcebuild" />
	<target name="i_resourcebuild" depends="i_dist, i_installSiteChanges">
		<exec executable="${shell}">
			<arg line="${shopt} ${BatchResourceBuild}" />
		</exec>
	</target>

	<target name="xconf" depends="check_path, i_xconf" />
	<target name="i_xconf">
		<exec executable="${shell}">
			<arg line="${shopt} ${xconfmanager} -p" />
		</exec>
	</target>

	<target name="createSafeArea" depends="check_path, i_createSafeArea" />
	<target name="i_createSafeArea" depends="i_dist">
		<exec executable="${shell}">
			<arg line="${shopt} ${ant} -f ${wthome}/bin/swmaint.xml createSafeArea" />
		</exec>
	</target>

	<target name="installSiteChanges" depends="check_path, i_installSiteChanges" />
	<target name="i_installSiteChanges" depends="i_dist">
		<exec executable="${shell}">
			<arg line="${shopt} ${ant} -f ${wthome}/bin/swmaint.xml installSiteChanges" />
		</exec>
	</target>

	<target name="dist" depends="check_path, i_dist" />
	<target name="i_dist" depends="i_backup">
		<copy todir="${wthome}" overwrite="true">
			<fileset dir="${base}">
				<include name="**/*.properties" />
				<include name="**/*.bat" />
			</fileset>
		</copy>
		<copy todir="${wthome}/wtCustom" overwrite="true">
			<fileset dir="${base}/wtCustom">
				<include name="**/*.rbInfo" />
				<include name="**/*.properties" />
			</fileset>
		</copy>
		<copy todir="${wtsafearea}/siteMod" overwrite="true">
			<fileset dir="${base}">
				<include name="*.xconf" />
			</fileset>
		</copy>
		<copy todir="${wtsafearea}/siteMod" overwrite="true">
			<fileset dir="${base}">
				<include name="loadFiles/**/*" />
				<include name="loadXMLFiles/ext/**/*" />
				<include name="tasks/ext/**/*.xml" />
				<exclude name="**/*.bak" />
				<exclude name="**/Thumbs.db" />
				<exclude name="**/.svn/**" />
			</fileset>
		</copy>
		<copy todir="${wtsafearea}/siteMod/src" overwrite="true">
			<fileset dir="${base}/src">
				<include name="**/*.rbInfo" />
				<include name="**/*.cat" />
				<include name="**/*.mData" />
				<include name="**/*java" />
			</fileset>
		</copy>
		<copy todir="${wtsafearea}/siteMod/bin" overwrite="true">
			<fileset dir="${base}/bin">
				<include name="**/*.bat" />
			</fileset>
		</copy>
		<copy todir="${wtsafearea}/siteMod/codebase" overwrite="true">
			<fileset dir="${base}/codebase">
				<include name="**/*" />
				<exclude name="**/*.java" />
				<exclude name="**/*.rbInfo" />
				<exclude name="**/*.cat" />
				<exclude name="**/*.ca~" />
				<exclude name="**/*.mData" />
				<exclude name="**/*.bak" />
				<exclude name="**/Thumbs.db" />
				<exclude name="**/.svn/**" />
			</fileset>
		</copy>
	</target>

	<target name="javac" depends="check_path, i_javac" />
	<target name="i_javac" depends="i_backup, i_installSiteChanges">
		<javac srcdir="${base}/src" destdir="${wthome}/codebase" debug="on" memoryinitialsize="512m" memorymaximumsize="1200m" encoding="UTF-8">
			<classpath>
				<pathelement location="${wthome}/srclib/wnc/wnc.jar" />
				<pathelement location="${wthome}/srclib/servlet25/servlet25.jar" />
				<fileset dir="${wthome}/srclib" includes="**/*.jar" />
				<fileset dir="${wthome}/codebase/WEB-INF/lib" includes="*.jar" />
				<fileset dir="${wthome}/codebase/lib" includes="*.jar" />
				<fileset dir="${wthome}/lib" includes="*.jar" />
			</classpath>
			<include name="**/*.java" />
		</javac>
	</target>

	<target name="deploy" depends="check_path">
		<copy todir="${wthome}/deploy" overwrite="true">
			<fileset dir="${base}">
				<include name="**/*" />
				<exclude name="**/*.ca~" />
				<exclude name="**/*.bak" />
				<exclude name="**/Thumbs.db" />
				<exclude name="**/.svn/**" />
				<exclude name="**/.project" />
				<exclude name="**/.classpath" />
				<exclude name="**/.settings/**" />
				<exclude name="**/output/**" />
				<exclude name="**/Document/**" />
				<exclude name="build/**" />
				<exclude name="**/.factorypath" />
			</fileset>
		</copy>
	</target>

	<target name="makeJar" depends="check_path, i_resourcebuild"/>
	<target name="i_makeJar">
		<exec executable="${shell}">
			<arg line="${shopt} ${MakeJar}"/>
		</exec>
	</target>

	<target name="archive" description="archive deploy files">
		<tstamp>
			<format property="timestamp" pattern="yyyyMMdd" timezone="GMT+8" />
		</tstamp>
		<zip destfile="{ArchivePrefix}-deploy-${timestamp}.zip" basedir="${base}" duplicate="preserve" filesonly="true" encoding="utf-8" update="yes">
			<include name="**/*" />
			<exclude name="**/branchs/**"/>
			<exclude name="**/*.ca~" />
			<exclude name="**/*.bak" />
			<exclude name="**/Thumbs.db" />
			<exclude name="**/.svn/**" />
			<exclude name="**/.project" />
			<exclude name="**/.classpath" />
			<exclude name="**/.settings/**" />
			<exclude name="**/Document/**" />
			<exclude name="build/**" />
			<exclude name="**/.factorypath" />
			<exclude name="codebase/install/**" />
			<exclude name="**/*deploy*.zip" />
			<exclude name="**/codebase/WEB-INF/wtlib/**" />
		</zip>
	</target>
</project>
```

---

## codebase/config/actions/custom-actions.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE listofactions SYSTEM "customActions.dtd">
<listofactions>
	<!-- 业务 actions 按模块新增后在此 include -->
</listofactions>
```

---

## codebase/config/actions/custom-actionModels.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE actionmodels SYSTEM "customActionmodels.dtd">
<actionmodels>
	<include href="config/actions/ext/{company}/Ext-customComponents-actionModels.xml" />
</actionmodels>
```

---

## codebase/config/actions/ext/{company}/Ext-customComponents-actionModels.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE actionmodels SYSTEM "customActionmodels.dtd">
<!-- 自定义按钮组件库：业务按钮的 actionModel 只写在此文件，外部挂载点仅用 submodel -->
<actionmodels>
	<!-- 示例（默认注释）:
	<model name="ext_{company}_demo_actions">
		<action name="demoAction" type="extDemo"/>
	</model>
	-->
</actionmodels>
```

---

## codebase/ext/{company}/config/functions_service.xconf

```xml
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE Configuration SYSTEM "xconf.dtd">
<Configuration targetFile="codebase/service.properties">
	<!-- 通用过滤器 -->
	<Service name="com.ptc.core.ui.validation.SimpleValidationFilter" targetFile="codebase/service.properties">
		<Option selector="AdminFilter" serviceClass="ext.{company}.common.filter.AdminFilter" requestor="null" />
	</Service>
</Configuration>
```

---

## codebase/ext/{company}/config/listener_service.xconf

```xml
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE Configuration SYSTEM "xconf.dtd">
<Configuration targetFile="codebase/wt.properties">
	<!-- 监听器占位。示例：
	<Property name="wt.services.service.900001" overridable="true"
		default="ext.{company}.listener.XxxListener/ext.{company}.listener.StandardXxxService"/>
	-->
</Configuration>
```

---

## codebase/ext/{company}/config/rest_service.xconf

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE Configuration SYSTEM "xconf.dtd">
<Configuration targetFile="codebase/com/ptc/windchill/rest/rest.properties">
	<!-- RESTEasy / JAX-RS 资源注册 -->
	<Property name="ext.{company}.common.rest.HelloResource" multivalued=","
		default="ext.{company}.common.rest.HelloResource"/>
</Configuration>
```

---

## src/ext/{company}/common/filter/AdminFilter.java

```java
package ext.{company}.common.filter;

import com.ptc.core.ui.validation.DefaultSimpleValidationFilter;
import com.ptc.core.ui.validation.UIValidationCriteria;
import com.ptc.core.ui.validation.UIValidationKey;
import com.ptc.core.ui.validation.UIValidationStatus;

/**
 * 站点管理员可见过滤器（骨架自带）。
 */
public class AdminFilter extends DefaultSimpleValidationFilter {
	@Override
	public UIValidationStatus preValidateAction(UIValidationKey validationKey, UIValidationCriteria vc) {
		if (vc.isSiteAdmin()) {
			return UIValidationStatus.ENABLED;
		}
		return UIValidationStatus.HIDDEN;
	}
}
```

---

## src/ext/{company}/common/rest/Result.java

```java
package ext.{company}.common.rest;

import java.io.Serializable;

/**
 * 统一 API 响应封装（骨架）。
 */
public class Result<T> implements Serializable {
	private static final long serialVersionUID = 1L;

	private int code;
	private String message;
	private T data;
	private long timestamp;

	public Result() {
		this.timestamp = System.currentTimeMillis();
	}

	public Result(int code, String message, T data) {
		this.code = code;
		this.message = message;
		this.data = data;
		this.timestamp = System.currentTimeMillis();
	}

	public static <T> Result<T> success() {
		return new Result<>(200, "success", null);
	}

	public static <T> Result<T> success(T data) {
		return new Result<>(200, "success", data);
	}

	public static <T> Result<T> success(String message, T data) {
		return new Result<>(200, message, data);
	}

	public static <T> Result<T> error(String message) {
		return new Result<>(500, message, null);
	}

	public int getCode() { return code; }
	public void setCode(int code) { this.code = code; }
	public String getMessage() { return message; }
	public void setMessage(String message) { this.message = message; }
	public T getData() { return data; }
	public void setData(T data) { this.data = data; }
	public long getTimestamp() { return timestamp; }
	public void setTimestamp(long timestamp) { this.timestamp = timestamp; }
}
```

---

## src/ext/{company}/common/utils/WTObjectUtil.java

全文见 [wtobject-util.md](wtobject-util.md)。生成时必须写入该文件。  
类型相关：使用 `TypedUtility.getTypeIdentifier(...).getTypeInternalName()`（内部名称，如 `com.xxx.ExtPart`）。

## src/ext/{company}/common/db/DbPoolUtil.java + db.setting

全文见 [db-pool-util.md](db-pool-util.md)。必须同时生成：

- `src/ext/{company}/common/db/DbPoolUtil.java`
- `codebase/ext/{company}/config/db.setting`

基于 Hutool `PooledDataSource`，依赖已导入的 `hutool-all-5.8.41.jar`。

## codebase/WEB-INF/lib/hutool-all-5.8.41.jar

从本 Skill 的 `assets/hutool-all-5.8.41.jar` **文件复制**到目标工程对应路径（必做，勿用空目录代替）。

---

## src/ext/{company}/common/rest/HelloResource.java（RESTEasy）

```java
package ext.{company}.common.rest;

import com.ptc.core.rest.AbstractResource;
import jakarta.ws.rs.Consumes;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.Produces;
import jakarta.ws.rs.core.MediaType;

import java.util.HashMap;
import java.util.Map;

/**
 * RESTEasy / JAX-RS 连通性示例。须在 rest_service.xconf 登记。
 */
@Path("/api/ext/{company}/hello")
@Consumes({MediaType.APPLICATION_JSON})
@Produces({MediaType.APPLICATION_JSON})
public class HelloResource extends AbstractResource {

	@GET
	public Result<Map<String, Object>> hello() {
		Map<String, Object> body = new HashMap<>();
		body.put("project", "{ProjectName}");
		body.put("package", "ext.{company}");
		body.put("message", "RESTEasy is registered");
		return Result.success(body);
	}
}
```

---

## README.md（精简，无敏感信息）

生成 `README.md` 时写入以下正文（部署命令用缩进或单独 bat 代码块，避免嵌套围栏截断）：

# {ProjectName}

Windchill 二次开发骨架工程（无业务模块）。

- 平台：Windchill {wcVersion}
- 包名：`ext.{company}`
- REST：RESTEasy / JAX-RS（`rest_service.xconf` + `HelloResource`）

## 目录

详见根目录 `项目文件夹介绍.md`。

## 部署（Windchill Shell）

	cd /d %WT_HOME%\deploy
	ant all
	cd /d %WT_HOME%
	ant -f codebase/MakeJar.xml
	REM 首次：在 declarations.xconf 注册 ConfigurationRef（见 项目文件夹介绍.md）
	xconfmanager -p
	windchill stop
	windchill start

## Ant 常用 target

| target | 说明 |
|--------|------|
| `ant all` | 复制 + 编译 |
| `ant fc` | 仅复制 |
| `ant javac` | 仅编译 |
| `ant xconf` | xconfmanager -p |
| `ant makeJar` | 资源构建 + MakeJar |
| `ant archive` | 打部署包 zip |
