# Signal Forms（信号表单）

Signal Forms（信号表单）是当目标 Angular 版本支持时推荐用于新表单的方式。它提供了一种使用 Angular Signals 的响应式、类型安全且模型驱动的方式来管理表单状态。

使用 Signal Forms 时，**不要**将 `null` 用作任何字段的值或类型。

## 导入（Imports）

可以从 `@angular/forms/signals` 导入以下内容：

```ts
import {
  form,
  FormField,
  submit,
  // Rules for field state
  disabled,
  hidden,
  readonly,
  debounce,
  // Schema helpers
  applyWhen,
  applyEach,
  schema,
  // Custom validation
  validate,
  validateHttp,
  validateStandardSchema,
  // Metadata
  metadata,
} from '@angular/forms/signals';
```

## 创建表单（Creating a Form）

使用 `form()` 函数配合一个 Signal 模型。表单的结构直接从模型中派生。

```ts
import {Component, signal} from '@angular/core';
import {form, FormField} from '@angular/forms/signals';

@Component({
  // ...
  imports: [FormField],
})
export class Example {
  // 1. Define your model with initial values (avoid undefined)
  userModel = signal({
    name: '', // CRITICAL: NEVER use null or undefined as initial values
    email: '',
    age: 0, // Use 0 for numbers, NOT null
    address: {
      street: '',
      city: '',
    },
    hobbies: [] as string[], // Use [] for arrays, NOT null
  });

  // WRONG - DO NOT DO THIS:
  // badModel = signal({
  //   name: null,      // ERROR: use '' instead
  //   age: null,       // ERROR: use 0 instead
  //   items: null      // ERROR: use [] instead
  // });

  // 2. Create the form
  userForm = form(this.userModel);
}
```

## 验证（Validation）

从 `@angular/forms/signals` 导入验证器。

```ts
import {required, email, min, max, minLength, maxLength, pattern} from '@angular/forms/signals';
```

在传递给 `form()` 的 schema 函数中使用它们：

```ts
userForm = form(this.userModel, (schemaPath) => {
  // Required
  required(schemaPath.name, {message: 'Name is required'});

  // Conditional required.
  required(schemaPath.name, {
    when({valueOf}) {
      return valueOf(schemaPath.age) > 10;
    },
  });
  // when is only available for required
  // Do NOT do this: pattern(p.name, /xxx/, {when /* ERROR */)

  // Email
  email(schemaPath.email, {message: 'Invalid email'});

  // Min/Max for numbers
  min(schemaPath.age, 18);
  max(schemaPath.age, 100);

  // MinLength/MaxLength for strings/arrays
  minLength(schemaPath.password, 8);
  maxLength(schemaPath.description, 500);

  // Pattern (Regex)
  pattern(schemaPath.zipCode, /^\d{5}$/);
});
```

## FieldState 与 FormField：父级调用要求（The Parental Requirement）

理解 **FormField**（结构）和 **FieldState**（实际数据/信号）之间的区别非常重要。

**规则**：你必须**调用**字段作为函数才能访问其状态信号（valid、touched、dirty、hidden 等）。

```ts
// f is a FormField (structural)
const f = form(signal({cat: {name: 'pirojok-the-cat', age: 5}}));

f.cat.name; // FormField: You can't get flags from here!
f.cat.name.touched(); // ERROR: touched() does not exist on FormField

f.cat.name(); // FieldState: Calling it gives you access to signals
f.cat.name().touched(); // VALID: Accessing the signal
f.cat().name.touched(); // ERROR: f.cat() is state, it doesn't have children!
```

在模板中也是如此：

```html
<!-- WRONG: Property 'hidden' does not exist on type 'FormField' -->
@if (bookingForm.hotelDetails.hidden()) { ... }

<!-- RIGHT: Call it first -->
@if (bookingForm.hotelDetails().hidden()) { ... }
```

## Disabled / Readonly / Hidden（禁用/只读/隐藏）

通过在 schema 中使用规则来控制字段状态。

