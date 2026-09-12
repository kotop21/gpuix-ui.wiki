This document provides a complete reference for all components, icons, hooks, and types available in `ui/` and `icon/`.

---

## 1. Theme (`ui/theme.ts`)

Exported as `theme` (object) and `Theme` (type).

### `theme.colors`

* **Surface**: `bg` (`#09090b`), `fg` (`#fafafa`), `border` (`#27272a`)
* **Card**: `card` (`#121215`), `cardFg` (`#fafafa`), `cardHover` (`#27272a`)
* **Popover**: `popover` (`#18181b`), `popoverFg` (`#fafafa`)
* **Interactive**:
* `primary` (`#ffffff`), `primaryFg` (`#09090b`), `primaryHover` (`#e4e4e7`)
* `secondary` (`#27272a`), `secondaryFg` (`#fafafa`), `secondaryHover` (`#3f3f46`)
* `muted` (`#27272a`), `mutedFg` (`#a1a1aa`)
* `accent` (`#27272a`), `accentFg` (`#fafafa`)
* `destructive` (`#7f1d1d`), `destructiveFg` (`#fef2f2`), `destructiveHover` (`#991b1b`)
* `success` (`#15803d`)


* **Form**: `input` (`#18181b`), `ring` (`#d4d4d8`)

### `theme.radius`

* `sm`: `4`, `md`: `6`, `lg`: `8`, `full`: `9999`

---

## 2. Layout (`ui/layout.tsx`)

### `<Flex/>`

General flexbox container.

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `children` | `ReactNode` | **Required** | Child elements |
| `direction` | `"row" | "column"` | `"row"` | Flex direction |
| `align` | `"start" | "center" | "end" | "stretch"` | `"stretch"` | Cross-axis alignment |
| `justify` | `"start" | "center" | "end" | "between" | "around"` | `"start"` | Main-axis alignment |
| `gap` | `number` | `0` | Spacing between items |
| `style` | `StyleDesc` | `{}` | Custom GPUI style descriptors |

### `<Row/>`

Horizontal flex container preset (`direction="row"`).

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `children` | `ReactNode` | **Required** | Child elements |
| `align` | `"start" | "center" | "end" | "stretch"` | `"center"` | Cross-axis (Y) alignment |
| `justify` | `"start" | "center" | "end" | "between"` | `"start"` | Main-axis (X) alignment |
| `gap` | `number` | `8` | Spacing in pixels |
| `style` | `StyleDesc` | `{}` | Custom GPUI style descriptors |

### `<Column/>`

Vertical flex container preset (`direction="column"`).

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `children` | `ReactNode` | **Required** | Child elements |
| `align` | `"start" | "center" | "end" | "stretch"` | `"stretch"` | Cross-axis (X) alignment |
| `justify` | `"start" | "center" | "end" | "between"` | `"start"` | Main-axis (Y) alignment |
| `gap` | `number` | `8` | Spacing in pixels |
| `style` | `StyleDesc` | `{}` | Custom GPUI style descriptors |

### `<ScreenContainer/>`

Root layout container with internal vertical scrolling.

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `children` | `ReactNode` | **Required** | Screen content |
| `padding` | `number` | `24` | Viewport padding |
| `style` | `StyleDesc` | `{}` | Outer container styles |

---

## 3. Typography (`ui/typography.tsx`)

Rendered through GPUI `<text>` primitives.

| Component | Font Size | Weight | Color |
| --- | --- | --- | --- |
| `<H1/>` | `24` | `"bold"` | `theme.colors.fg` |
| `<H2/>` | `20` | `"bold"` | `theme.colors.fg` |
| `<H3/>` | `16` | `"bold"` | `theme.colors.fg` |
| `<P/>` | `14` | `"normal"` | `theme.colors.fg` |
| `<Muted/>` | `13` | `"normal"` | `theme.colors.mutedFg` |
| `<Label/>` | `14` | `"bold"` | `theme.colors.fg` |

All typography components accept `{ children: ReactNode; style?: StyleDesc }`.

---

## 4. Header & Docked Bars (`ui/header.tsx`)

### `<Header/>`

Edge-anchored container for navbars, toolbars, and sidebars.

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `children` | `ReactNode` | **Required** | Header content |
| `variant` | `"up" | "down" | "left" | "right"` | `"up"` | Pinned screen edge |
| `size` | `number` | `56` | Height (`up`/`down`) or Width (`left`/`right`) |
| `style` | `StyleDesc` | `{}` | Style overrides |

---

## 5. Buttons & Badges (`ui/button.tsx`, `ui/badge.tsx`)

### `<Button/>`

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `children` | `ReactNode` | **Required** | Content or label |
| `variant` | `"default" | "secondary" | "outline" | "ghost" | "destructive"` | `"default"` | Visual variant |
| `size` | `"sm" | "default" | "lg" | "icon"` | `"default"` | Predefined size |
| `disabled` | `boolean` | `false` | Interaction lock |
| `onClick` | `() => void` | `undefined` | Click callback |
| `style` | `StyleDesc` | `{}` | Style overrides |

