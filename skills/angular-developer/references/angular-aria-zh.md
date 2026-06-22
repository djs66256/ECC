# Angular Aria

Angular Aria（`@angular/aria`）是一套无头、可访问的指令集合，实现了常见的 WAI-ARIA 模式。这些指令处理键盘交互、ARIA 属性、焦点管理和屏幕阅读器支持。

**作为 AI 助手，你的角色是提供 HTML 结构和 CSS 样式**，而指令负责处理复杂的无障碍逻辑。

## 为无头组件添加样式

由于 Angular Aria 的组件是无头的（headless），它们不附带默认样式。你**必须**使用 CSS，根据指令自动应用的 ARIA 属性或结构类来为不同的状态设置样式。

常见的可在 CSS 中定位的 ARIA 属性：

- `[aria-expanded="true"]` / `[aria-expanded="false"]`
- `[aria-selected="true"]`
- `[aria-disabled="true"]`
- `[aria-current="page"]`（用于导航）

---

**关键提示**：在使用此包之前，必须通过包管理器安装它。请确认它已在项目中安装。如有必要，使用 `npm install @angular/aria` 进行安装。

## 1. 手风琴 (Accordion)

将相关内容组织成可展开/折叠的区块。

**用途**：手风琴是一种布局组件，旨在将内容组织成逻辑分组，用户可以一次展开一个分组，以减少内容密集页面上的滚动。适用于常见问题解答、长表单或信息的渐进式展示，但应避免用于主导航或用户需要同时查看多个内容区段的场景。

**导入语句：** `import { AccordionContent, AccordionGroup, AccordionPanel, AccordionTrigger } from '@angular/aria/accordion';`

**指令：** `ngAccordionGroup`、`ngAccordionTrigger`、`ngAccordionPanel`、`ngAccordionContent`（用于延迟加载）。

```ts
@Component({
  selector: 'app-cmp',
  imports: [AccordionContent, AccordionGroup, AccordionPanel, AccordionTrigger],
  template: `...`,
  styles: [],
})
export class App {
  protected readonly title = signal('angular-app');
}
```

```html
<div ngAccordionGroup [multiExpandable]="false">
  <div class="accordion-item">
    <button ngAccordionTrigger panelId="panel-1" class="accordion-header">
      Section 1
      <span class="icon">▼</span>
    </button>
    <div ngAccordionPanel panelId="panel-1" class="accordion-panel">
      <ng-template ngAccordionContent>
        <p>Lazy loaded content here.</p>
      </ng-template>
    </div>
  </div>
</div>
```

**样式策略：**
在触发器上定位 `[aria-expanded]` 属性以旋转图标，并为面板可见性设置样式。

```css
.accordion-header[aria-expanded='true'] .icon {
  transform: rotate(180deg);
}

/* 面板指令处理 DOM 的移除，但你可以为过渡效果设置样式 */
.accordion-panel {
  padding: 1rem;
  border-top: 1px solid #ccc;
}
```

---

## 2. 列表框 (Listbox)

用于显示选项列表的基础指令。适用于可见的选择列表（非下拉菜单）。

**用途**：可见的可选择列表（单选或多选）。

**导入语句：** `import {Listbox, Option} from '@angular/aria/listbox';`

**指令：** `ngListbox`、`ngOption`。

```ts
@Component({
  selector: 'app-cmp',
  imports: [Listbox, Option],
  template: `...`,
  styles: [],
})
export class App {
  protected readonly title = signal('angular-app');
}
```

```html
<!-- 水平或垂直方向 -->
<ul ngListbox [(values)]="selectedItems" orientation="horizontal" [multi]="true">
  <li ngOption value="apple" class="option">Apple</li>
  <li ngOption value="banana" class="option">Banana</li>
</ul>
```

**样式策略：**
针对选中状态定位 `[aria-selected="true"]`，针对聚焦项定位 `:focus-visible` 或 `[data-active]`（Angular Aria 使用 roving tabindex 或 activedescendant）。

```css
.option {
  padding: 8px;
  cursor: pointer;
}
.option[aria-selected='true'] {
  background: #e0f7fa;
  font-weight: bold;
}
/* 由 aria 管理的焦点状态 */
.option:focus-visible {
  outline: 2px solid blue;
}
```

---

## 3. 组合框、选择框和多选 (Combobox, Select, and Multiselect)

这些模式将 `ngCombobox` 与包含 `ngListbox` 的弹出面板结合使用。

- **Combobox（组合框）**：文本输入 + 弹出面板（用于自动补全）。
- **Select（选择框）**：只读组合框 + 单选列表框。
- **Multiselect（多选）**：只读组合框 + 多选列表框。