```ts
import {disabled, readonly, hidden} from '@angular/forms/signals';

userForm = form(this.userModel, (schemaPath) => {
  // Conditionally disabled
  disabled(schemaPath.password, ({valueOf}) => !valueOf(schemaPath.createAccount));

  // Conditionally hidden (does NOT remove from model, just marks as hidden)
  hidden(schemaPath.shippingAddress, ({valueOf}) => valueOf(schemaPath.sameAsBilling));

  // Readonly
  readonly(schemaPath.username);
});
```

## 绑定（Binding）

导入 `FormField` 并使用 `[formField]` 指令。

```ts
import {FormField} from '@angular/forms/signals';
```

状态上的所有属性（如 `disabled`、`hidden`、`readonly` 和 `name`）都会自动绑定。**不要**绑定 `name` 字段。

**关键：禁止的属性（FORBIDDEN ATTRIBUTES）**
使用 `[formField]` 时，你**不得**在模板中设置以下属性（无论是静态还是绑定形式）：

- `min`、`max`（改用在 schema 中使用验证器）
- `value`、`[value]`、`[attr.value]`（已由 `[formField]` 处理）
- `[attr.min]`、`[attr.max]`
- `[disabled]`、`[readonly]`（已由 `[formField]` 处理）

不要这样做：`<input min="1" [formField]>` 或 `<input [value]="val" [formField]>`。

```html
<!-- Input -->
<input [formField]="userForm.name" />

<!-- Checkbox -->
<input type="checkbox" [formField]="userForm.isAdmin" />

<!-- Select -->
<select [formField]="userForm.country">
  <option value="us">US</option>
</select>

<!-- userForm.name can NOT be nullable, because input does not accept null-->
<input [formField]="userForm.name" />
```

## 响应式表单（Reactive Forms）

**不要从** `@angular/forms` 中导入 `FormControl`、`FormGroup`、`FormArray` 或 `FormBuilder`。Signal Forms 完全取代了这些概念。Signal Forms 没有 builder。

## 访问状态（Accessing State）

表单中的每个字段都是一个返回其状态的函数。

```ts
// Access the field by calling it
const emailState = this.userForm.email();

// Value (WritableSignal)
const value = this.userForm().value();

// Validation State (Signals)
const isValid = this.userForm().valid();
const isInvalid = this.userForm().invalid();
const errors = this.userForm().errors(); // Array of errors
const isPending = this.userForm().pending(); // Async validation pending

// Interaction State (Signals)
const isTouched = this.userForm().touched();
const isDirty = this.userForm().dirty();

// Availability State (Signals)
const isDisabled = this.userForm().disabled();
const isHidden = this.userForm().hidden();
const isReadonly = this.userForm().readonly();
```

重要提示！确保调用字段以获取其状态。

```ts
form().invalid()
form.field().dirty()
form.field.subfield().touched()
form.a.b.c.d().value()
form.address.ssn().pending()
form().reset()

// The only exception is length:
form.children.length
form.length // NOTE: no parenthesis!
form.client.addresses.length  // No "()"

@for (income of form.addresses; track $index) {/**/}
```

## 提交（Submitting）

使用 `submit()` 函数。它会在运行操作前自动将所有字段标记为已触碰（touched）。

**关键**：传递给 `submit()` 的回调**必须**是 `async` 并且**必须**返回一个 Promise。

```ts
import { submit } from '@angular/forms/signals';

// CORRECT - async callback
onSubmit() {
  submit(this.userForm, async () => {
    // This only runs if the form is valid
    await this.apiService.save(this.userModel());
    console.log('Saved!');
  });
}

// WRONG - missing async keyword
onSubmit() {
  submit(this.userForm, () => {  // ERROR: must be async
    console.log('Saved!');
  });
}
```

## 错误处理（Handling Errors）

`field().errors()` 返回 ValidationError 的错误数组：

```ts
interface ValidationError {
  readonly kind: string;
  readonly message?: string;
}
```

**不要**从验证器中返回 `null`。当没有错误时，返回 `undefined`。

### 上下文（Context）

传递给规则（如 `validate()`、`disabled()`、`applyWhen`）的函数接收一个上下文对象。理解其结构**至关重要**：

