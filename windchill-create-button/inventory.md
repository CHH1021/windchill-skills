# XML 盘点输出格式（使用时必须先展示）

在改任何文件前，按下列结构回复用户。

规则：

- 中文说明优先取 XML 注释；没有则根据 action 名/RB 推断，并标注「推断」
- **内容必须来自当前项目实时扫描**，不要套用其他项目或示例里的具体文件名/action
- 下表中的 `{…}` 仅为占位，展示时替换为扫描结果

---

## 输出模板

```markdown
## 当前 Actions / ActionModels 盘点

### 入口
| 文件 | 说明 |
|------|------|
| {actions入口相对路径} | Actions 总入口 |
| {actionModels入口相对路径} | ActionModels 总入口 |

### Actions 文件
#### `{actions文件名}` — {中文模块说明}
| objecttype | action | 中文 | 类型 | Filter |
|------------|--------|------|------|--------|
| {objecttype} | {actionName} | {中文说明} | {JSP弹窗/Wizard/覆盖OOTB} | {Filter名或-} |

（每个被 include 的 actions 文件各建一节）

### ActionModels 文件

#### 组件库（可组合，自定义按钮只写这里）
##### `{组件库文件名}`
| model | 中文 | 成员（action/submodel） |
|-------|------|-------------------------|
| {componentModel} | {中文} | {action名(中文)} / {submodel名(中文)} … |

#### 外部挂载点（只应引用 submodel）
##### `{挂载点文件名}`
| model | 中文 | 当前引用 | 耦合问题 |
|-------|------|----------|----------|
| {hostModel} | {中文} | submodel: …；action: … | {无 / 存在直接散落的自定义 action，建议收入组件库} |

### 建议挂载方案（本次按钮）
- 新建/复用组件：`{componentModel}`（{中文名}）
- 外部调用：在 `{hostModel}` 增加 `<submodel name="{componentModel}"/>`
```

---

## 扫描要点（不写入用户可见示例内容）

1. 从 actions / actionModels 入口读 `<include>`，再扫 `ext/{company}/` 下 XML  
2. 区分：**组件库 model** vs **外部挂载点 model**  
3. 外部挂载点若出现自定义 `type="ext…"` 的 action，在「耦合问题」列标出  
4. 本次新增按钮的方案写在「建议挂载方案」，仍用当前项目已有命名风格  