**用途**：组合框是一种底层基础指令，用于将文本输入与弹出面板同步，构成自动补全、选择框和多选模式的基础逻辑。专用于构建自定义过滤、特殊选择需求，或偏离标准文档组件的输入到弹出面板协调场景。

**导入语句：**

```
  import {Combobox, ComboboxInput, ComboboxPopupContainer} from '@angular/aria/combobox';
  import {Listbox, Option} from '@angular/aria/listbox';
```

**指令：** `ngCombobox`、`ngComboboxInput`、`ngComboboxPopupContainer`、`ngListbox`、`ngOption`。

```html
<!-- 示例：标准选择框 -->
<div ngCombobox [readonly]="true">
  <button ngComboboxInput class="select-trigger">
    {{ selectedValue() || 'Choose an option' }}
  </button>

  <ng-template ngComboboxPopupContainer>
    <ul ngListbox [(values)]="selectedValue" class="dropdown-menu">
      <li ngOption value="option1">Option 1</li>
      <li ngOption value="option2">Option 2</li>
    </ul>
  </ng-template>
</div>
```

**样式策略：**
将弹出面板容器样式设置为浮动在内容上方的下拉菜单（通常与 CDK Overlay 配合使用）。

```css
.select-trigger {
  width: 200px;
  padding: 8px;
  text-align: left;
}
.dropdown-menu {
  list-style: none;
  padding: 0;
  margin: 0;
  border: 1px solid #ccc;
  background: white;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}
```

---

## 4. 菜单和菜单栏 (Menu and Menubar)

用于操作、命令和上下文菜单（不用于表单选择）。

**用途**：菜单栏是一种高级导航模式，用于构建桌面风格的应用程序命令栏（例如文件、编辑、视图），这些命令栏在界面中保持持久显示。最适合将复杂命令组织成逻辑顶级类别，并提供完整的水平键盘支持，但应避免用于简单的独立操作列表或水平空间受限的移动优先布局。

**导入语句：** `import {MenuBar, Menu, MenuContent, MenuItem} from '@angular/aria/menu';`

**指令：** `ngMenuBar`、`ngMenu`、`ngMenuItem`、`ngMenuTrigger`。

```html
<!-- 菜单栏示例 -->
<ul ngMenuBar class="menubar">
  <li ngMenuItem value="file">
    <button ngMenuTrigger [menu]="fileMenu">File</button>
  </li>
</ul>

<ul ngMenu #fileMenu="ngMenu" class="menu">
  <li ngMenuItem value="new">New</li>
  <li ngMenuItem value="open">Open</li>
</ul>
```

**样式策略：**
使用 flexbox 构建菜单栏。根据触发器的状态显示/隐藏子菜单。

```css
.menubar {
  display: flex;
  gap: 10px;
  list-style: none;
  padding: 0;
}
.menu {
  background: white;
  border: 1px solid #ccc;
  padding: 5px 0;
}
.menu li {
  padding: 5px 15px;
  cursor: pointer;
}
```

---

## 5. 标签页 (Tabs)

分层的内容区域，每次只显示一个面板。

**用途**：标签页组件用于将相关内容组织成不同的、可导航的区域，使用户无需离开页面即可在类别或视图之间切换。适用于设置面板、多主题文档或仪表板，但应避免用于顺序工作流（步骤向导）或导航项超过 7-8 个的场景。

**导入语句：** `import {Tab, Tabs, TabList, TabPanel, TabContent} from '@angular/aria/tabs';`

**指令：** `ngTabs`、`ngTabList`、`ngTab`、`ngTabPanel`、`ngTabContent`。

```html
<div ngTabs>
  <ul ngTabList class="tab-list">
    <li ngTab value="profile" class="tab-btn">Profile</li>
    <li ngTab value="security" class="tab-btn">Security</li>
  </ul>

  <div ngTabPanel value="profile" class="tab-panel">
    <ng-template ngTabContent>Profile Settings</ng-template>
  </div>
  <div ngTabPanel value="security" class="tab-panel">
    <ng-template ngTabContent>Security Settings</ng-template>
  </div>
</div>
```

**样式策略：**
在标签按钮上定位 `[aria-selected="true"]`。

```css
.tab-list {
  display: flex;
  border-bottom: 2px solid #ccc;
  list-style: none;
  padding: 0;
}
.tab-btn {
  padding: 10px 20px;
  cursor: pointer;
  border-bottom: 2px solid transparent;
}
.tab-btn[aria-selected='true'] {
  border-bottom-color: blue;
  font-weight: bold;
}
.tab-panel {
  padding: 20px;
}
```

---

## 6. 工具栏 (Toolbar)