```ts
validate(
  schemaPath.username,
  ({
    value, // Signal<T>: Writable current value of the field
    fieldTree, // FieldTree<T>: Sub-fields (if it's a group/array)
    state, // FieldState<T>: Access flags like state.valid(), state.dirty()
    valueOf, // (path) => T: Read values of OTHER fields (tracking dependencies), e.g. valueOf(schemaPath.password)
    stateOf, // (path) => FieldState: Access state (valid/dirty) of OTHER fields, e.g. stateOf(schemaPath.password).valid()
    pathKeys, // Signal<string[]>: Path from root to this field
  }) => {
    // WRONG: if (touched()) ... (touched is not in context)
    // RIGHT: if (state.touched()) ...

    if (value() === 'admin') {
      return {kind: 'reserved', message: 'Username admin is reserved'};
    }
  },
);
```

### 重要提示：路径不是信号（Paths are NOT Signals）

在 `form()` 回调内部，`schemaPath` 及其子路径（例如 `schemaPath.user.name`）**不是**信号，也**不可调用**。

```ts
// WRONG - This will throw an error:
applyWhen(p.ssn, () => p.ssn().touched(), (ssnField) => { ... });

// RIGHT - Use stateOf() to get the state of a path:
applyWhen(p.ssn, ({ stateOf }) => stateOf(p.ssn).touched(), (ssnField) => { ... });

// RIGHT - Use valueOf() to get the value of a path:
applyWhen(p.ssn, ({ valueOf }) => valueOf(p.ssn) !== '', (ssnField) => { ... });
```

### 多项（Multiple Items）

- 使用 `applyEach` 为每个项应用规则。
- **关键**：`applyEach` 回调只接受**一个参数**（项路径），而不是两个：

```ts
// CORRECT - single argument
applyEach(s.items, (item) => {
  required(item.name);
});

// WRONG - do NOT pass index
applyEach(s.items, (item, index) => {
  // ERROR: callback takes 1 argument
  required(item.name);
});
```

- 在模板中使用 `@for` 遍历项。
- 要从数组中移除一个项，直接从数据的数组中移除对应的项即可。
- **`select` 绑定**：你可以绑定 `<select [formField]="form.country">`。确保选项具有 `value` 属性。

### 嵌套的 @for 循环（Nested @for Loops）

**关键**：Angular **没有** `$parent`。在嵌套循环中，将外层索引存储在变量中：

```html
<!-- WRONG - $parent does not exist -->
@for (item of form.items; track $index) { @for (option of item.options; track $index) {
<button (click)="removeOption($parent.$index, $index)">Remove</button>
<!-- ERROR -->
} }

<!-- CORRECT - use let to store outer index -->
@for (item of form.items; track $index; let outerIndex = $index) { @for (option of item.options;
track $index) {
<button (click)="removeOption(outerIndex, $index)">Remove</button>
} }
```

### 禁用表单按钮（Disabling Form Button）

```html
<button [disabled]="form().invalid() || form().pending()" />
<!-- Or -->
<button [disabled]="taxForm.invalid()" />
```

不要在输入上使用 `[disabled]`，`[formField]` 会处理这个。
不要在输入上使用 `[readonly]`，`[formField]` 会处理这个。
如果需要禁用或只读某个字段，请在 schema 中使用 `disabled()` 或 `readonly()` 规则。

### 异步验证（Async Validation）

不要使用 `validate()` 进行异步验证，改用 `validateAsync()`：

**关键**：

1. `params` 选项**必须**是一个返回要验证的值的函数。
2. `onError` 处理器是**必需的**——它不是可选的！

```ts
import {resource} from '@angular/core';
import {validateAsync} from '@angular/forms/signals';

userForm = form(this.userModel, (s) => {
  validateAsync(s.username, {
    // 1. MUST be a function - params takes context and returns the value
    params: ({value}) => value(),

    // 2. Create the resource - factory receives a Signal
    factory: (username) =>
      resource({
        params: username, // Use 'params' in resource()
        loader: async ({params: value}) => {
          await new Promise((resolve) => setTimeout(resolve, 1000));
          return value === 'taken';
        },
      }),

    // 3. Map success to errors
    onSuccess: (isTaken) =>
      isTaken ? {kind: 'taken', message: 'Username is already taken'} : undefined,

    // 4. Handle errors - THIS IS REQUIRED!
    onError: () => ({kind: 'error', message: 'Validation failed'}),
  });
});
```

