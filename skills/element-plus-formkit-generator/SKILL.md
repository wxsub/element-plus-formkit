---
name: "element-plus-formkit-generator"
description: "Generate Vue 3 form code with element-plus-formkit, the config-driven Element Plus form component. Triggered when the user needs to build, create, modify or refactor any form — from an uploaded image, a text description, or any other requirement."
---

# element-plus-formkit Form Generator

`element-plus-formkit` (v1.1.5, MIT) is a **data-driven form component for Vue 3 + Element Plus**. You describe the fields in a `config` array and render the whole form with one tag:

```vue
<formkit :config="formConfig" v-model="formData" />
```

Render tree produced by the component:

```
<div.element-plus-formkit>                      <- non-prop attrs (class/style/id) land here
+- <el-config-provider :locale :size>           <- locale from setConfigure('lang'), `size` prop
   +- <el-form :model="formData">               <- label-position, disabled, rules
      +- <el-row :gutter="gap.col" :style="rowGap">
         +- <slot name="prepend" />
         +- <el-col :span="item.span || 24/columns" v-bind="item.col">     <- one per visible config item
         |  +- <el-form-item :label :label-width :prop="item.key" :rules="item.rules">
         |     +- <module v-model="formData[item.key]" :options :disabled v-bind="{...item.props, ...item.events}" @change />
         |     +- <slot name="[item.key]" :row :value :size />
         |     +- <p class="item-hint" v-html="item.hint" />
         +- <el-col style="width:auto"><slot name="append" :value="formData" /></el-col>
   +- <slot name="content" :config />           <- outside <el-form>
```

Everything in this document is verified against the package source. **Only use the `type` values and APIs documented here** — anything else renders an "Unable to find module: xxx" placeholder or silently does nothing.

**Contents**

1. Workflow
2. Module catalog (`type`)
3. Config item reference
4. `<formkit>` component API (props / events / exposes / slots)
5. Code generation patterns
6. Layout & special cases
7. Standalone exports, global config, custom modules
8. Output format & hard rules
9. Pitfalls (verify before delivering)
10. Complete example

## 1. Workflow

### Step 1 — Analyze the requirement

From the image / description / existing code, list every field and note:

- **Label** — exact display text (e.g. "Department Name")
- **Control** — text, textarea, number, select, radio, checkbox, switch, date, upload… → map in Section 2
- **Required** — red asterisk `*` / explicit requirement → add `rules`
- **Options** — all options for select / radio / checkbox / cascader (static or remote)
- **Value shape** — string / number / boolean / array / date string, plus the initial value
- **Layout** — columns per row, full-width rows (`span: 24`), groups / sections, label position
- **Behaviour** — conditional visibility, on-change side effects, validation rules, submit / reset

### Step 2 — Check project setup (never touch files the user did not ask for)

- Peer requirements: `vue@^3`, `element-plus@^2` (`pnpm add element-plus-formkit`). Element Plus components used in slots (`el-button`, `el-col`…) must be globally registered or auto-imported by the host project.
- The stylesheet must be imported **once** in the app entry (`main.ts`): `import 'element-plus-formkit/dist/index.css'`. Never import it inside individual form components.
- Global setup (also app entry, optional): `setConfigure('upload', …)` before using any upload field, `setConfigure('lang', …)`, `registerModule(…)`, `app.component('formkit', formkit)` for global registration (otherwise import `formkit` in each SFC).
- **File scope**: if the user names a file / code block, modify only that file. If none is named, **ask which file to generate or modify before writing any code**. If `main.ts` setup is missing, tell the user exactly what to add instead of editing it yourself.

### Step 3 — Generate

1. Map every control to a module `type` (Section 2).
2. Write the config array (Section 3) with layout (Section 6).
3. Write the Vue component (Section 5) — import `formkit`, type the ref as `FormKitExposed`, validate with `try/catch`.
4. Self-check against Section 9 before presenting.

## 2. Module catalog (`type`)

Exactly **21** modules are registered. The `options` format differs per module — check the last column.

| `type` | Renders | `v-model` value | Options format |
|---|---|---|---|
| `input` | ElInput | `string` | — |
| `inputNumber` | ElInputNumber | `number` | — |
| `autocomplete` | ElAutocomplete | `string` | `props.fetchSuggestions` |
| `inputTag` | ElInputTag | `string[]` | — |
| `select` | ElSelect + ElOption | any, `any[]` when `multiple` | `{ name, id }` |
| `selectV2` | ElSelectV2 | any, `any[]` when `multiple` | EP-native `{ value, label }` |
| `remoteSearchSelect` | ElSelect (remote) | any, `any[]` when `multiple` | from `requester(query)` |
| `treeSelect` | ElTreeSelect | any, `any[]` when `multiple` | tree `{ id, name, children }` |
| `cascader` | ElCascader | path array (leaf only with `emitPath: false`) | EP-native `{ value, label, children }` |
| `address` | ElCascader (lazy) | path array | from `requester(pid, level)` |
| `popover` | ElPopover + ElCascaderPanel | `id` / `id[]` | tree `{ id, name, children }` |
| `radio` | ElRadioGroup | any | `{ name, id, disabled? }` |
| `checkbox` | ElCheckboxGroup | `any[]` | `{ name, id }` |
| `switch` | ElSwitch | `activeValue` / `inactiveValue` | — |
| `datePicker` | ElDatePicker | string / `[start, end]` for ranges | — |
| `timePicker` | ElTimePicker | string / `[start, end]` with `isRange` | — |
| `timeSelect` | ElTimeSelect | `'HH:mm'` string | — |
| `upload` | built-in uploader | `string` (limit 1) / `string[]` | — |
| `mention` | ElMention | `string` | `{ name, id }` |
| `rate` | ElRate | `number` | — |
| `slider` | ElSlider | `number` / `[min, max]` with `range` | — |

**How `props` reach the component** — everything in `props` is `v-bind`-ed onto the module. Wrapper modules (`select`, `radio`, `address`, `datePicker`, …) forward unknown attributes to the underlying Element Plus component, so **EP attributes can be written directly in `props` in camelCase or kebab-case** (`clearable`, `filterable`, `valueFormat`, `'show-word-limit'`…). Modules that are the EP component itself (`input`, `switch`, `cascader`, …) receive them directly. Module-specific props (`level`, `labelKey`, `onChoose`, `showAllCheck`, …) also go in `props`.

> **Do NOT invent types.** There is no `textarea`, `dict`, `colorPicker`, `vCascader`, `image`, `editor`, `button`… Use `input` + `props.type`, a `#[key]` slot, or `registerModule`.

### 2.1 Basic

| Visual element | Config |
|---|---|
| Single-line text | `type: 'input'`, `props: { placeholder, clearable, maxlength, showWordLimit, prefixIcon }` |
| Multi-line textarea | `type: 'input'`, `props: { type: 'textarea', rows: 4, maxlength: 200, showWordLimit: true }` |
| Password | `type: 'input'`, `props: { type: 'password', showPassword: true }` (value is plain text) |
| Number | `type: 'inputNumber'`, `props: { min, max, step, precision, controlsPosition: 'right', prefix: '¥', suffix: 'kg' }` — `prefix`/`suffix` are HTML strings rendered in ElInputNumber's `#prefix`/`#suffix` slots |
| Autocomplete | `type: 'autocomplete'`, `props: { fetchSuggestions: (query, cb) => cb([{ value: 'Apple' }]), triggerOnFocus: false }` (does not consume `options`) |
| Tag input | `type: 'inputTag'`, `props: { placeholder, max: 5, trigger: 'Enter' }` → `string[]`; needs element-plus ≥ 2.9.0 |