### `<Badge/>`

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `children` | `ReactNode` | **Required** | Badge text |
| `variant` | `"default" | "secondary" | "outline" | "destructive" | "success"` | `"default"` | Color theme |
| `maxChars` | `number` | `24` | Ellipsis truncation threshold |
| `style` | `StyleDesc` | `{}` | Style overrides |

---

## 6. Form Inputs (`ui/input.tsx`, `ui/textarea.tsx`, `ui/checkbox.tsx`, `ui/switch.tsx`)

### `<Input/>`

Single-line text input with focus outline.

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `string` | **Required** | Controlled value |
| `onChange` | `(value: string) => void` | **Required** | Change callback |
| `placeholder` | `string` | `undefined` | Placeholder text |
| `disabled` | `boolean` | `false` | Disabled state |
| `onKeyDown` | `(e: EventPayload) => void` | `undefined` | Keydown callback |
| `onKeyUp` | `(e: EventPayload) => void` | `undefined` | Keyup callback |
| `onFocus` | `(e: EventPayload) => void` | `undefined` | Focus callback |
| `onBlur` | `(e: EventPayload) => void` | `undefined` | Blur callback |
| `style` | `StyleDesc` | `{}` | Style overrides |

### `<Textarea/>`

Multi-line text input.

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `string` | **Required** | Controlled value |
| `onChange` | `(value: string) => void` | **Required** | Change callback |
| `placeholder` | `string` | `undefined` | Placeholder text |
| `minRows` | `number` | `3` | Minimum line height |
| `maxRows` | `number` | `8` | Maximum scroll threshold |
| `disabled` | `boolean` | `false` | Disabled state |
| `onKeyDown` | `(e: EventPayload) => void` | `undefined` | Keydown callback |
| `onKeyUp` | `(e: EventPayload) => void` | `undefined` | Keyup callback |
| `onFocus` | `(e: EventPayload) => void` | `undefined` | Focus callback |
| `onBlur` | `(e: EventPayload) => void` | `undefined` | Blur callback |
| `style` | `StyleDesc` | `{}` | Style overrides |

### `<Checkbox/>`

Animated state checkbox.

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `checked` | `boolean` | **Required** | Active state |
| `onCheckedChange` | `(checked: boolean) => void` | **Required** | Toggle callback |
| `label` | `ReactNode` | `undefined` | Trailing text label |
| `disabled` | `boolean` | `false` | Disabled state |
| `style` | `StyleDesc` | `{}` | Style overrides |

### `<Switch/>`

Sliding toggle control.

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `checked` | `boolean` | **Required** | Active state |
| `onCheckedChange` | `(checked: boolean) => void` | **Required** | Toggle callback |
| `disabled` | `boolean` | `false` | Disabled state |
| `style` | `StyleDesc` | `{}` | Style overrides |

---

## 7. Cards (`ui/card.tsx`)

Compound component for grouping content blocks:

* `<Card StyleDesc style?:>{children}</Card>`
* `<CardHeader StyleDesc style?:>{children}</CardHeader>`
* `<CardTitle StyleDesc style?:>{children}</CardTitle>`
* `<CardDescription StyleDesc style?:>{children}</CardDescription>`
* `<CardContent StyleDesc style?:>{children}</CardContent>`
* `<CardFooter StyleDesc style?:>{children}</CardFooter>`

```tsx
<Card>
  <CardHeader>
    <CardTitle>Instance Settings</CardTitle>
    <CardDescription>Configure runtime parameters</CardDescription>
  </CardHeader>
  <CardContent>
    <Input value={val} onChange={setVal} />
  </CardContent>
  <CardFooter>
    <Button onClick={save}>Save</Button>
  </CardFooter>
</Card>

```

---

## 8. View Router & Screen Switching (`ui/view.tsx`)

Visibility controller with hardware-accelerated transitions via `@gpuix/react` native `motion.div` (`top`, `left`, `opacity`).

### Transition Types (`ViewTransition`)

* `"slide-down"`: Translates `top: -offset -> 0` with fade in
* `"slide-up"`: Translates `top: offset -> 0` with fade in
* `"slide-left"`: Translates `left: offset -> 0` with fade in
* `"slide-right"`: Translates `left: -offset -> 0` with fade in
* `"fade"`: Interpolates `opacity: 0 -> 1`
* `"none"`: Instant render without transitions

### `<Views/>`

Root view container and state provider.

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `children` | `ReactNode` | **Required** | View panels and triggers |
| `value` | `string` | `undefined` | Controlled active view ID |
| `defaultValue` | `string` | `""` | Initial uncontrolled view ID |
| `defaultTransition` | `ViewTransition` | `"fade"` | Global transition for child views |
| `duration` | `number` | `0.2` | Transition duration in seconds |
| `onValueChange` | `(id: string) => void` | `undefined` | Active view change callback |

### `<View/>`

Isolated screen panel. Renders only when matching active view ID.

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | **Required** | View identifier |
| `children` | `ReactNode` | **Required** | Panel contents |
| `transition` | `ViewTransition` | Inherited | Override transition for this view |
| `duration` | `number` | Inherited | Duration override in seconds |
| `offset` | `number` | `40` | Translation distance in pixels |
| `style` | `StyleDesc` | `{}` | Custom GPUI style descriptors |