**错误的示例：**

```ts
// WRONG - params must be a function
validateAsync(s.username, {
  params: s.username, // ERROR: must be ({ value }) => value()
  // ...
});

// WRONG - missing onError (it's required!)
validateAsync(s.username, {
  params: ({value}) => value(),
  factory: (username) =>
    resource({
      /* ... */
    }),
  onSuccess: (result) => (result ? {kind: 'error'} : undefined),
  // ERROR: 'onError' is missing but required!
});
```

### 使用 Resource

**关键**：在 Angular 的 `resource()` 中，使用 `params` 作为输入信号。

```ts
// CORRECT
resource({
  params: mySignal,
  loader: async ({params: value}) => {
    /* ... */
  },
});

// WRONG
resource({
  request: mySignal, // ERROR: should be 'params'
  loader: async ({request}) => {
    /* ... */
  },
});
```

使用 `debounce()` 来延迟 UI 和模型之间的同步。

```ts
import {debounce} from '@angular/forms/signals';

userForm = form(this.userModel, (s) => {
  // Delay model updates by 300ms
  debounce(s.username, 300);
});
```

### 条件验证（Conditional Validation）

```ts
form(
  data,
  (path) => {
    applyWhen(
      name,
      ({value}) => value() !== 'admin',
      (namePath) => {
        validate(namePath.last /* ... */);
        disable(namePath.last /* ... */);
      },
    );
  },
  {injector: TestBed.inject(Injector)},
);
```

`applyWhen` 传递映射到第一个参数的路径。如果你需要父字段，直接将其传递给 `applyWhen`：

```ts
form(
  data,
  (path) => {
    applyWhen(
      cat,
      ({value}) => value().name !== 'admin',
      (catPath) => {
        require(cat.catPath /* ... */);
      },
    );
  },
  {injector: TestBed.inject(Injector)},
);
```

## 常见陷阱（Common Pitfalls）（不要这样做）

| 错误场景（Error Scenario） | 错误做法（WRONG） | 正确做法（RIGHT） |
| :------------------------- | :---------------------------- | :---------------------------------------------------------- |
| **访问标志（Accessing Flags）** | `form.field.valid()` | `form.field().valid()` |
| **访问值（Accessing value）** | `form.field.value()` | `form.field().value()` |
| **设置值（Setting value）** | `form.field.set(x)` | 更新模型信号：`this.model.update(...)` |
| **表单根标志（Form root flags）** | `form.invalid()` | `form().invalid()` |
| **重复调用（Double-calling）** | `form.field()()` | `form.field().value()` |
| **规则上下文（Rules Context）** | `({ touched }) => touched()` | `({ state }) => state.touched()` |
| **调用路径（Calling Paths）** | `applyWhen(p.foo, () => p.foo() === 'x')` | `applyWhen(p.foo, ({ valueOf }) => valueOf(p.foo) === 'x')` |
| **applyWhen 参数** | `applyWhen(condition, () => {...})` | `applyWhen(path, condition, schemaFn)` - 需要3个参数 |
| **数组长度（Array length）** | `form.items().length` | `form.items.length`（结构性的） |
| **多选数组（Multi-select array）** | `<select [formField]="form.tags">` (string[]) | 数组字段使用复选框 |
| **readonly 属性** | `<input readonly [formField]>` | 在 schema 中使用 `readonly()` 规则 |
| **min/max 属性** | `<input min="1" max="10">` | 在 schema 中使用 `min()` 和 `max()` 规则 |
| **value 绑定** | `<input [value]="val">` | 不要将 `[value]` 与 `[formField]` 一起使用 |
| **when 选项** | `pattern(p.x, /.../, {when: ...})` | `when` 仅适用于 `required()` |
| **提交回调（Submit callback）** | `submit(form, () => { ... })` | `submit(form, async () => { ... })` |
| **异步参数（Async params）** | `params: s.field` | `params: ({ value }) => value()` |
| **异步 onError** | 省略 `onError` | `validateAsync` 中 `onError` 是**必需的** |
| **resource() API** | `request: signal` | `params: signal` |
| **applyEach 参数** | `applyEach(s.items, (item, index) => ...)` | `applyEach(s.items, (item) => ...)` |
| **嵌套 @for** | `$parent.$index` | 使用 `let outerIndex = $index` |
| **FormState 导入** | `import { FormState }` | `FormState` 不存在，使用 `FieldState` |
| **模型中的 null** | `signal({ name: null })` | `signal({ name: '' })` 或 `signal({ age: 0 })` |
| **Validate 语法** | `validate(s.field, { value } => ...)` | `validate(s.field, ({ value }) => ...)` |
| **复选框数组（Checkbox Array）** | `[formField]="form.tags"` (string[]) | 复选框**只能**绑定 `boolean` |

