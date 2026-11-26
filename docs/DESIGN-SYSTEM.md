# NodeFlow design system

NodeFlow is a focused workspace for reading, editing, and validating diagrams. Its interface keeps the canvas and source in view, uses quiet surfaces around technical content, and gives selection, focus, and validation states clear contrast.

## Source of truth

| Layer | Source | Responsibility |
| --- | --- | --- |
| App tokens and app themes | `src/index.css` | Semantic color roles, typography, radii, editor colors, focus styles, and Tailwind v4 theme mapping. |
| Theme selection | `src/lib/appTheme.ts`, `src/components/ThemeSwitcher.tsx` | System preference, persisted choice, and app-to-diagram theme pairing. |
| Shared controls | `src/components/primitives/`, `src/components/ui.tsx` | Button, input, textarea, card, dialog, menu, tabs, tooltip, badge, and common page helpers. |
| Diagram renderer palettes | `src/utils/themeVariables.ts` | Mermaid node, edge, label, and chart colors, independent from app chrome. |

`src/index.css` is the active React app stylesheet imported by `src/main.tsx`. `index.legacy.html` and its `src/styles/*.css` files belong to the older static shell; they are not the source of truth for the current app.

## Foundations

### Color

Use semantic roles in components so theme changes remain consistent. These are the Studio Dark defaults in `src/index.css`:

| Token | Value | Use |
| --- | --- | --- |
| `background` | `#0c1017` | App canvas and page background |
| `foreground` | `#e9edf4` | Primary text and icons |
| `card` | `#111722` | Panels, cards, and grouped content |
| `popover` | `#151c28` | Menus and floating surfaces |
| `secondary` | `#1c2533` | Quiet controls and secondary surfaces |
| `muted` | `#17202c` | Low-emphasis fills |
| `muted-foreground` | `#96a4b8` | Supporting text |
| `border` | `#263143` | Dividers and control boundaries |
| `input` | `#2d3b50` | Input boundaries and subtle input fill |
| `primary` | `#5e8cfa` | Main actions, active selection, and links |
| `ring` | `#8bacff` | Keyboard focus |
| `destructive` | `#f47180` | Errors and destructive actions |

Prefer classes such as `bg-card text-card-foreground`, `border-border`, and `text-muted-foreground` over hard-coded colors. `secondary`, `muted`, and `accent` have separate roles; do not use them interchangeably.

### App themes

The theme switcher offers five visual themes plus **Match system**. The selected value is saved in local storage under `nodeflow_app_theme`. Match system follows the operating-system preference and resolves to Light or Studio Dark.

| Theme | Background | Text | Primary |
| --- | --- | --- | --- |
| Studio Dark | `#0c1017` | `#e9edf4` | `#5e8cfa` |
| Light | `#f6f8fb` | `#0f172a` | `#2f5fd8` |
| Midnight | `#070a16` | `#e6e9ff` | `#8493ff` |
| Nord | `#2e3440` | `#eceff4` | `#88c0d0` |
| High contrast | `#000000` | `#ffffff` | `#ffd400` |

Editor surface tokens follow the active app theme; syntax colors have per-theme overrides where provided. When a diagram theme is not explicitly selected, `DIAGRAM_THEME_FOR` pairs Studio Dark with `dark`, Light with `default`, Midnight with `tokyo-night`, Nord with `nord`, and High contrast with `dark`.

### Typography

- **Interface:** Inter, then the system sans-serif stack.
- **Source and technical values:** JetBrains Mono, then the system monospace stack.
- Use Tailwind's type scale and weight utilities. Keep canvas controls compact; reserve larger sizes for page titles and key section headings.
- Use `text-muted-foreground` for secondary copy and preserve readable contrast in every theme.

### Space, shape, and focus

- Use Tailwind's default spacing scale, based on 4px increments. Prefer consistent, compact gaps in toolbars and denser canvas panels; give page sections more breathing room.
- The base radius is `8px`. Tailwind radius aliases derive from it: `sm` 6px, `md` 8px, `lg` 10px, and `xl` 12px.
- Keep boundaries subtle, and use elevation sparingly so floating tools remain distinct from the canvas.
- `:focus-visible` uses the semantic ring color with a 2px outline and 3px offset. Preserve a visible keyboard focus state when composing controls.

## Components

Import shared controls from `src/components/ui.tsx` where available. They are built from local primitives and Radix UI behavior; use `cn` from `src/lib/utils.js` to merge Tailwind classes.

| Component | Available patterns |
| --- | --- |
| `Button` | `default`, `destructive`, `outline`, `secondary`, `ghost`, `link`; sizes `xs`, `sm`, `default`, `lg`, `icon`, `icon-xs`, `icon-sm`, `icon-lg` |
| `Input`, `Textarea` | Theme-aware fields with disabled, invalid, and focus states |
| `Card` | `CardHeader`, `CardTitle`, `CardDescription`, and `CardContent` for grouped content |
| `Dialog` | Trigger, content, header, title, description, and footer primitives |
| `DropdownMenu`, `ContextMenu` | Keyboard-operable menus for actions and selection |
| `Tabs` | `TabsList`, `TabsTrigger`, and `TabsContent` for related views |
| `Tooltip` | Trigger, content, and provider for brief supplemental labels |
| `Badge` | Shared semantic tones: `default`, `indigo`, `green`, `amber`, and `rose` |
| `SectionHeader`, `EmptyState`, `Stat` | Reusable page and information patterns from `src/components/ui.tsx` |

Use status tones with text or a clear label as well as color. Green communicates success, amber a warning or limitation, and rose an error. Do not rely on color alone to convey validation.

## Diagram themes

Diagram palettes are separate from the app themes. `getThemeVariables()` in `src/utils/themeVariables.ts` provides `default`, `dark`, `forest`, `neutral`, `nord`, `tokyo-night`, `cyberpunk`, `catppuccin`, and `geospatial`. These palettes style rendered diagram content, including nodes, links, labels, and chart series. Use the app-to-diagram mapping above as the default pairing, while allowing a diagram's own theme setting to take precedence.

## Interaction and responsive behavior

- Use native buttons and links for actions and navigation. Give icon-only controls an accessible name.
- Keep keyboard navigation, Escape dismissal, and focus management provided by Radix primitives intact.
- Use visible focus styles and connect form labels to their fields. Announce validation and loading states with text or accessible status semantics.
- Let workspace panels scroll internally and preserve useful canvas space at narrow widths. Keep touch targets usable when controls collapse into compact toolbars or menus.
- NodeFlow stores project state locally in the browser. Do not imply online presence, cloud sync, or remote collaboration in interface copy.

## Implementation

1. Add or adjust semantic tokens in `src/index.css` before introducing one-off color values.
2. Keep theme overrides grouped under `:root[data-app-theme="…"]` and ensure editor colors remain legible with the selected theme.
3. Extend shared variants in the existing primitive or `src/components/ui.tsx`; compose those controls instead of creating a near-duplicate.
4. Keep Mermaid renderer colors in `src/utils/themeVariables.ts`, not in app chrome tokens.
5. Update this guide when token roles, themes, shared variants, or their source files change.