### 2.2 Selection

**`select`** — `options: [{ name: 'Enabled', id: 1 }]`. Option labels are rendered with `v-html` (HTML allowed). With `props.multiple` the value is an array (defaults to `[]`). Module prop `onChoose(value, selectedLabel, options)` fires after ElSelect `change`. All native ElSelect slots are forwarded (`#key-prefix`, `#key-empty`, `#key-header`, `#key-footer`, `#key-tag`, `#key-loading`).

```ts
{ type: 'select', label: 'Status', key: 'status',
  options: [{ name: 'Enabled', id: 1 }, { name: 'Disabled', id: 0 }],
  props: { placeholder: 'Please select', clearable: true, filterable: true,
           onChoose: (value, selectedLabel, options) => {} } }
```

**`selectV2`** — ElSelectV2 for very long lists. Options are EP-native `{ value, label, disabled? }`. To reuse `{ name, id }` data set `props: { props: { label: 'name', value: 'id' } }` (ElSelectV2's own `props` option).

**`remoteSearchSelect`** — search-as-you-type ElSelect (`filterable remote reserve-keyword` built in). `requester(query)` runs on every non-empty query; `handler(response)` maps the result to `{ name, id }` items. `props.placeholder` defaults to `'请输入'`. `props.initialValue` is passed to the `requester` on mount (echo / 回显 of an existing id). `props.onChoose(option | option[])` receives the matched **option object(s)** — not the value. `props.labelKey`/`props.valueKey` override keys.

```ts
{ type: 'remoteSearchSelect', label: 'Customer', key: 'customerId',
  requester: (query: string) => searchCustomers(query),
  handler: (res: any) => res?.items || [],
  props: { placeholder: 'Type to search', initialValue: '', onChoose: (item) => {} } }
```

**`treeSelect`** — `options: [{ id: 1, name: 'Root', children: [{ id: 11, name: 'Child' }] }]`, keys via `props.labelKey` / `props.valueKey` (defaults `name` / `id`). ElTreeSelect attributes go straight into `props`: `multiple`, `checkStrictly`, `showCheckbox`, `defaultExpandAll`, `filterable`, `nodeKey`… If you pass `props.props` (tree prop mapping) it **replaces** the module's `{ value, label }` mapping — include `value`/`label` in it yourself. Supports `requester`/`handler` (return tree data).

**`cascader`** — `options` are EP-native `{ value, label, children }`. ElCascader's `props` option via `props: { props: { multiple: true, checkStrictly: true, emitPath: false } }` (store only the leaf value with `emitPath: false`). Supports `requester`/`handler` (return EP-native nodes).

**`address`** — lazy ElCascader for regions. `requester(pid, nodeLevel)` must return `{ id, name, leaf? }[]` (`leaf` is optional; computed from `level`). `props.level` = number of selectable levels **starting at 0**: `0` province only, `1` province + city, `2` province + city + district (default `1`). `props.cascaderProps` overrides the internal lazy config (e.g. `{ emitPath: false }` to store only the leaf id). The root call uses `pid = -1, nodeLevel = 0`; child nodes get `pid = parent.value`. Value = path array by default. Also exported as the standalone `Address` component.

**`popover`** — ElCascaderPanel inside a click ElPopover. `options: [{ id, name, children }]`; panel options via `props.props` (double `props`), e.g. `{ multiple: true }` or `{ emitPath: false }`. `props.placeholder` is the trigger text; ElPopover attrs (`placement`, `trigger`, `width`, `popperClass`) go in `props`. Selected labels are joined with ` ｜ ` (plus ` +N` when more than 5). Auto-closes after a selection only when `props.props.multiple === false` is set explicitly. Also exported as the standalone `Popover` component.

**`radio`** — `options: [{ name: 'Male', id: 1, disabled: true }]`; `props.type: 'button'` renders ElRadioButton (per-option `disabled` works in the default style only). ElRadioGroup attrs (`disabled`, `size`, `textColor`, `fill`) are forwarded.

**`checkbox`** — `options: [{ name, id }]`, value `any[]`. `props.showAllCheck: true` adds a "全选 / Select All" checkbox with indeterminate state. Per-option styling via `props.styles` (inline style object). No other ElCheckboxGroup attrs are forwarded (see Section 9).

**`switch`** — `props: { activeValue: 1, inactiveValue: 0, inlinePrompt: true, activeText: 'Y', inactiveText: 'N' }`.

### 2.3 Date / time

| Visual element | Config | Value |
|---|---|---|
| Date | `type: 'datePicker'`, `props: { valueFormat: 'YYYY-MM-DD', placeholder }` | `'2025-01-31'` |
| Date + time | `props: { type: 'datetime', valueFormat: 'YYYY-MM-DD HH:mm:ss' }` | `'2025-01-31 10:00:00'` |
| Date range | `props: { type: 'daterange', valueFormat: 'YYYY-MM-DD', startPlaceholder, endPlaceholder, rangeSeparator: '-' }` | `['2025-01-01', '2025-01-31']` |
| Date-time range | `props: { type: 'datetimerange', valueFormat: 'YYYY-MM-DD HH:mm:ss' }` | `[start, end]` |
| Month / year / week / dates | `props: { type: 'month' \| 'year' \| 'week' \| 'dates' \| 'months' \| 'years' }` | |
| Time | `type: 'timePicker'`, `props: { format: 'HH:mm', valueFormat: 'HH:mm' }` | `'10:30'` |
| Time range | `type: 'timePicker'`, `props: { isRange: true, startPlaceholder, endPlaceholder }` | `['09:00', '18:00']` |
| Fixed time list | `type: 'timeSelect'`, `props: { start: '08:00', end: '18:00', step: '00:30' }` | `'08:30'` |

`datePicker` applies `width: 100%` inline by default so it aligns with other modules. Do **not** add `class: '!w-full'`; pass `style` only if you need another width (yours is merged after the default). Native ElDatePicker slots are forwarded (`#key-default`, `#key-header`, `#key-footer`, `#key-range-separator`).

### 2.4 Advanced

**`mention`** — ElMention (`@` mentions; element-plus ≥ 2.8.0). `options: [{ name, id }]` or `requester`/`handler`; `props: { type: 'textarea', rows: 4, placeholder }`; keys via `props.labelKey` / `props.valueKey`. Events: `events: { search, select, 'whole-remove' }`.

**`rate`** — `props: { max: 5, allowHalf: true, showText: true, clearable: true }` → number.

**`slider`** — `props: { min: 0, max: 100, step: 1, showInput: true, range: true, marks }` → number or `[min, max]`.

### 2.5 Option key mapping (`labelKey` / `valueKey`)

`select`, `radio`, `checkbox`, `mention`, `treeSelect`, `remoteSearchSelect`, `address`, `popover` read the label from `name` and the value from `id` by default. Override **inside `props`**:

```ts
{ type: 'select', label: 'Status', key: 'status',
  options: [{ text: 'Enabled', code: 1 }],
  props: { labelKey: 'text', valueKey: 'code' } }
```

(`cascader` and `selectV2` use EP-native keys instead — see 2.2.)

### 2.6 Dynamic options (`requester` + `handler`)

For every module **except** `address` / `remoteSearchSelect` / `upload`, formkit runs the requester itself: on mount and again whenever the `config` array changes (deep watch — e.g. swapping the requester function refetches). `requester` may be a function (called with no args) or a Promise / value; the result goes through `handler(response)` (or is used as-is) and is stored in `buckets[key]`, then passed to the module as `options`. Static `options` on the item take precedence over fetched data. On failure: `buckets[key] = []`, `console.error`, and `@error` fires.

```ts
{ type: 'select', label: 'Department', key: 'deptId',
  requester: () => getDepartments(),                 // a Promise works too
  handler: (res: any) => res?.items || [],           // must produce the module's option format
  props: { placeholder: 'Please select' } }
```

Works for `select`, `radio`, `checkbox`, `mention`, `treeSelect`, `popover`, `cascader`, `selectV2` — anything with `options`. The fetched list is also available via `formRef.value.buckets.deptId`.

### 2.7 Standalone requester modules

`address`, `remoteSearchSelect` and `upload` handle requests themselves. formkit **moves** a top-level `requester`/`handler` into the module's `props` (unless already there), so you may write them at item level **or** inside `props` — both work. They are never auto-executed by formkit (except `remoteSearchSelect` echoing `initialValue` and `address` lazy-loading on open). A failing requester here is **not** reported through `@error` — handle it inside the requester.

### 2.8 Upload module (`type: 'upload'`)

```ts
{
  type: 'upload', label: 'Avatar', key: 'avatar',
  props: {
    accept: 'image/*',          // default 'image/*'; also '.pdf,.docx', 'video/*' …
    limit: 1,                   // default 1; -1 = unlimited; > 1 enables multiple selection
    width: 80, height: 80,      // thumbnail / trigger box size (px)
    fileSize: 2,                // MB; 0 = unlimited (oversized files are skipped with a warning)
    autoUpload: true,           // keep true — there is no API to trigger a pending upload later
    beforeUpload: async (fileItem) => {},          // fileItem = { file, isImage, status, progress, temporaryPath }
    afterUpload: (response) => response.data.url,  // map the requester response to the stored path; falsy => marked failed
    isCustom: false             // true => default slot becomes the trigger: <template #avatar-default>…</template>
  }
}
```

- Value: `string` (URL/path) when `limit === 1` (empty string when removed), `string[]` otherwise.
- Images (`jpg|jpeg|png|gif|webp|svg|ico` extension or `image/*` file) show as thumbnails with preview; PDF/Word show document icons; other files show a folder icon; click opens the file in a new tab. Every item has a remove button; progress is shown as a circle while uploading.
- The upload request **must be configured once globally** (app entry) — never per form:

```ts
import { setConfigure } from 'element-plus-formkit'

setConfigure('upload', async (file: File, { onProgress }) => {
  const form = new FormData()
  form.append('file', file)
  const { data } = await http.post('/upload', form, {
    onUploadProgress: (e) => onProgress?.({ loaded: e.loaded, total: e.total ?? 0 })
  })
  return data.url            // string; or return anything and map it with props.afterUpload
})
```

### 2.9 Async loading

All modules are async components. On first render each module shows a small skeleton block (`<Suspense>` fallback). If the installed element-plus lacks a component (`ElMention`, `ElInputTag`…), formkit logs a console warning and renders nothing for that field — it is not a build error, so make sure the version requirement is met.

## 3. Config item reference

Every object in `config` is a `ConfigInterface`:

```ts
interface ConfigInterface {
  type?: string                 // module name from Section 2 (omit only when the field is rendered purely by a #[key] slot)
  key: string                   // REQUIRED — property name on the v-model object (see 3.1)
  label?: string                // plain text (see 3.2)
  span?: number                 // 1–24 — el-col span; default 24 / columns
  col?: Partial<ColProps>       // extra el-col props: { xs, sm, md, lg, xl, offset, push, pull }
  labelWidth?: number | 'auto'  // per-item label width (only when label-position is left/right)
  disabled?: boolean            // disables the module (exceptions in Section 9)
  visible?: boolean | object | object[]   // conditional rendering (6.3)
  hint?: string                 // help text under the control, rendered with v-html
  options?: object[]            // static options in the module's format (wins over requester data)
  rules?: FormItemRule[]        // el-form-item rules (3.3)
  events?: object               // module event listeners (6.6)
  props?: object                // v-bind'ed onto the module: EP attributes + module-specific props
  requester?: Function | object // data loader (2.6 / 2.7); object = an already-created Promise
  handler?: Function            // (response) => options
  prefix?: string               // declared on the type but NOT used by formkit — ignore it
}
```

### 3.1 `key` rules

- **Required and unique.** It is used as the `v-for` key, module ref name, `el-form-item prop`, `buckets` key and slot name.
- **Flat only — no dots.** `el-form-item :prop` treats dots as a path into the model, but formkit writes `formData[key]` literally, so `user.name` creates the property `"user.name"` while validation looks for `formData.user.name`. Use `userName` instead.
- **Declare every key on the initial data object** (e.g. `reactive({ name: '', deptId: null })`) *before* the form renders. Element Plus records initial values when a form item mounts, so keys added later are not reset by `resetFields()` and `required` rules validate `undefined` instead of an empty string.
- Keys become slot names (`#[key]`, `#[key]-prefix`), so keep them valid identifiers (`camelCase`) without `-`.

### 3.2 `label`

- **Plain text only.** Element Plus renders it with `toDisplayString`, so `label: '<b>Name</b>'` shows the tags literally. (formkit strips tags only to measure `'auto'` label width.)
- Empty / missing label → no label element is rendered, the control takes the full column, and `labelWidth` is ignored for that item.
- A rule with `required: true` adds the red asterisk automatically (ElForm default); with `labelWidth: 'auto'` the asterisk is included in the measured width.

### 3.3 `rules`

`FormItemRule` is the subset of async-validator rules understood by `el-form-item`:

```ts
interface FormItemRule {
  trigger?: string | string[]           // 'blur' | 'change'; default = ElForm's (blur for inputs, change for selects)
  required?: boolean
  message?: string                      // error text
  min?: number; max?: number; len?: number
  pattern?: RegExp
  validator?: (rule, value, callback: (error?: Error) => void) => void
}
```

```ts
{ type: 'input', key: 'name', label: 'Name',
  rules: [
    { required: true, message: 'Please enter the name', trigger: 'blur' },
    { min: 2, max: 20, message: '2–20 characters', trigger: 'blur' } ] }

{ type: 'input', key: 'phone', label: 'Phone',
  rules: [ { required: true, message: 'Please enter the phone number' },
           { pattern: /^1[3-9]\d{9}$/, message: 'Invalid phone number', trigger: 'blur' } ] }

{ type: 'input', key: 'confirmPassword', label: 'Confirm password',
  rules: [ { validator: (rule, value, cb) =>
              value === formData.password ? cb() : cb(new Error('Passwords do not match')),
            trigger: 'blur' } ] }
```

- formkit calls `clearValidate([key])` for a field whenever it emits `change` and whenever the `config` array changes, so the error disappears as soon as the user corrects the value.
- Form-level rules can be passed with the `rules` prop (`:rules="{ name: [...] }"`) — they are forwarded to `<el-form rules>` and merged by Element Plus.
- Other async-validator fields (`type`, `whitespace`, `enum`…) are passed through at runtime but not declared on `FormItemRule`; cast the rule (`as FormItemRule`) if you need them.

## 4. `<formkit>` component API

### 4.1 Props

| Prop | Type | Default | Description |
|---|---|---|---|
| `modelValue` **(required)** | `Object` | — | The form data object. Each module is bound with `v-model="modelValue[item.key]"`, so values are written **in place** — pass a `reactive()` object (or a `ref` holding one). `update:modelValue` is declared but **never emitted**. |
| `config` | `ConfigInterface[]` | `[]` | Field definitions (Section 3). May be a `computed()` — visibility, options and requesters react to it. |
| `rules` | `object` | `{}` | Form-level rules forwarded to `<el-form rules>`: `{ [key]: FormItemRule[] }`. Only forwarded when non-empty. |
| `disabled` | `boolean` | `false` | Forwarded to `<el-form disabled>` — disables every EP form component rendered inside, including slots. Exception: `upload` ignores it (Section 9). |
| `labelPosition` | `'top' \| 'left' \| 'right'` | `'top'` | Label placement. `labelWidth` only matters for `left` / `right`. |
| `labelWidth` | `number \| 'auto'` | `120` | Label width for `left`/`right`. `'auto'` sizes each label to its own text (+ required asterisk), re-measured after fonts load and on config/size change. |
| `columns` | `number \| string` | `1` | Items without `span` get `span = 24 / columns`. Use divisors of 24 (`1, 2, 3, 4, 6, 8, 12`); other numbers produce fractional spans and break the grid — set `span` explicitly instead. |
| `gap` | `{ col?: number, row?: number }` | `null` | `col` = el-row gutter (px, default `10`), `row` = CSS `row-gap` (px, default `12`). |
| `size` | `'' \| 'small' \| 'default' \| 'large'` | `'default'` | Passed to `<el-config-provider :size>` → applies to every EP component inside the form and is exposed to `#[key]` slots as `size`. |

**Attribute fall-through**: non-prop attributes (`class`, `style`, `id`, `data-*`) land on the root `<div class="element-plus-formkit">`. Other `<el-form>` attributes (`inline`, `hide-required-asterisk`, `status-icon`, `scroll-to-error`, `scroll-into-view-options`, `validate-on-rule-change`…) are **not** forwarded — only `model`, `disabled`, `rules` and `label-position` reach `<el-form>`. Use `scrollToField()` after a failed validation instead of `scroll-to-error`.

### 4.2 Events

| Event | Payload | Fires |
|---|---|---|
| `update` | `{ event, config }` | When a module emits `change` — i.e. Element Plus `change` (blur / Enter for inputs, selection for selects, pick for dates). `event` is the EP payload (the new value for most components). Exceptions: `checkbox` and `upload` never emit a value `change`, so `event` there is the native DOM `Event` bubbling from the inner `<input>` (upload: when files are picked, not when the upload finishes); `popover` never fires. In those cases read `formData[config.key]`. **Not** fired on keystrokes — use `events.input` (6.6) for that. |
| `error` | `{ key, error, requester }` | A config-level `requester` (non-standalone modules, 2.6) throws / rejects. The field's options fall back to `[]`. |
| `update:modelValue`, `update:config` | — | Declared but never emitted. |

```ts
const onFieldUpdate = ({ event, config }: { event: any, config: ConfigInterface }) => {
  if (config.key === 'deptId') formData.userId = null        // cascade reset
}
const onRequestError = ({ key, error }: { key: string, error: any }) => {
  ElMessage.error(`Failed to load options for "${key}"`)
  console.error(error)
}
```

### 4.3 Exposed methods (`FormKitExposed`)

```ts
interface FormKitExposed {
  validate: FormInstance['validate']           // (callback?) => Promise — REJECTS with { [key]: [{ message, field }] } when invalid and no callback is given
  validateField: (key: string) => Promise<any> // validates one field; also rejects when invalid
  clearValidate: FormInstance['clearValidate'] // (props?: FormItemProp | FormItemProp[]) => void
  resetFields: (props?: FormItemProp | FormItemProp[]) => void   // restores the values present when the form items mounted + clears validation
  setInitialValues: (values: Record<string, any>) => void        // change what resetFields() restores (element-plus >= 2.13.1 only — throws on older versions)
  scrollToField: (key: string) => void           // scrolls the field's form-item into view
  buckets: Record<string, any>                   // reactive map of requester results: buckets.deptId
  fields: FormItemContext[]                      // snapshot taken during setup — usually []; don't rely on it
}
```

```ts
const formRef = ref<FormKitExposed>()

async function onSubmit() {
  try {
    await formRef.value?.validate()               // resolves only when every rule passes
    await api.save({ ...toRaw(formData) })        // pass a plain copy, not the reactive proxy
  } catch (invalidFields) {
    const first = Object.keys(invalidFields || {})[0]
    if (first) formRef.value?.scrollToField(first)
  }
}

// Callback style — never rejects:
formRef.value?.validate((ok) => { if (ok) submit() })
```

### 4.4 Slots

| Slot | Scope | Position / notes |
|---|---|---|
| `prepend` | — | First child of the `<el-row>`, before the fields. Content is **not** wrapped in a column — wrap it yourself: `<el-col :span="24">`. |
| `append` | `{ value }` (= formData) | Last child of the `<el-row>`, inside `<el-col style="flex:none; width:auto">` — put buttons directly here; they sit right after the last field on the same row (and wrap to a new row when that field spans 24). For a button bar that is always on its own row use `content`. |
| `content` | `{ config }` | After `</el-form>`, still inside `el-config-provider` (so `size` applies). Good place for a submit bar rendered outside the form grid. |
| `[key]` | `{ row, value, size }` | Rendered **inside** the field's `el-form-item`, after the module. When the item has a `type` the slot is *appended* beside the module (e.g. a "Send code" button next to an input); when `type` is omitted the slot *replaces* the module entirely (custom control, but validation / label still work through `el-form-item`). |
| `[key]-[slot]` | module slot props | Forwarded into the module: `#sex-prefix`, `#avatar-default` (upload trigger with `isCustom: true`), `#birthday-default`… Every slot whose name starts with `${key}-` is passed through. |

```vue
<formkit v-model="formData" :config="formConfig">
  <!-- button beside the input (input stays rendered) -->
  <template #verifyCode>
    <el-button :disabled="counting" @click="sendCode">{{ counting ? `${seconds}s` : 'Send code' }}</el-button>
  </template>

  <!-- replaces the module: a custom control for key "signature" (no `type` in its config) -->
  <template #signature="{ value }">
    <SignaturePad :model-value="value" @update:model-value="formData.signature = $event" />
  </template>

  <!-- forwarded to ElInput of key "name" -->
  <template #name-prefix><el-icon><User /></el-icon></template>

  <!-- custom upload trigger -->
  <template #avatar-default><el-button>Choose avatar</el-button></template>
</formkit>
```

## 5. Code generation patterns

### 5.1 Component template

```vue
<template>
  <formkit
    ref="formRef"
    v-model="formData"
    :config="formConfig"
    label-position="right"
    label-width="auto"
    :columns="2"
    :gap="{ col: 12, row: 16 }"
    @update="onFieldUpdate"
    @error="onRequestError">
    <template #prepend>
      <el-col :span="24"><h3 class="section-title">Basic information</h3></el-col>
    </template>
    <template #append>
      <el-button type="primary" :loading="submitting" @click="onSubmit">Save</el-button>
      <el-button @click="onReset">Reset</el-button>
    </template>
  </formkit>
</template>
```

- Default `label-position` is `top`; use `right`/`left` + `label-width="auto"` when the design shows labels beside controls.
- Only include `@update` / `@error` when the requirement needs them.

### 5.2 Script

```vue
<script setup lang="ts">
import { reactive, ref } from 'vue'
import { ElMessage } from 'element-plus'
import formkit, { type ConfigInterface, type FormKitExposed } from 'element-plus-formkit'
import { formConfig } from './employeeFormConfig'      // 5.3

// every key of the config is declared up-front with the right empty value
const formData = reactive<Record<string, any>>({
  name: '', phone: '', deptId: null, gender: 1, hireDate: '', salary: null,
  active: true, avatar: '', remark: ''
})
const formRef = ref<FormKitExposed>()
const submitting = ref(false)

async function onSubmit() {
  try {
    await formRef.value?.validate()
  } catch { return }                                     // invalid — errors are already shown in the form
  submitting.value = true
  try {
    await api.saveEmployee({ ...formData })
    ElMessage.success('Saved')
  } finally {
    submitting.value = false
  }
}

function onReset() {
  formRef.value?.resetFields()
}

function onFieldUpdate({ config }: { event: any, config: ConfigInterface }) {
  if (config.key === 'deptId') {
    const deptOptions = formRef.value?.buckets.deptId || []
    formData.deptName = deptOptions.find((o: any) => o.id === formData.deptId)?.name ?? ''
  }
}

function onRequestError({ key }: { key: string }) {
  ElMessage.error(`Failed to load options for "${key}"`)
}
</script>
```

- `reactive()` is convenient because formkit never emits `update:modelValue`; `ref({...})` works the same way (`formData.value.name` in script).
- Import `formkit` as the **default** export. The named `formkit` export that appears in some type declarations does not exist at runtime.
- If the component is registered globally (`app.component('formkit', formkit)`), drop the import.

### 5.3 Config file

Keep the config in its own typed file so it can be reused (e.g. search form vs. edit form):

```ts
// employeeFormConfig.ts
import type { ConfigInterface } from 'element-plus-formkit'

export const formConfig: ConfigInterface[] = [
  { type: 'input', key: 'name', label: 'Name',
    rules: [{ required: true, message: 'Please enter the name', trigger: 'blur' }],
    props: { placeholder: 'Please enter', clearable: true, maxlength: 50 } },
  { type: 'select', key: 'deptId', label: 'Department',
    requester: () => getDepartments(),                    // () => Promise<{ id, name }[]>
    props: { placeholder: 'Please select', clearable: true, filterable: true } },
  { type: 'input', key: 'remark', label: 'Remark', span: 24,
    props: { type: 'textarea', rows: 3, maxlength: 200, showWordLimit: true },
    hint: 'Optional — max 200 characters.' }
]
```

When options / rules depend on other values, use `computed` — `visible`, `disabled`, `options` and `rules` are all read reactively:

```ts
const formConfig = computed<ConfigInterface[]>(() => [
  { type: 'radio', key: 'gender', label: 'Gender', options: genderOptions,
    props: { type: 'button' } },
  { type: 'input', key: 'extra', label: 'Extra', visible: formData.gender === 2,  // already reactive — no `computed` wrapper needed
    rules: formData.gender === 2 ? [{ required: true, message: 'Required for gender 2' }] : [] }
])
```

`visible` is evaluated inside formkit's `computed`, so writing plain expressions (not getter functions) is correct.

## 6. Layout & special cases

### 6.1 Columns, `span` and `col`

- Every item is an `<el-col>`: width = `span` (1–24) or `24 / columns` when `span` is omitted. Use `span: 24` for full rows (textareas, upload rows, wide range pickers).
- `col` is bound onto the same `<el-col>` **after** `span`, so it can override the width per breakpoint and add offsets:

```ts
{ type: 'input', key: 'remark', label: 'Remark',                       // responsive without `columns`
  col: { xs: 24, sm: 24, md: 12, lg: 8, xl: 6 } }
{ type: 'input', key: 'note', label: 'Note', span: 12, col: { offset: 6 } }   // 12 wide, pushed 6 columns
```

- `gap.col` is the el-row gutter (px of horizontal padding per column, default 10); `gap.row` is the CSS `row-gap` (default 12). `el-form-item` has `margin: 0` inside formkit, so `gap.row` is the only vertical spacing.
- `labelPosition="top"` puts labels above controls; `left`/`right` + `label-width` when the design shows labels beside controls.

### 6.2 Label width priority (`label-position` left / right only)

1. item `labelWidth` is a **number** → that width (`120` → `120px`)
2. item has an **empty label** → no label rendered, no width
3. item `labelWidth === 'auto'` **or** form `labelWidth === 'auto'` → measured width of that label (text + required asterisk)
4. otherwise → the form's `labelWidth` number

Only numbers and `'auto'` are accepted (prop validator); `'150px'` strings are not.

### 6.3 `visible` — conditional fields

```ts
visible: false                                           // static
visible: { key: 'gender', value: 2 }                     // formData.gender === 2
visible: { key: 'enableExtra' }                          // truthy — !!formData.enableExtra
visible: [{ key: 'a', value: 1 }, { key: 'b', value: 2 }] // ANY of the conditions (OR)
```

- Hidden items are **removed from the DOM**: their module unmounts, their `rules` are no longer validated, but their `requester` still runs (requesters are evaluated on the full `config`).
- `value` is compared with `===` (primitives only). For negation / complex logic use a `computed` config (`visible: formData.status !== 'draft'`).
- Any other type (string, number) logs `visible field has been set, but it is not an [array, object, Boolean]!` and shows the item.

### 6.4 `disabled`

- **Item level** `disabled: true` → passed to the module and forwarded to the EP component by wrapper modules. Exceptions: `checkbox` does not forward it (set `disabled: true` on the option objects instead: `options: [{ name, id, disabled: true }]`); `upload` has no `disabled` at all.
- **Form level** `disabled` prop → `<el-form disabled>` → every EP form component inside (fields **and** slot content) is disabled through Element Plus' form context. `upload` still ignores it — use `visible` or a `#[key]` slot to block uploads.
- For a single disabled field, prefer item `disabled`; for read-only forms, the form prop.

### 6.5 `hint`

`hint` is rendered as `<p class="item-hint" v-html="hint">` inside the form item, under the control: 12px grey (`#888`), full width. HTML is allowed (`hint: 'Max <b>2 MB</b>'`). It also works for `type`-less items rendered by a `#[key]` slot.

### 6.6 `events` — module listeners

```ts
{ type: 'input', key: 'title', label: 'Title',
  events: {
    input: (value: string) => {},            // every keystroke  -> onInput
    'visible-change': (visible) => {},       // ElSelect etc.   -> onVisibleChange
    blur: (e: FocusEvent) => {},             // -> onBlur
    onChange: (v) => {}                      // keys already starting with "on" are used as-is
  } }
```

Keys are normalised: `change` / `onChange` → `onChange`, `'visible-change'` → `onVisibleChange`. They are bound **after** `props` (`{ ...props, ...events }`), so `events.change` overrides `props.onChange`. Listeners reach the EP component through the wrapper's attr forwarding. Typical events: ElInput `input`/`blur`/`focus`/`clear`/`keydown`, ElSelect `visible-change`/`remove-tag`/`clear`/`blur`, ElCascader `expand-change`/`visible-change`, mention `search`/`select`/`whole-remove`, ElDatePicker `panel-change`/`visible-change`. `events.change` fires **in addition to** `@update`.

### 6.7 Section headers and grouped forms

Option A — one `<formkit>` per section, all sharing the same data object (call `validate()` on every instance, or use one ref per section):

```vue
<formkit v-model="formData" :config="basicConfig" :columns="2">
  <template #prepend><el-col :span="24"><h3 class="section-title">Basic information</h3></el-col></template>
</formkit>
<formkit v-model="formData" :config="workConfig" :columns="3">
  <template #prepend><el-col :span="24"><h3 class="section-title">Work information</h3></el-col></template>
  <template #append>
    <el-button type="primary" @click="submitAll">Save</el-button>
  </template>
</formkit>
```

Option B — a single form with header items: a config item without `type` renders only its `#[key]` slot, so it becomes a free row:

```ts
{ key: 'sectionWork', span: 24 }              // no type, no validation
```
```vue
<template #sectionWork><h3 class="section-title">Work information</h3></template>
```

Keys of headers must still be unique; don't declare them in `formData` (nothing is bound).

### 6.8 Bundled utility classes

`element-plus-formkit/dist/index.css` ships a few global helpers you can use in `props.class` and slots: `.ellipsis`, `.ellipsis-2` … `.ellipsis-5`, `.w-full`, `.h-full`, `.text-center`, `.text-red` (#FC4870), `.text-warning` (#E6A23C), `.text-white`, `.cursor-pointer`. If the host project uses Tailwind / UnoCSS with the same class names, the stylesheet loaded last wins — prefer explicit styles when a conflict is possible.

## 7. Standalone exports, global config, custom modules

### 7.1 Package exports

```ts
import formkit, {                          // default export = the <formkit> component
  setConfigure, getConfigure,              // global configuration (7.2)
  registerModule, modules,                 // module registry (7.3)
  Upload, Address, Popover,                // standalone field components (7.4)
  Uploader,                                // upload helper class (7.5)
  pluginObject,                            // { setConfigure, getConfigure, registerModule, getModules } — plain object, NOT a Vue plugin (no install)
  type ConfigInterface, type FormKitExposed, type configType, type CustomModuleRegistry
} from 'element-plus-formkit'

import type { FormItemRule, UploadRequester, UploadRequesterOptions, UploadProgress, ValidSize,
              ElementPlusLocale, TreeOption, ElementPlusFormkitPlugin } from 'element-plus-formkit/types/formkit-types'
```

App entry:

```ts
// main.ts
import { createApp } from 'vue'
import ElementPlus from 'element-plus'
import 'element-plus/dist/index.css'
import formkit, { setConfigure } from 'element-plus-formkit'
import 'element-plus-formkit/dist/index.css'        // required once — component styles + utilities

setConfigure('upload', uploadFile)                  // before the app mounts (7.2)
setConfigure('lang', zhCn)                          // optional

createApp(App)
  .use(ElementPlus)
  .component('formkit', formkit)                    // global registration; otherwise import formkit per SFC
  .mount('#app')
```

### 7.2 `setConfigure(key, value)` / `getConfigure(key)`

| Key | Type | Default | Notes |
|---|---|---|---|
| `'upload'` | `(file: File, { onProgress }) => Promise<string \| any>` (`UploadRequester`) | `null` | The upload implementation used by every `upload` module and by the standalone `Upload`. Call it once in the app entry — before the first upload field renders. Call `onProgress({ loaded, total })` from your request's progress event to drive the progress circle. Return the URL string, or return anything and map it with `props.afterUpload`. |
| `'lang'` | Element Plus locale object (`import zhCn from 'element-plus/es/locale/lang/zh-cn'`, `en`…) | `zhCn` | Passed to `<el-config-provider :locale>` and used for built-in texts ("全选" / "Select All", placeholders). The `popover` module reads it **once when it loads**, so set it in `main.ts` before the first form renders; changing it later only affects ElConfigProvider. |

### 7.3 Custom modules — `registerModule(type, component)`

```ts
import { registerModule } from 'element-plus-formkit'
import ColorPickerModule from './ColorPickerModule.vue'
registerModule('colorPicker', ColorPickerModule)     // overriding a built-in name logs "Overriding built-in module: xxx"
```

`modules` (exported registry instance): `modules.getModule(type)`, `modules.getAllModules()`, `modules.registerModule(type, component)`.

What formkit passes to **every** module (built-in or custom):

| Binding | Value |
|---|---|
| `modelValue` + `onUpdate:modelValue` | `formData[key]` — the module **must** emit `update:modelValue` |
| `options` | `conf.options || buckets[key]` — may be `undefined`; declare the prop so it does not fall through to the DOM |
| `disabled` | `conf.disabled` — may be `undefined` |
| `v-bind="{ ...conf.props, ...conf.events }"` | all `props` plus normalised listeners (`onChange`, `onInput`…) |
| `@change` | formkit's internal handler (`@update` event + `clearValidate`). Forward `$attrs` to the inner EP component (its `change` reaches formkit through the forwarded listener) or emit `change` yourself |
| slots named `${key}-*` | forwarded with the module's slot props |
| `ref` | `module-${key}` — internal; use `buckets` / `#[key]` slots instead of module refs |

```vue
<!-- ColorPickerModule.vue — makes type: 'colorPicker' available -->
<script setup lang="ts">
import { ElColorPicker } from 'element-plus'
defineOptions({ inheritAttrs: false })               // forward attrs to the inner control yourself
const props = defineProps({
  modelValue: { type: String, default: null },
  options: { type: Array, default: () => [] },       // formkit passes :options to every module
  disabled: Boolean
})
const emit = defineEmits(['update:modelValue'])
</script>
<template>
  <el-color-picker
    :model-value="modelValue" :disabled="disabled" v-bind="$attrs"
    @update:model-value="emit('update:modelValue', $event)" />
</template>
```

```ts
{ type: 'colorPicker', key: 'themeColor', label: 'Theme color', props: { showAlpha: true } }
```

### 7.4 Standalone components `Upload`, `Address`, `Popover`

Use them inside your own `<el-form>` when you don't want a config-driven form:

| Component | `v-model` | Own props | Also accepts |
|---|---|---|---|
| `Upload` | `string` (limit 1) / `string[]` | `limit` (1, `-1` unlimited), `accept` ('image/*'), `width` / `height` (80), `fileSize` (MB, 0 = unlimited), `autoUpload` (true), `beforeUpload(fileItem)`, `afterUpload(response)`, `isCustom` (false → `#default` slot is the trigger) | requires `setConfigure('upload', …)`; emits only `update:modelValue` |
| `Address` | path array (or leaf id with `cascaderProps.emitPath: false`) | `requester(pid, level)` (required), `level` (1), `cascaderProps` ({}), `labelKey` ('name'), `valueKey` ('id') | all ElCascader attrs (`clearable`, `placeholder`…) and slots |
| `Popover` | `id` / `id[]` | `options` (`{ id, name, children }[]`), `labelKey`, `valueKey`, `loading` (false) | ElPopover attrs (`placement`, `width`, `trigger`, `disabled`) + `placeholder` (trigger text) + panel props via `:props="{ multiple: true, emitPath: false }"` |

```vue
<script setup lang="ts">
import { reactive } from 'vue'
import { Upload, Address, Popover, setConfigure } from 'element-plus-formkit'
setConfigure('upload', (file, { onProgress }) => uploadFile(file, onProgress))
const form = reactive({ avatar: '', region: [], deptIds: [] })
</script>
<template>
  <Upload v-model="form.avatar" :file-size="5" accept="image/png" />
  <Address v-model="form.region" :requester="getRegions" :level="2" :cascader-props="{ emitPath: false }" />
  <Popover v-model="form.deptIds" :options="deptTree" :props="{ multiple: true }" placeholder="Select departments" />
</template>
```

### 7.5 `Uploader` class

```ts
import { Uploader } from 'element-plus-formkit'

const uploader = new Uploader()                        // uses setConfigure('upload'); new Uploader(myRequester) overrides it per instance
uploader.setProgressListener((percentage: number) => {})   // 0–100, computed from onProgress({ loaded, total })
uploader.setCompleteListener((response: any) => {})       // raw requester result
uploader.setErrorListener((error: any) => {})
uploader.isValidFileType(file, '.pdf,.docx,image/*')      // boolean — same check the upload module applies to `accept`
await uploader.action(file)                               // runs the requester; result arrives through the listeners
uploader.destroy()                                       // removes the listeners
```

`new Uploader()` throws `[FileUploader] Upload requester is not configured…` in the browser when neither the global config nor a constructor requester exists. Without any listener, `action()` is a no-op besides running the request.

### 7.6 Types

| Type | Import | Use |
|---|---|---|
| `ConfigInterface`, `FormItemRule` | `'element-plus-formkit'` | type the config array |
| `FormKitExposed` | `'element-plus-formkit'` | `ref<FormKitExposed>()` |
| `configType` | `'element-plus-formkit'` | `{ upload?: UploadRequester \| null, lang: ElementPlusLocale }` |
| `CustomModuleRegistry` | `'element-plus-formkit'` | shape of `modules` (`registerModule`, `getModule`, `getAllModules`) |
| `UploadRequester`, `UploadRequesterOptions`, `UploadProgress`, `UploadProgressHandler` | `'element-plus-formkit/types/formkit-types'` | type the upload function |
| `ValidSize`, `ElementPlusLocale`, `TreeOption`, `ElementPlusFormkitPlugin` | `'element-plus-formkit/types/formkit-types'` | misc |

The docs also show `import type { Instance } from 'element-plus-formkit'`; it is derived from an internal path and degrades to `any` in consumer projects — use `FormKitExposed` instead.
## 8. Output format & hard rules

### 8.1 New form — deliver in this order

1. **Field mapping** — a compact table: `label → type → key → value type / initial value → rules → options source → span`. Call out anything that cannot be mapped 1:1 and the chosen workaround (`input` + `props.type`, slot, `registerModule`).
2. **Config** — `xxxFormConfig.ts` exporting a typed `ConfigInterface[]` when the form has more than ~3 fields or will be reused (search form / edit form). Small forms may inline the array in the SFC.
3. **Component** — `XxxForm.vue` following 5.1 / 5.2 (`ref<FormKitExposed>`, guarded `validate()`, reset, `@update` / `@error` only when needed).
4. **Setup notes** — only what is missing in the project: stylesheet import, `setConfigure('upload', …)`, `setConfigure('lang', …)`, global registration, element-plus version for `mention` / `inputTag`, "fake" types replaced.

When **modifying** an existing form, show only the changed config items / slots with a one-line explanation — do not regenerate untouched code.

### 8.2 Conventions

- Files: `PascalCase` + `Form` (`EmployeeForm.vue`), config `camelCase` + `FormConfig.ts` (`employeeFormConfig.ts`).
- Keys `camelCase`, unique, flat; every key declared on the initial data object with a proper empty value: `''` (text), `null` (select / date / number), `[]` (multi-select, checkbox, tags), `false` or the inactive value (switch).
- Labels, placeholders and rule messages in the user's language (built-in texts follow `setConfigure('lang')`).
- Every date / time field gets a `valueFormat` so the model holds strings.
- `rules` carry `message` and an explicit `trigger` (`blur` for text, `change` for selects); cross-field checks use `validator`.
- Buttons in `#append` (same row as the last field) or `content` (own row below the form); section titles in `#prepend` wrapped in `<el-col :span="24">`.
- `<script setup lang="ts">`; `reactive()` (or `ref()`) data; hoist `requester` / `handler` functions so they keep a stable identity (the config is deep-watched — a new function refetches).

### 8.3 Hard rules

- Use **only** the `type` values in Section 2 (or ones registered with `registerModule`). Never `textarea`, `dict`, `colorPicker`, `vCascader`, `image`, `editor`, `button`.
- `<formkit>` never emits `update:modelValue`; don't write `@update:modelValue`. `@update` is `change`-based — use `events.input` for keystrokes.
- Never call `validate()` / `validateField()` without `try/catch` or a callback.
- Type the ref as `FormKitExposed`, not `Instance`.
- Import the library CSS **once** in the app entry; never inside a form component. Never edit `main.ts` unless asked — list the exact lines the user should add.
- Don't modify files the user did not mention (and never touch `node_modules`); if no target file is given, ask before writing.
- Keep config declarative: `visible` / `disabled` are values, not functions.

## 9. Pitfalls (verify before delivering)

| Symptom | Cause | Fix |
|---|---|---|
| "Unable to find module: xxx" rendered in the form | unknown `type` | Section 2 types only, or `registerModule` |
| Unhandled promise rejection on submit | `validate()` / `validateField()` reject when invalid and no callback | `try { await validate() } catch { return }` or `validate(ok => …)` |
| Label shows `<b>Name</b>` literally | `label` is plain text | plain text; rich content via `#[key]` slot |
| `@update` not firing while typing | `@update` listens to `change` | `events: { input: … }` |
| `@update` `event` is a DOM `Event` (checkbox / upload) or never fires (popover) | those modules don't emit a value `change` | read `formData[config.key]`; `watch` the value for popover |
| `resetFields()` restores `undefined` for a key | key missing on the initial object when the form item mounted | declare every key up-front |
| Edit form: `resetFields()` goes back to the empty defaults | initial values are captured at mount, before data loads | after loading call `setInitialValues(loaded)` (element-plus ≥ 2.13.1 — throws on older versions) or remount with `:key` after data arrives |
| `TypeError: …setInitialValues is not a function` | element-plus < 2.13.1 | don't call it; upgrade or reset manually |
| Validation looks for `formData.user.name`, but the data has `"user.name"` | dotted `key` | flat keys |
| Items wrap oddly / fractional widths | `columns` not a divisor of 24 (`5`, `7`) or passed as a string | `1, 2, 3, 4, 6, 8, 12`, or explicit `span` |
| `select` / `radio` / `checkbox` / `mention` / `treeSelect` options blank | option objects are not `{ name, id }` | `props: { labelKey, valueKey }` or map in `handler` |
| `cascader` / `selectV2` blank | they need EP-native `{ value, label }` | map in `handler` / `props.props` |
| Existing value shows as the raw id | options load after the value is set | normal — label appears once options arrive; for `remoteSearchSelect` pass `initialValue` |
| `inputNumber` shows empty when the value is `0` | module getter is `modelValue \|\| null` | known limitation — treat 0 as empty or override with `registerModule` |
| Upload click does nothing / `[FileUploader] Upload requester is not configured` | `setConfigure('upload')` missing or called after the field rendered | set in `main.ts` before mount |
| `disabled` ignored by `upload`, or by a `checkbox` item | upload has no disabled; checkbox doesn't forward item `disabled` | `visible: false`, per-option `disabled: true`, or the form-level `disabled` (checkbox only) |
| Built-in texts still Chinese after `setConfigure('lang', en)` | `popover` reads the locale at module load | set `lang` in `main.ts` |
| `fields` is `[]` | snapshot taken during setup | iterate `config` instead |
| `mention` / `inputTag` missing + console warning about the component | element-plus too old | ≥ 2.8.0 (`mention`), ≥ 2.9.0 (`inputTag`) |
| Custom module renders but `@update` / validation clearing doesn't work | module forwards neither `$attrs` nor `change` | `v-bind="$attrs"` on the inner EP component or `emit('change')` |
| `import { formkit } from 'element-plus-formkit'` is `undefined` | only a default export exists at runtime | `import formkit from 'element-plus-formkit'` |
| `app.use(pluginObject)` warns | `pluginObject` is not a Vue plugin | `app.component('formkit', formkit)` |
| Controls unstyled | stylesheet not imported | `import 'element-plus-formkit/dist/index.css'` once in the app entry |
| Requester refires on every render | `requester` recreated inside a `computed` / template | hoist the function; keep `config` references stable |

## 10. Complete example

```ts
// employeeFormConfig.ts
import type { ConfigInterface } from 'element-plus-formkit'
import { getDepartments } from '@/api/dept'          // () => Promise<{ list: { id: number, name: string }[] }>

export const employeeFormConfig: ConfigInterface[] = [
  { type: 'input', key: 'name', label: 'Name',
    rules: [{ required: true, message: 'Please enter the name', trigger: 'blur' }],
    props: { placeholder: 'Please enter', clearable: true, maxlength: 50 } },

  { type: 'input', key: 'phone', label: 'Phone',
    rules: [{ required: true, message: 'Please enter the phone number', trigger: 'blur' },
            { pattern: /^1[3-9]\d{9}$/, message: 'Invalid phone number', trigger: 'blur' }],
    props: { placeholder: 'Please enter', clearable: true, maxlength: 11 } },

  { type: 'select', key: 'deptId', label: 'Department',
    rules: [{ required: true, message: 'Please select a department', trigger: 'change' }],
    requester: () => getDepartments(),                 // -> { list: [...] }
    handler: (res: any) => res?.list ?? [],            // -> [{ id, name }]
    props: { placeholder: 'Please select', clearable: true, filterable: true } },

  { type: 'radio', key: 'gender', label: 'Gender',
    options: [{ name: 'Male', id: 1 }, { name: 'Female', id: 2 }],
    props: { type: 'button' } },

  { type: 'datePicker', key: 'hireDate', label: 'Hire date',
    props: { type: 'date', valueFormat: 'YYYY-MM-DD', placeholder: 'Pick a date',
             disabledDate: (d: Date) => d.getTime() > Date.now() } },

  { type: 'inputNumber', key: 'salary', label: 'Salary',
    props: { min: 0, max: 999999, precision: 2, step: 100, controlsPosition: 'right',
             prefix: '¥', placeholder: 'Monthly salary', style: { width: '100%' } } },

  { type: 'switch', key: 'active', label: 'Active',
    props: { activeValue: 1, inactiveValue: 0, inlinePrompt: true, activeText: 'Y', inactiveText: 'N' } },

  { type: 'upload', key: 'avatar', label: 'Avatar', span: 24,
    props: { accept: 'image/*', limit: 1, width: 80, height: 80, fileSize: 2,
             afterUpload: (res: any) => res?.data?.url } },

  { type: 'input', key: 'remark', label: 'Remark', span: 24,
    props: { type: 'textarea', rows: 3, maxlength: 200, showWordLimit: true, placeholder: 'Optional' },
    hint: 'Max 200 characters.' }
]
```

```vue
<!-- EmployeeForm.vue -->
<template>
  <formkit
    ref="formRef"
    v-model="formData"
    :config="employeeFormConfig"
    label-position="right"
    label-width="auto"
    :columns="2"
    :gap="{ col: 12, row: 18 }"
    @update="onFieldUpdate"
    @error="onRequestError">
    <template #prepend>
      <el-col :span="24"><h3 class="section-title">Employee</h3></el-col>
    </template>
    <template #append>
      <el-button type="primary" :loading="submitting" @click="onSubmit">Save</el-button>
      <el-button @click="onReset">Reset</el-button>
    </template>
  </formkit>
</template>

<script setup lang="ts">
import { reactive, ref } from 'vue'
import { ElMessage } from 'element-plus'
import formkit, { type ConfigInterface, type FormKitExposed } from 'element-plus-formkit'
import { employeeFormConfig } from './employeeFormConfig'
import { saveEmployee } from '@/api/employee'                // the app's own API: (data) => Promise<void>

const formData = reactive<Record<string, any>>({
  name: '', phone: '', deptId: null, deptName: '', gender: 1,
  hireDate: '', salary: null, active: 1, avatar: '', remark: ''
})
const formRef = ref<FormKitExposed>()
const submitting = ref(false)

async function onSubmit() {
  try {
    await formRef.value?.validate()
  } catch (invalidFields) {
    const first = Object.keys(invalidFields || {})[0]
    if (first) formRef.value?.scrollToField(first)
    return
  }
  submitting.value = true
  try {
    await saveEmployee({ ...formData })               // spread: send a plain copy
    ElMessage.success('Saved')
  } finally {
    submitting.value = false
  }
}

function onReset() {
  formRef.value?.resetFields()
}

function onFieldUpdate({ event, config }: { event: any, config: ConfigInterface }) {
  if (config.key === 'deptId') {
    const dept = (formRef.value?.buckets.deptId || []).find((o: any) => o.id === event)
    formData.deptName = dept?.name ?? ''
  }
}

function onRequestError({ key }: { key: string }) {
  ElMessage.error(`Failed to load options for "${key}"`)
}
</script>
```

App entry prerequisites (see 7.1): `import 'element-plus-formkit/dist/index.css'`, `setConfigure('upload', uploadFile)` (the `avatar` field needs it), optional `setConfigure('lang', …)`, optional `app.component('formkit', formkit)`.