## 完整表单示例（Big Form Example）

### `src/app/app.ts`

```ts
import {Component, signal, ChangeDetectionStrategy} from '@angular/core';
import {
  form,
  FormField,
  submit,
  required,
  email,
  min,
  hidden,
  applyEach,
  validate,
} from '@angular/forms/signals';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [FormField],
  templateUrl: './app.html',
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class App {
  model = signal({
    personalInfo: {
      firstName: '',
      lastName: '',
      email: '',
      age: 0,
    },
    tripDetails: {
      destination: 'Mars',
      launchDate: '',
    },
    package: {
      tier: 'economy',
      extras: [] as string[],
    },
    companions: [] as Array<{name: string; relation: string}>,
  });

  bookingForm = form(this.model, (s) => {
    required(s.personalInfo.firstName, {message: 'First name is required'});
    required(s.personalInfo.lastName, {message: 'Last name is required'});
    required(s.personalInfo.email, {message: 'Email is required'});
    email(s.personalInfo.email, {message: 'Invalid email address'});
    required(s.personalInfo.age, {message: 'Age is required'});
    min(s.personalInfo.age, 18, {message: 'Must be at least 18'});

    required(s.tripDetails.destination);
    required(s.tripDetails.launchDate);
    validate(s.tripDetails.launchDate, ({value}) => {
      const date = new Date(value());
      if (isNaN(date.getTime())) return undefined;
      const today = new Date();
      if (date < today) {
        return {kind: 'pastData', message: 'Launch date must be in the future'};
      }
      return undefined;
    });

    // valueOf is used to access values of other fields in rules
    hidden(s.package.extras, ({valueOf}) => valueOf(s.package.tier) === 'economy');

    applyEach(s.companions, (companion) => {
      required(companion.name, {message: 'Companion name required'});
      required(companion.relation, {message: 'Relation required'});
    });
  });

  addCompanion() {
    this.model.update((m) => ({
      ...m,
      companions: [...m.companions, {name: '', relation: ''}],
    }));
  }

  removeCompanion(index: number) {
    this.model.update((m) => ({
      ...m,
      companions: m.companions.filter((_, i) => i !== index),
    }));
  }

  onSubmit() {
    // CRITICAL: submit callback MUST be async
    submit(this.bookingForm, async () => {
      console.log('Booking Confirmed:', this.model());
      // If you need to do async work:
      // await this.apiService.save(this.model());
    });
  }
}
```

### `src/app/app.html`

