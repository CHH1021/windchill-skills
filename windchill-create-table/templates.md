# Windchill 表格表单模板

将占位符替换为项目实际命名后落地。行类型、列、按钮目标均按需求填写，勿写死业务场景。

---

## 1. Builder

路径：`src/ext/{company}/{module}/builder/{Builder}.java`

```java
package ext.{company}.{module}.builder;

import cn.hutool.core.collection.CollUtil;
import com.ptc.jca.mvc.components.JcaComponentParams;
import com.ptc.jca.mvc.components.JcaTableConfig;
import com.ptc.mvc.components.*;
import com.ptc.mvc.components.ds.DataSourceMode;
import com.ptc.netmarkets.util.beans.NmCommandBean;
import wt.fc.Persistable;
import wt.util.WTException;
import wt.workflow.work.WorkItem;

/**
 * {TableLabel} 表格 Builder。
 *
 * @author {author}
 * @date yyyy年MM月dd日
 */
@ComponentBuilder({Builder}.ID)
public class {Builder} extends AbstractComponentBuilder {

    /** MVC 组件 ID */
    public static final String ID = "ext.{company}.{module}.builder.{Builder}";

    /**
     * 构建表格列配置。
     *
     * @param componentParams ComponentParams 组件参数
     * @return ComponentConfig 表格配置
     */
    @Override
    public ComponentConfig buildComponentConfig(ComponentParams componentParams) {
        ComponentConfigFactory factory = getComponentConfigFactory();
        JcaTableConfig table = (JcaTableConfig) factory.newTableConfig();
        table.setId(ID);
        table.setLabel("{TableLabel}");
        table.setTypes({RowType}.class.getName());
        table.setShowCount(Boolean.TRUE);
        table.setSelectable(Boolean.FALSE);
        table.setConfigurable(Boolean.FALSE);
        table.setDataSourceMode(DataSourceMode.ASYNCHRONOUS);

        // TODO: 按需求添加列；需要详情跳转时 setInfoPageLink(true)
        // ColumnConfig col = factory.newColumnConfig("number", true);
        // col.setLabel("编号");
        // table.addComponent(col);

        // 可选：行内按钮列
        // ColumnConfig btnCol = factory.newColumnConfig({Name}DataUtility.COLUMN_ID, true);
        // btnCol.setLabel("{ButtonLabel}");
        // btnCol.setDataUtilityId({Name}DataUtility.DU_ID);
        // table.addComponent(btnCol);

        return table;
    }

    /**
     * 加载表格数据。
     *
     * @param componentConfig ComponentConfig 表格配置
     * @param componentParams ComponentParams 组件参数
     * @return Object 行数据集合
     * @throws Exception 查询失败
     */
    @Override
    public Object buildComponentData(ComponentConfig componentConfig, ComponentParams componentParams)
            throws Exception {
        // TODO: 按业务查询；WorkItem 场景先 resolve PBO
        return CollUtil.newArrayList();
    }

    /**
     * 解析页面上下文对象（pageOid 优先）。
     *
     * @param componentParams ComponentParams 组件参数
     * @return Object 上下文对象，可能为 null
     * @throws WTException 读取 OID 失败
     */
    private Object resolveContextObject(ComponentParams componentParams) throws WTException {
        NmCommandBean commandBean = ((JcaComponentParams) componentParams).getHelperBean().getNmCommandBean();
        Object ref = null;
        if (commandBean.getPageOid() != null) {
            ref = commandBean.getPageOid().getRefObject();
        }
        if (ref == null && commandBean.getActionOid() != null) {
            ref = commandBean.getActionOid().getRefObject();
        }
        return ref;
    }

    /**
     * 从 WorkItem 取主业务对象。
     *
     * @param ref Object 上下文
     * @return Persistable PBO；非 WorkItem 或不存在时返回 null
     * @throws WTException 读取失败
     */
    private Persistable resolvePboFromWorkItem(Object ref) throws WTException {
        if (!(ref instanceof WorkItem workItem)) {
            return null;
        }
        if (workItem.getPrimaryBusinessObject() == null) {
            return null;
        }
        return workItem.getPrimaryBusinessObject().getObject();
    }
}
```

