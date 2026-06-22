---
translated_from: template-driven-forms.md
translated_at: 2026-06-22
---

# 模板驱动表单 (Template-Driven Forms)

模板驱动表单使用双向数据绑定 (`[(ngModel)]`)，在模板发生变化时更新组件中的数据模型，反之亦然。它们非常适合简单的表单场景，通过在 HTML 模板中使用指令来管理表单状态和验证。

## 核心指令 (Core Directives)

模板驱动表单依赖于 `FormsModule`，它提供了以下关键指令：

- `NgModel`：协调表单元素值与数据模型之间的变更（`[(ngModel)]`）。
- `NgForm`：自动创建一个顶层 `FormGroup`，绑定到 `<form>` 标签。
- `NgModelGroup`：创建一个嵌套的 `FormGroup`，绑定到一个 DOM 元素。

## 设置 (Setup)

首先，在你的组件或模块中导入 `FormsModule`。

```ts
import {Component} from '@angular/core';
import {FormsModule} from '@angular/forms';

@Component({
  selector: 'app-user-form',
  imports: [FormsModule],
  templateUrl: './user-form.component.html',
})
export class UserForm {
  user = {name: '', role: 'Guest'};

  onSubmit() {
    console.log('Form submitted!', this.user);
  }
}
```

## 构建表单模板 (Building the Form Template)

### 使用 `[(ngModel)]` 进行双向绑定 (Two-Way Binding)

在输入元素上使用 `[(ngModel)]`。**每个使用 `[(ngModel)]` 的元素必须有一个 `name` 属性。** Angular 使用 `name` 属性将控件注册到父级 `NgForm`。

```html
<form #userForm="ngForm" (ngSubmit)="onSubmit()">
  <!-- Basic Input -->
  <div>
    <label for="name">Name:</label>
    <input type="text" id="name" required [(ngModel)]="user.name" name="name" #nameCtrl="ngModel" />
  </div>

  <!-- Select Box -->
  <div>
    <label for="role">Role:</label>
    <select id="role" [(ngModel)]="user.role" name="role">
      <option value="Admin">Admin</option>
      <option value="Guest">Guest</option>
    </select>
  </div>

  <!-- Submit Button (disabled if form is invalid) -->
  <button type="submit" [disabled]="!userForm.form.valid">Submit</button>
</form>
```

## 表单与控件状态 (Form and Control State)

Angular 会根据状态自动为控件和表单应用 CSS 类：

| 状态 (State)        | 为真时的 CSS 类 (Class if True) | 为假时的 CSS 类 (Class if False) |
| :------------------ | :------------------------------ | :------------------------------- |
| 已访问 (Visited)    | `ng-touched`                    | `ng-untouched`                   |
| 值已变更 (Value Changed) | `ng-dirty`                  | `ng-pristine`                    |
| 值有效 (Value is Valid)  | `ng-valid`                  | `ng-invalid`                     |
| 已提交 (Form Submitted) | `ng-submitted`（仅限 `<form>`） | -                              |

你可以使用这些类在 CSS 中提供视觉反馈：

```css
.ng-valid[required],
.ng-valid.required {
  border-left: 5px solid #42a948; /* green */
}
.ng-invalid:not(form) {
  border-left: 5px solid #a94442; /* red */
}
```

## 验证与错误消息 (Validation and Error Messages)

要按条件显示错误消息，将 `ngModel` 指令导出到一个模板引用变量（例如 `#nameCtrl="ngModel"`）。

```html
<input type="text" id="name" required [(ngModel)]="user.name" name="name" #nameCtrl="ngModel" />

<!-- Show error only if the control is invalid AND (touched OR dirty) -->
@if (nameCtrl.invalid && (nameCtrl.dirty || nameCtrl.touched)) {
<div class="alert alert-danger">
  @if (nameCtrl.errors?.['required']) {
  <div>Name is required.</div>
  }
</div>
}
```

## 提交表单 (Submitting the Form)

1. 在 `<form>` 元素上使用 `(ngSubmit)` 事件。
2. 使用 `NgForm` 模板引用变量（例如 `[disabled]="!userForm.form.valid"`）将提交按钮的禁用状态绑定到整个表单的有效性。

## 重置表单 (Resetting the Form)

要以编程方式将表单重置为初始状态（清除值和验证标志），请调用 `NgForm` 实例上的 `reset()` 方法。

```html
<button type="button" (click)="userForm.reset()">Reset</button>
```