```html
<form (submit)="onSubmit(); $event.preventDefault()">
  <h1>Interstellar Booking</h1>

  <section>
    <h2>Personal Info</h2>

    <label>
      First Name
      <input [formField]="bookingForm.personalInfo.firstName" />
      @if (bookingForm.personalInfo.firstName().touched() &&
      bookingForm.personalInfo.firstName().errors().length) {
      <span>{{ bookingForm.personalInfo.firstName().errors()[0].message }}</span>
      }
    </label>

    <label>
      Last Name
      <input [formField]="bookingForm.personalInfo.lastName" />
      @if (bookingForm.personalInfo.lastName().touched() &&
      bookingForm.personalInfo.lastName().errors().length) {
      <span>{{ bookingForm.personalInfo.lastName().errors()[0].message }}</span>
      }
    </label>

    <label>
      Email
      <input type="email" [formField]="bookingForm.personalInfo.email" />
      @if (bookingForm.personalInfo.email().touched() &&
      bookingForm.personalInfo.email().errors().length) {
      <span>{{ bookingForm.personalInfo.email().errors()[0].message }}</span>
      }
    </label>

    <label>
      Age
      <input type="number" [formField]="bookingForm.personalInfo.age" />
      @if (bookingForm.personalInfo.age().touched() &&
      bookingForm.personalInfo.age().errors().length) {
      <span>{{ bookingForm.personalInfo.age().errors()[0].message }}</span>
      }
    </label>
  </section>

  <section>
    <h2>Trip Details</h2>

    <label>
      Destination
      <select [formField]="bookingForm.tripDetails.destination">
        <option value="Mars">Mars</option>
        <option value="Moon">Moon</option>
        <option value="Titan">Titan</option>
      </select>
    </label>

    <label>
      Launch Date
      <input type="date" [formField]="bookingForm.tripDetails.launchDate" />
      @if (bookingForm.tripDetails.launchDate().touched() &&
      bookingForm.tripDetails.launchDate().errors().length) {
      <span>{{ bookingForm.tripDetails.launchDate().errors()[0].message }}</span>
      }
    </label>
  </section>

  <section>
    <h2>Package</h2>

    <label>
      <input type="radio" value="economy" [formField]="bookingForm.package.tier" />
      Economy
    </label>
    <label>
      <input type="radio" value="business" [formField]="bookingForm.package.tier" />
      Business
    </label>
    <label>
      <input type="radio" value="first" [formField]="bookingForm.package.tier" />
      First Class
    </label>

    @if (!bookingForm.package.extras().hidden()) {
    <div>
      <h3>Extras</h3>
      <!-- Multi-select for arrays must use select multiple -->
      <select multiple [formField]="bookingForm.package.extras">
        <option value="wifi">WiFi</option>
        <option value="gym">Gym</option>
      </select>
    </div>
    }
  </section>

  <section>
    <h2>Companions</h2>
    <button type="button" (click)="addCompanion()">Add Companion</button>

    @for (companion of bookingForm.companions; track $index) {
    <div>
      <input [formField]="companion.name" placeholder="Name" />
      @if (companion.name().touched() && companion.name().errors().length) {
      <span>{{ companion.name().errors()[0].message }}</span>
      }

      <input [formField]="companion.relation" placeholder="Relation" />
      @if (companion.relation().touched() && companion.relation().errors().length) {
      <span>{{ companion.relation().errors()[0].message }}</span>
      }

      <button type="button" (click)="removeCompanion($index)">Remove</button>
    </div>
    }
  </section>

  <button [disabled]="bookingForm().invalid()">Submit</button>
</form>
```

## 构建错误恢复（Recovering from Build Errors）

如果遇到构建错误，以下是最常见的修复方法：

### `Property 'value' does not exist on type 'FieldTree'`

**问题**：直接在不先调用字段的情况下访问 `.value()`。

```ts
// WRONG
const val = this.form.field.value();
// RIGHT
const val = this.form.field().value();
```

### `Property 'set' does not exist on type 'FieldTree'`

**问题**：尝试在表单树上设置值。Signal Forms 是模型驱动的。

```ts
// WRONG
this.form.address.street.set('Main St');
// RIGHT - update the model signal instead
this.model.update((m) => ({...m, address: {...m.address, street: 'Main St'}}));
```

### `Type 'string[]' is not assignable to type 'string'`

**问题**：将 `[formField]` 绑定到数组字段，但使用了单值 `<select>`。

```html
<!-- WRONG - assignees is string[], select expects string -->
<select [formField]="form.assignees">
  ...
</select>

<!-- RIGHT - Use select multiple for array fields -->
<select multiple [formField]="form.assignees">
  <option value="us">US</option>
</select>
```