### `<ViewTrigger/>`

Declarative trigger component for switching views.

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `target` | `string` | **Required** | ID of view to activate |
| `children` | `ReactNode | ((props: { isActive: boolean; select: () => void }) => ReactNode)` | **Required** | Trigger markup or render function |
| `onClick` | `() => void` | `undefined` | Secondary click callback |

### `useViews()` Hook

Accesses view controller context:

```tsx
const { activeView, setView } = useViews();

```

---

## 9. Overlays, Menus & Tabs (`ui/popover.tsx`, `ui/tabs.tsx`, `ui/scroll-area.tsx`, `ui/separator.tsx`, `ui/skeleton.tsx`)

### `<Popover/>`

Anchored floating overlay with automatic outside click handling.

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `trigger` | `(props: PopoverTriggerProps) => ReactNode` | **Required** | Render prop for anchor button |
| `children` | `ReactNode` | **Required** | Menu items or custom layout |
| `side` | `"top" | "bottom" | "left" | "right"` | `"bottom"` | Pinned anchor side |
| `align` | `"start" | "center" | "end"` | `"start"` | Alignment along anchor edge |
| `width` | `number` | `200` | Overlay container width |
| `offset` | `number` | `6` | Offset from anchor in pixels |
| `style` | `StyleDesc` | `{}` | Style overrides |

### `<PopoverItem/>`

Interactive item for popovers.

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `children` | `ReactNode` | **Required** | Item content |
| `onClick` | `() => void` | `undefined` | Click callback |
| `destructive` | `boolean` | `false` | Highlights in red for dangerous actions |
| `disabled` | `boolean` | `false` | Interaction lock |
| `style` | `StyleDesc` | `{}` | Style overrides |

### Tabs Primitives (`ui/tabs.tsx`)

* `<TabsList StyleDesc style?:>{children}</TabsList>`
* `<TabTrigger active: boolean, onClick:> void, style?: StyleDesc>{children}</TabTrigger>`
* `<TabsContent StyleDesc active: boolean, style?:>{children}</TabsContent>`

### `<ScrollArea/>`

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `children` | `ReactNode` | **Required** | Scrollable content |
| `direction` | `"vertical" | "horizontal" | "both"` | `"vertical"` | Scroll orientation |
| `style` | `StyleDesc` | `{}` | Container styles |

### `<Separator/>`

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `orientation` | `"horizontal" | "vertical"` | `"horizontal"` | Divider direction |
| `style` | `StyleDesc` | `{}` | Style overrides |

### `<Skeleton/>`

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `style` | `StyleDesc` | `{}` | Element dimensions and layout |

---

## 10. Toast System (`ui/toast.tsx`)

### `<ToastProvider/>`

Root notification overlay container.

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `children` | `ReactNode` | **Required** | Application tree |
| `defaultPosition` | `ToastPosition` | `"bottom-right"` | Screen anchor location |

Position values: `"top-center" | "top-left" | "top-right" | "bottom-center" | "bottom-left" | "bottom-right"`.

### `useToast()` Hook

```tsx
const { toast, removeToast, setPosition } = useToast();

toast({
  title: "Process Spawned",
  description: "PID: 4120 running via Wine",
  type: "info", // "info" | "warn" | "error"
  duration: 3500,
});

```

---

## 11. File Dialogs (`ui/file-picker.tsx`)

Cross-platform native system pickers (`osascript` on macOS, PowerShell on Windows, `zenity` on Linux).

### `useFileDialog()` Hook

```tsx
const { pickFile, pickFiles, pickFolder, pickFolders } = useFileDialog();

const file = await pickFile({
  title: "Select Executable",
  defaultPath: "C:\\Games",
  extensions: ["exe", "bin"],
});

```

### `<FilePickerTrigger/>`

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `children` | `(props: { pick: () => void }) => ReactNode` | **Required** | Button render prop |
| `onSelect` | `(paths: string[] | string) => void` | **Required** | Selected paths callback |
| `mode` | `"file" | "folder"` | `"file"` | Dialog mode |
| `multiple` | `boolean` | `false` | Multiple selection |
| `extensions` | `string[]` | `[]` | Extension filter |
| `title` | `string` | `undefined` | Dialog window title |
| `defaultPath` | `string` | `undefined` | Initial directory |

---

## 12. Icons System (`@/icon`)

Provides 1500+ Lucide icons generated via static JSX components for tree-shaking compatibility.

### Import Syntax

Both direct names and legacy `*Icon` aliases are exported:

```tsx
import { Play, Settings, Terminal, Check, PlayIcon, SettingsIcon } from "@/icon";

<Play size={16} color="#fff" />
<Settings size={20} />

```

### Generic Component: `<Icon/>`

```tsx
import { Icon } from "@/icon";

<Icon name="Play" size={16} color="#ffffff" />

```

### Props (`PresetIconProps`)

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `size` | `number` | `16` | Width and height in pixels |
| `color` | `string` | `"#fafafa"` | SVG fill/stroke color |
| `style` | `StyleDesc` | `{}` | Custom GPUI style descriptors |