---

## 2. JSP

路径：`codebase/netmarkets/jsp/ext/{company}/.../{actionName}.jsp`

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<%@ taglib uri="http://www.ptc.com/windchill/taglib/mvc" prefix="mvc"%>
<%@ include file="/netmarkets/jsp/util/begin_comp.jspf"%>

<jsp:include page="${mvc:getComponentURL('ext.{company}.{module}.builder.{Builder}')}" flush="true"/>

<%@ include file="/netmarkets/jsp/util/end_comp.jspf"%>
```

---

## 3. actions.xml 片段

```xml
<!-- {TableLabel} -->
<action name="{actionName}">
    <command url="netmarkets/jsp/ext/{company}/.../{actionName}.jsp" windowType="page"/>
</action>
```

挂载（用户自挂时可省略）：

```xml
<action name="{actionName}" type="{objecttype}"/>
```

---

## 4. RB 片段

```java
@RBEntry("{TableLabel}")
public static final String XXX_DESC = "{objecttype}.{actionName}.description";
@RBEntry("{TableLabel}")
public static final String XXX_TITLE = "{objecttype}.{actionName}.title";
@RBEntry("{TableLabel}")
public static final String XXX_TIP = "{objecttype}.{actionName}.tooltip";
```

中文放 `*_zh_CN.java`。

---

## 5. PushButton DataUtility（可选）

路径：`src/ext/{company}/{module}/dataUtility/{Name}DataUtility.java`

```java
package ext.{company}.{module}.dataUtility;

import com.ptc.core.components.descriptor.ModelContext;
import com.ptc.core.components.factory.dataUtilities.DefaultDataUtility;
import com.ptc.core.components.rendering.guicomponents.PushButton;
import wt.fc.Persistable;
import wt.httpgw.URLFactory;
import wt.util.WTException;

import java.util.HashMap;

/**
 * 行内弹窗按钮 DataUtility。
 *
 * @author {author}
 * @date yyyy年MM月dd日
 */
public class {Name}DataUtility extends DefaultDataUtility {

    public static final String DU_ID = "{Name}DataUtility";
    public static final String COLUMN_ID = "{columnId}";

    private static final String TARGET_JSP = "{TargetJsp}";
    private static final String BUTTON_LABEL = "{ButtonLabel}";

    /**
     * 生成 PushButton。
     *
     * @param componentId String 列 ID
     * @param datum Object 行对象
     * @param modelContext ModelContext 上下文
     * @return Object PushButton 或 null
     * @throws WTException 拼装 URL 失败
     */
    @Override
    public Object getDataValue(String componentId, Object datum, ModelContext modelContext) throws WTException {
        if (!(datum instanceof Persistable persistable)) {
            return null;
        }
        // TODO: 按项目工具类取 oid；params 按目标 JSP 要求填写
        HashMap<String, String> params = new HashMap<>();
        params.put("oid", /* oid of persistable */ "");
        String href = new URLFactory().getHREF(TARGET_JSP, params, true);

        PushButton button = new PushButton(BUTTON_LABEL);
        button.setId(COLUMN_ID);
        button.setName(COLUMN_ID);
        button.setValue(BUTTON_LABEL);
        button.setTooltip(BUTTON_LABEL);
        button.setButtonType(PushButton.ButtonType.BUTTON);
        button.setTypeSubmit(false);
        String onClick = "window.open('" + escapeJs(href) + "', '{PopupName}',"
                + "'height=800,width=900,scrollbars=yes,resizable=yes,menubar=no,toolbar=no,location=no,status=no');"
                + "return false;";
        button.addJsAction("onClick", onClick);
        return button;
    }

    private static String escapeJs(String value) {
        if (value == null) {
            return "";
        }
        return value.replace("\\", "\\\\").replace("'", "\\'");
    }
}
```

xconf：

```xml
<Option selector="{Name}DataUtility" cardinality="singleton" requestor="null"
        serviceClass="ext.{company}.{module}.dataUtility.{Name}DataUtility" />
```
