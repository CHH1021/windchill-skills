# Windchill 按钮模板

占位符：`{company}` `{objecttype}` `{actionName}` `{Module}` `{module}` `{Label}` `{LabelZh}` `{componentModel}` `{hostModel}` `{menufor}`

示例中只用占位符；落地时替换为**当前项目**扫描到的真实名称。

---

## 1. Action 定义（JSP 弹窗）

`codebase/config/actions/ext/{company}/Ext-{Module}Client-actions.xml`

```xml
<objecttype name="{objecttype}" class="wt.fc.WTObject"
            resourceBundle="ext.{company}.{module}.resource.{Module}RB">
    <!-- {LabelZh} -->
    <action name="{actionName}">
        <command url="/netmarkets/jsp/ext/{company}/{module}/{actionName}/index.jsp"
                 windowType="popup"/>
        <includeFilter name="{ActionName}Filter"/>
    </action>
</objecttype>
```

actions 入口（仅新文件时）：

```xml
<include href="config/actions/ext/{company}/Ext-{Module}Client-actions.xml"/>
```

---

## 2. Wizard + FormProcessor

```xml
<!-- {LabelZh} -->
<action name="{actionName}" ajax="component" selectRequired="true">
    <command method="execute"
             class="ext.{company}.{module}.processor.{ActionName}Processor"
             url="/netmarkets/jsp/ext/{company}/{module}/{actionName}.jsp"
             windowType="popup"/>
    <includeFilter name="{ActionName}Filter"/>
</action>
```

覆盖 OOTB：同名 `objecttype` / `action`，只换 `class` / `url`。

---

## 3. 自定义组件库 ActionModel（按钮归属处）

推荐文件：`Ext-customComponents-actionModels.xml`  
（或扩展项目已有的组件库/子菜单汇总文件）

### 3.1 功能组组件

```xml
<!-- {功能组中文说明}：可被多个外部菜单引用 -->
<model name="{componentModel}">
    <!-- {LabelZh} -->
    <action name="{actionName}" type="{objecttype}"/>
    <action name="separator" type="separator"/>
    <!-- 同组其他 action… -->
</model>
```

### 3.2 子菜单组合

```xml
<!-- {子菜单中文说明} -->
<model name="{submenuModel}"
       resourceBundle="ext.{company}.sys.resource.NavigationRB">
    <description>{submenuDescription}</description>
    <action name="{actionName}" type="{objecttype}"/>
    <submodel name="{componentModel}"/>
</model>
```

### 3.3 外部挂载点（只调用组件）

```xml
<!-- {挂载点中文说明}：不直接写自定义 action -->
<model name="{hostModel}" menufor="{menufor}">
    <!-- … 原有 OOTB / 已有项 … -->
    <submodel name="{componentModel}"/>
    <!-- … -->
</model>
```

```xml
<!-- 站点级挂载示例结构 -->
<model name="{hostModel}" incremental="">
    <submodel name="{submenuModel}"/>
</model>
```

actionModels 入口（组件库需被 include，建议排在引用方之前）：

```xml
<include href="config/actions/ext/{company}/Ext-customComponents-actionModels.xml"/>
<!-- 再 include 各外部挂载点文件 -->
```

### 3.4 新增一颗按钮的最小改动

1. actions 文件增加 action  
2. 组件库某个 `<model name="{componentModel}">` 增加一行 `<action …/>`  
3. 若该组件尚未挂载：在 `{hostModel}` 加 `<submodel name="{componentModel}"/>`  
4. **不要**在 `{hostModel}` 里直接加自定义 `type` 的 action  

---

## 4. Resource Bundle

```java
@RBEntry("{Label}")
public static final String XXX_DESC = "{objecttype}.{actionName}.description";
@RBEntry("{Label}")
public static final String XXX_TITLE = "{objecttype}.{actionName}.title";
@RBEntry("{Label}")
public static final String XXX_TIP = "{objecttype}.{actionName}.tooltip";
@RBEntry("height=860,width=800")
@RBPseudo(false)
public static final String XXX_SIZE = "{objecttype}.{actionName}.moreurlinfo";
```

`_zh_CN` 同步 key，文案用 `{LabelZh}`。子菜单标题 key 跟随项目现有 Navigation/菜单 RB 约定。

---

## 5. 简易 JSP

路径：`codebase/netmarkets/jsp/ext/{company}/{module}/{actionName}/index.jsp`  
实现对照当前项目已有页面；向导优先复用项目已有 wizard 写法。

---

## 6. Filter + xconf

```java
package ext.{company}.filter.button;
// 优先继承当前项目已有 Filter 基类
public class {ActionName}Filter extends DefaultSimpleValidationFilter {
    @Override
    public UIValidationStatus preValidateAction(UIValidationKey key, UIValidationCriteria criteria) {
        return UIValidationStatus.ENABLED; // 或 DISABLED / HIDDEN
    }
}
```

```xml
<Option selector="{ActionName}Filter"
        serviceClass="ext.{company}.filter.button.{ActionName}Filter"
        requestor="null"/>
```

部署：`xconfmanager -p` + 重启 Method Server。