将相关控件（如文本格式）分组。

**用途**：工具栏是一种组织组件，旨在将频繁访问的相关控件分组到单个逻辑容器中。最适合通过箭头键导航提升键盘操作效率，并为需要重复操作的工作流（如文本格式化或媒体控制）提供视觉结构。

**导入语句：** `import {Toolbar, ToolbarWidget, ToolbarWidgetGroup} from '@angular/aria/toolbar';`

**指令：** `ngToolbar`、`ngToolbarWidget`、`ngToolbarWidgetGroup`。

```html
<div ngToolbar class="toolbar">
  <div ngToolbarWidgetGroup [multi]="true" role="group" aria-label="Formatting">
    <button ngToolbarWidget value="bold" class="tool-btn">B</button>
    <button ngToolbarWidget value="italic" class="tool-btn">I</button>
  </div>
</div>
```

**样式策略：**
在工具栏中定位 `[aria-pressed="true"]`（用于切换按钮）或 `[aria-checked="true"]`（用于单选组）。

```css
.toolbar {
  display: flex;
  gap: 5px;
  padding: 8px;
  background: #f5f5f5;
}
.tool-btn {
  padding: 5px 10px;
  border: 1px solid #ccc;
}
.tool-btn[aria-pressed='true'],
.tool-btn[aria-checked='true'] {
  background: #ddd;
}
```

---

## 7. 树 (Tree)

显示层次结构数据（文件系统、嵌套导航）。

**用途**：树组件专为导航和显示深度嵌套的层次结构数据而设计，例如文件系统、组织架构图或复杂的站点架构。它应专门用于需要展开或折叠分支的多层关系，但应避免用于平面列表、数据表格或简单的选择菜单。

**导入语句：** `import {Tree, TreeItem, TreeItemGroup} from '@angular/aria/tree';`

**指令：** `ngTree`、`ngTreeItem`、`ngTreeGroup`。

```html
<ul ngTree class="tree">
  <li ngTreeItem value="documents">
    <span class="tree-label">Documents</span>
    <ul ngTreeGroup class="tree-group">
      <li ngTreeItem value="resume">Resume.pdf</li>
    </ul>
  </li>
</ul>
```

**样式策略：**
定位 `[aria-expanded]` 以显示/隐藏子节点或旋转箭头图标。在嵌套组上使用 `padding-left` 以显示层级。

```css
.tree,
.tree-group {
  list-style: none;
  padding-left: 20px;
}
.tree-label::before {
  content: '> ';
  display: inline-block;
  transition: transform 0.2s;
}
li[aria-expanded='true'] > .tree-label::before {
  transform: rotate(90deg);
}
```

## 8. 网格 (Grid)

一个二维的交互式单元格集合，支持通过箭头键进行导航。

**用途**：数据表格、日历、电子表格以及交互式元素的布局模式。
**指令：** `ngGrid`、`ngGridRow`、`ngGridCell`、`ngGridCellWidget`。

```html
<table ngGrid [multi]="true" [enableSelection]="true" class="grid-table">
  <tr ngGridRow>
    <th ngGridCell role="columnheader">Name</th>
    <th ngGridCell role="columnheader">Status</th>
  </tr>
  <tr ngGridRow>
    <td ngGridCell>Project A</td>
    <td ngGridCell [(selected)]="isSelected">
      <button ngGridCellWidget (activated)="onActivate()">Active</button>
    </td>
  </tr>
</table>
```

**样式策略：**
针对选中的单元格定位 `[aria-selected="true"]`，针对活动单元格（roving tabindex）定位 `:focus-visible`，或针对容器定位 `[aria-activedescendant]`。

```css
.grid-table {
  border-collapse: collapse;
}
[ngGridCell] {
  padding: 8px;
  border: 1px solid #ddd;
}
[ngGridCell][aria-selected='true'] {
  background: #e3f2fd;
}
/* 由 roving tabindex 管理的焦点状态 */
[ngGridCell]:focus-visible {
  outline: 2px solid #2196f3;
  outline-offset: -2px;
}
```

## 面向 AI 助手的一般规则

1. **在被要求实现这些特定 ARIA 模式时，绝不使用像 `<select>` 这样的原生 HTML 元素**。应使用 `ng*` 指令。
2. **手动处理 CSS**：记住 `Angular Aria` **不**提供样式。你必须编写 CSS，定位指令自动切换的原生 ARIA 属性（`aria-expanded`、`aria-selected` 等）。
3. **延迟加载**：对于内容繁重的面板，始终在 `ng-template` 中使用提供的结构型指令（`ngAccordionContent`、`ngTabContent`），以确保它们被延迟渲染。
