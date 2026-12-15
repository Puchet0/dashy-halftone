# Tema `halftone` para Dashy — spec de diseño

Documento de implementación. El agente `@codigo` debe crear el tema sin cambiar comportamiento ni features. Referencia visual: `/Seagate-Projectos/Proyectos/web-diseños/halftone/index.html` y `style.css`.

Objetivo: re-estilar Dashy al lenguaje "halftone": papel `#f4f3ef`, tinta `#0e0e0e`, tipografía Inter Tight (sans, tracking negativo, headings 900) + Geist Mono (labels micro uppercase), fondo plano sin gradientes, bordes hairline, píldoras negras y botones icono circulares. Monocromo por defecto; el color solo sobrevive en estados semánticos (status dots, toasts, errores).

Cómo se registra (lo hace `@codigo`, todo dentro de `src/`):

1. Crear `src/styles/themes/_halftone.scss` con el bloque `html[data-theme='halftone'] { ... }` descrito abajo.
2. Añadir `@import './themes/halftone';` al final de `src/styles/color-themes.scss`.
3. Añadir `'halftone',` al array `themes` en `src/utils/config/defaults.js` (junto a `'minimal-light'` / `'glass-2'`).
4. Copiar las fuentes `InterTight` (variable 100–900) y `GeistMono` (400–500) a `src/assets/fonts/` como `.woff2` y declararlas en el bloque `@font-face` del partial. **Decisión:** en `web-diseños/halftone/style.css` las fuentes viven embebidas como base64; no copiar el base64, usar archivos `.woff2` (fallback `Arial, sans-serif` y `ui-monospace, monospace` si no están).

Variables auxiliares que introduce el tema (locales al bloque `html[data-theme='halftone']`, no existen en Dashy):

```
--ht-paper: #f4f3ef;
--ht-ink: #0e0e0e;
--ht-muted: #8a877f;
--ht-muted-strong: #6f6c65;   /* decisión: versión AA de muted para texto esencial */
--ht-rule: #dcd9d1;
--ht-hairline: #0000001f;     /* ajustado tras revisión visual: #00000012 hacía casi invisibles los bordes de botones fantasma */
--ht-hairline-strong: #00000047;
--ht-glass: #ffffffb8;
--ht-shadow-soft: 0 10px 30px -14px #00000040;
--ht-ease: cubic-bezier(0.2, 0.7, 0.2, 1);
```

---

## 1. Tokens (variables CSS de Dashy → valor)

Todos se declaran dentro de `html[data-theme='halftone']`. Los valores entre backticks con **Decisión** son elecciones ante ambigüedad del brief.

### Base y color

| Variable Dashy | Valor |
|---|---|
| `--primary` | `#0e0e0e` (ink) |
| `--primary-transparent-60` | `color-mix(in srgb, var(--primary), transparent 60%)` (se recalcula solo; no redefinir) |
| `--background` | `#f4f3ef` (paper) |
| `--background-darker` | `#f4f3ef` — **Decisión:** halftone es fondo plano; header/footer/secciones se separan con hairline, no con un segundo tono |
| `--foreground` | `#0e0e0e` |
| `--info` | `#3b6ea5` — **Decisión** (no hay azul en halftone; azul apagado legible sobre paper) |
| `--success` | `#2fbf5b` (el verde del dot `.status i` de halftone) |
| `--warning` | `#b7791f` |
| `--error` | `#b7791f` |
| `--danger` | `#c0392b` |
| `--neutral` | `#8a877f` |
| `--white` | `#fff` |
| `--black` | `#000` |
| `--medium-grey` | `#8a877f` |
| `--heading-text-color` | `var(--foreground)` |
| `--dimming-factor` | `0.7` (mantener) |

### Semitransparentes

| Variable | Valor |
|---|---|
| `--transparent-70` | `#000000b3` |
| `--transparent-50` | `#00000080` |
| `--transparent-30` | `#0000004d` |
| `--transparent-white-70` | `#ffffffb3` |
| `--transparent-white-50` | `#ffffff80` |
| `--transparent-white-30` | `#ffffff4d` |
| `--transparent-white-10` | `#ffffff0f` |

### Formas (`--curve-factor*`)

| Variable | Valor | Uso |
|---|---|---|
| `--curve-factor` | `16px` | cards, items, widgets, inputs card (textarea/editor), toasts base |
| `--curve-factor-navbar` | `20px` | contenedores de sección (`.collapsable`, `.add-new-section`), modales, paneles, minimal heading top |
| `--curve-factor-small` | `8px` | tooltips, chips internos, radios de detalle |
| `--outline-color` | `transparent` | los bordes se dan explícitamente con hairline; no usar `none` donde el CSS espera un color válido en `border: 1px solid var(--outline-color)` |

Radios que NO salen de `--curve-factor` y se sobrescriben por selector: píldora `99px` (CTA, inputs de búsqueda/config, nav activo, chips de tabs) y círculo `50%` (botones icono). Ver sección 2.

### Sombras y transformaciones

| Variable | Valor |
|---|---|
| `--item-shadow` | `none` |
| `--item-hover-shadow` | `none` |
| `--item-group-shadow` | `none` |
| `--context-menu-shadow` | `0 10px 30px -14px #00000040` (única suave, para elevados) |
| `--item-icon-transform` | `none` |
| `--item-icon-transform-hover` | `none` |
| `--settings-container-shadow` | `none` (los elevados lo sobrescriben inline, ver §2) |

### Contenedores, items y secciones

| Variable | Valor |
|---|---|
| `--item-group-outer-background` | `#f4f3ef` |
| `--item-group-background` | `transparent` |
| `--item-group-heading-text-color` | `var(--ht-ink)` |
| `--item-group-heading-text-color-hover` | `var(--ht-ink)` |
| `--item-text-color` | `#0e0e0e` |
| `--item-text-color-hover` | `#0e0e0e` |
| `--item-background` | `transparent` |
| `--item-background-hover` | `#eceae4` (paper ligeramente más oscuro; **Decisión** frente a `#ffffffb8`, que se reserva a inputs) |
| `--item-group-padding` | `12px` (el borde de sección es hairline de 1px, no marco grueso) |
| `--section-max-height` | `3000px` (mantener) |

### Navegación

| Variable | Valor |
|---|---|
| `--nav-link-text-color` | `#0e0e0e` |
| `--nav-link-background-color` | `transparent` |
| `--nav-link-text-color-hover` | `#0e0e0e` |
| `--nav-link-background-color-hover` | `transparent` |
| `--nav-link-border-color` | `transparent` |
| `--nav-link-border-color-hover` | `transparent` |
| `--nav-link-shadow` | `none` |
| `--nav-link-shadow-hover` | `none` |

### Settings, configuración y editores

| Variable | Valor |
|---|---|
| `--settings-text-color` | `#0e0e0e` |
| `--settings-background` | `transparent` |
| `--config-settings-color` | `#0e0e0e` |
| `--config-settings-background` | `#f4f3ef` |
| `--config-code-color` | `#0e0e0e` |
| `--config-code-background` | `#eeece6` |
| `--code-editor-color` | `#0e0e0e` |
| `--code-editor-background` | `#eeece6` |
| `--interactive-editor-color` | `#0e0e0e` |
| `--interactive-editor-background` | `#f4f3ef` |
| `--interactive-editor-background-darker` | `#eceae4` |
| `--cloud-backup-color` | `#0e0e0e` |
| `--cloud-backup-background` | `#f4f3ef` |

### Búsqueda

| Variable | Valor |
|---|---|
| `--search-container-background` | `transparent` |
| `--search-field-background` | `#ffffffb8` |
| `--search-label-color` | `#8a877f` |

### Footer, tooltips, toasts, context menu

| Variable | Valor |
|---|---|
| `--footer-text-color` | `#8a877f` |
| `--footer-text-color-link` | `#0e0e0e` |
| `--footer-background` | `transparent` |
| `--status-check-tooltip-background` | `#0e0e0e` |
| `--status-check-tooltip-color` | `#f4f3ef` |
| `--description-tooltip-background` | `#0e0e0e` |
| `--description-tooltip-color` | `#0e0e0e` (controla borde y flecha; el texto blanco se fuerza en `.tooltip-inner`, §2) |
| `--welcome-popup-background` | `#f4f3ef` |
| `--welcome-popup-text-color` | `#0e0e0e` |
| `--toast-background` | `#0e0e0e` |
| `--toast-color` | `#fff` |
| `--context-menu-background` | `#f4f3ef` |
| `--context-menu-color` | `#0e0e0e` |
| `--context-menu-secondary-color` | `#dcd9d1` |

### Widgets

| Variable | Valor |
|---|---|
| `--widget-text-color` | `#0e0e0e` |
| `--widget-background-color` | `#f4f3ef` |
| `--widget-accent-color` | `#0e0e0e` |
| `--widget-base-background` | `transparent` |

### Workspace

| Variable | Valor |
|---|---|
| `--side-bar-background` | `#f4f3ef` |
| `--side-bar-background-lighter` | `#eceae4` |
| `--side-bar-color` | `#0e0e0e` |
| `--side-bar-item-background` | `transparent` |
| `--side-bar-item-color` | `#0e0e0e` |
| `--workspace-web-content-background` | `#f4f3ef` |

### Minimal view

| Variable | Valor |
|---|---|
| `--minimal-view-background-color` | `#f4f3ef` |
| `--minimal-view-title-color` | `#0e0e0e` |
| `--minimal-view-settings-color` | `#0e0e0e` |
| `--minimal-view-section-heading-color` | `#0e0e0e` |
| `--minimal-view-section-heading-background` | `#f4f3ef` |
| `--minimal-view-search-background` | `#ffffffb8` |
| `--minimal-view-search-color` | `#0e0e0e` |
| `--minimal-view-group-color` | `#0e0e0e` |
| `--minimal-view-group-background` | `#f4f3ef` |

### Login, about, scroll, loading, misc

| Variable | Valor |
|---|---|
| `--login-form-color` | `#0e0e0e` |
| `--login-form-background` | `#f4f3ef` |
| `--login-form-background-secondary` | `#eceae4` |
| `--about-page-color` | `#0e0e0e` |
| `--about-page-background` | `#f4f3ef` |
| `--about-page-accent` | `#0e0e0e` |
| `--scroll-bar-color` | `#8a877f` |
| `--scroll-bar-background` | `transparent` |
| `--highlight-color` | `#fff` |
| `--highlight-background` | `#0e0e0e` |
| `--progress-bar` | `#0e0e0e` |
| `--loading-screen-color` | `#0e0e0e` |
| `--loading-screen-background` | `#f4f3ef` |

### Dimensiones que el tema ajusta

| Variable | Valor |
|---|---|
| `--header-height` | `6.3rem` (mantener) |
| `--footer-height` | `88px` — **Decisión:** footer mono compacto |
| `--tooltip-width` | `250px` |
| `--tooltip-padding` | `0.4rem 0.6rem` |
| `--tooltip-arrow-size` | `6px` |
| `--side-bar-width` / `--side-bar-width-expanded` | mantener |

---

## 2. Mapa por componente (selectores reales del repo)

Nota de cascada: los `<style>` de componentes son `scoped`; los overrides del tema viven en `_halftone.scss` (global). Para selectores de componentes usar la misma clase dentro de `html[data-theme='halftone']` y, cuando el scoped añade `[data-v-xxxx]`, la especificidad de `html[data-theme='halftone'] .clase` (0,2,1) gana sin `!important`; usar `!important` solo donde el componente ya lo usa (p. ej. `.tab-item`, `.zoom` no aplica).

### 2.1 Header / PageTitle / Nav

Selectores en `src/components/PageStrcture/Header.vue`, `PageTitle.vue`, `Nav.vue`:

- `header` (Header.vue): `background: var(--ht-paper); border-bottom: 1px solid var(--ht-rule); padding: 1rem 1.5rem;`
- `.page-titles h1`: `font-family: var(--font-headings); font-weight: 900; letter-spacing: -0.02em; line-height: 1; color: var(--ht-ink);`
- `.page-titles span.subtitle`: `font-style: normal; text-shadow: none; font-family: var(--font-mono); text-transform: uppercase; letter-spacing: 0.03em; font-size: 11px; color: var(--ht-muted-strong); opacity: 1;`
- `.page-titles svg.edit-icon`: **círculo** 32px, `border-radius: 50%; border: 0; background: var(--ht-ink); color: #fff; padding: 0.35rem;` hover `transform: rotate(45deg)` con transición `var(--ht-ease)`.
- `.nav-outer .burger`: **círculo** 36px, `border-radius: 50%; background: var(--ht-ink); color: #fff; border: 0; padding: 0.45rem;` hover/`[aria-expanded="true"]`: `background: var(--ht-ink); color: #fff; border-color: transparent;` (se elimina el swap a `--background`/`--primary` que lo haría invisible).
- `.nav-outer nav .nav-item`: **fantasma**, `border-radius: 99px; box-shadow: none; border: 0; background: transparent; color: var(--ht-ink); padding: 0.5rem 0.75rem; margin: 0.25rem; font-size: 14px; font-weight: 500; letter-spacing: -0.01em; position: relative;`
  - Subrayado 1px estilo halftone: `.nav-outer nav:not(.as-menu) .nav-item::after { content:""; position:absolute; left:12px; right:12px; bottom:6px; height:1px; background: currentColor; transform: scaleX(0); transform-origin: 100%; transition: transform 0.45s var(--ht-ease); }` y `:hover::after, &.router-link-active::after { transform: scaleX(1); transform-origin: 0; }`.
  - `&.router-link-active` y `:hover`: color ink, background transparent, sin borde ni sombra.
- `.nav-outer nav.as-menu`: card `border-radius: 16px; background: var(--ht-paper); border: 1px solid var(--ht-rule); box-shadow: var(--ht-shadow-soft);` los `.nav-item` dentro pierden el `::after` (menú vertical).

### 2.2 Contenedor de settings / search bar / options panel

Selectores en `src/views/Home.vue`, `src/components/Settings/SettingsContainer.vue`, `SearchBar.vue`, `OptionsPanel.vue`:

- `section.settings-outer` y `section.settings-outer > section` (el `section` de SettingsContainer.vue): **eliminar `linear-gradient`**, `background: var(--ht-paper) !important; box-shadow: none; border-bottom: 1px solid var(--ht-rule);` (`!important` por ser regla de componente scoped con la misma clase).
- `.options-outer`: `background: transparent; border-radius: 0;`
- `.options-trigger`: **círculo** 36px, `border-radius: 50%; background: var(--ht-ink); color: #fff; border: 0; opacity: 1;` `svg { fill: currentColor; }`; hover/`.open`/`:focus-visible`: mismo bg, color `#fff`.
- `form.normal` (SearchBar.vue): `background: transparent; border-radius: 0; padding: 0.75rem 1rem; align-items: center; gap: 0.75rem;`
- `form.normal label`: `font-family: var(--font-mono); font-size: 10.5px; letter-spacing: 0.03em; text-transform: uppercase; color: var(--ht-muted-strong); margin: 0 0.5rem 0 0;`
- `form.normal input`: **input píldora** — `height: 46px; width: min(420px, 100%); border-radius: 99px; padding: 0 18px; background: #ffffffb8; -webkit-backdrop-filter: blur(14px) saturate(1.4); backdrop-filter: blur(14px) saturate(1.4); border: 1px solid #00000012; box-shadow: 0 10px 30px -14px #00000040; color: var(--ht-ink); font-family: var(--font-body); font-size: 15px; font-weight: 500; margin: 0;` `:focus { border-color: #00000047; opacity: 1; box-shadow: 0 10px 30px -14px #00000040; }` `::placeholder { color: var(--ht-muted-strong); text-transform: uppercase; letter-spacing: 0.02em; font-weight: 600; }`
- `form.normal .clear-search`: **círculo** 30px, `width: 30px; height: 30px; display: inline-grid; place-items: center; border-radius: 50%; border: 1px solid var(--ht-hairline); background: transparent; color: var(--ht-ink); padding: 0; font-size: 13px; opacity: 1;` hover `background: var(--ht-ink); color: #fff;`
- `form.minimal input`: misma píldora (46px, radio 99px, glass, sombra suave) pero `background: var(--minimal-view-search-background)` y `margin: 1rem auto;`; `form.minimal .clear-search`: mismo círculo 30px con `border-color: currentColor`.
- `.options-panel`: card `18px`, `background: var(--ht-paper); border: 1px solid var(--ht-hairline); border-radius: 16px; color: var(--ht-ink); box-shadow: var(--ht-shadow-soft); padding: 1rem;`
- `.panel-header`: `border-bottom: 1px solid var(--ht-rule);` `h3` sans 15px 600 tracking -0.02em; `.close-btn`: círculo 28px ghost, hover ink/blanco.
- `.actions-row .action-btn`: **fantasma píldora** `border-radius: 99px; height: 38px; padding: 0 16px; border: 1px solid var(--ht-hairline); background: transparent; color: var(--ht-ink); font-weight: 500; font-size: 13px;` hover `background: var(--ht-ink); color: #fff; border-color: var(--ht-ink);`
- `.view-switch-row`: `border-radius: 99px; padding: 4px; border: 1px solid var(--ht-hairline); background: transparent;` `.options-panel .view-switch-row .view-btn` (selector reforzado: el CSS scoped de OptionsPanel gana con `.view-switch-row .view-btn[data-v]`): `border-radius: 99px; text-transform: none; letter-spacing: 0; font-family: var(--font-body); font-size: 12px; font-weight: 500;` `.view-btn.is-active`: `background: var(--ht-ink); color: #fff;`
- `.auth-row`: `border-top: 1px solid var(--ht-rule);` (no dashed).

### 2.3 Tiles de items

Selectores en `src/components/LinkItems/Item.vue`, `SubItem.vue`, `ItemIcon.vue`, `StatusIndicator.vue`:

- `.item`: **card 16px** — `border-radius: 16px; background: var(--ht-item-bg, transparent); border: 1px solid var(--ht-hairline); box-shadow: none; padding: 10px; transition: border-color 0.2s ease, background 0.2s ease, color 0.2s ease;`
  - `.item:hover`: `background: #fff; border-color: #00000047; box-shadow: none; color: var(--ht-ink);` (no transform, no filter).
  - `.item:focus-visible` / `.item:focus`: `outline: 2px solid var(--ht-ink); outline-offset: 2px;`
  - `.item.add-new`: `border: 1px dashed #00000047 !important; background: transparent;`
  - `.item.size-small`: **píldora** — `height: 40px; border-radius: 99px; padding: 0 14px 0 8px; flex-direction: row-reverse;` icono 24px; `.tile-title span.text` `font-size: 13px; font-weight: 500; letter-spacing: -0.01em; padding-left: 0;`
  - `.item.size-medium`: card 16px; `.tile-title span.text` `font-size: 13px; font-weight: 500; letter-spacing: -0.01em;`
  - `.item.size-large`: card 16px; `.tile-title span.text` `font-size: 15px; font-weight: 600; letter-spacing: -0.02em;` `p.description` `font-family: var(--font-mono); font-size: 11px; line-height: 1.35; letter-spacing: 0.01em; color: var(--ht-muted-strong);`
  - `.item .tile-icon, .item .tile-svg` y hover: `filter: none;` (elimina `--item-icon-transform*`).
- `.item .indicators-container`: sin cambios de layout; los `.dot` de `StatusIndicator.vue` conservan `--success/--danger/--warning/--medium-grey` (no tocar colores ni el modo `a11y-mode`).
- `a.item.is-edit-mode` y `.item .edit-mode-item`: sin cambios de posición; el icono de edición hereda color ink.
- `.sub-item-link .sub-item-text`: sans 12px 500 ink; hover subrayado 1px (`text-decoration: underline; text-underline-offset: 3px;`).

### 2.4 Contenedor de sección

Selectores en `src/components/LinkItems/Collapsable.vue`, `Section.vue`, `src/views/Home.vue`:

- `div.collapsable` (y `.collapsable`): **card 20px** — `border-radius: 20px; background: var(--ht-paper); border: 1px solid var(--ht-hairline); box-shadow: none; padding: 16px; margin: 8px;` (sustituye `--item-group-padding` como padding efectivo; mantener la variable para el `add-new-section`).
- `.collapsable .section-header`: `border-radius: 20px; color: var(--ht-ink); padding: 4px 4px 8px;`
  - `h3`: `font-family: var(--font-headings); font-weight: 600; font-size: 15px; letter-spacing: -0.02em; color: var(--ht-ink);`
- `.collapsable .collapse-toggle` y `.collapsable .header-action`: **círculo** 28px, `border-radius: 50%; background: transparent; opacity: 1; color: var(--ht-ink);` hover/`:focus-visible`: `background: #0000000a;` (no `--primary-transparent-60`). `.arrow` opacidad 0.6 → 1 en hover.
- `.collapsable .collapsible-content`: `background: transparent; border-radius: 0 0 20px 20px;`
- `.collapsable input.toggle:checked + .section-header`: `border-bottom-right-radius: 0; border-bottom-left-radius: 0;` (ya existe, no cambiar).
- `.item-group-container .add-new-section`: `border: 1px dashed #00000047; border-radius: 20px; background: transparent; color: var(--ht-muted-strong); font-family: var(--font-mono); font-size: 11px; text-transform: uppercase; letter-spacing: 0.03em;`
- `.add-new-item a`: `border-style: dashed; border-color: #00000047;`
- `.no-items`: `border: 1px dashed #00000047; border-radius: 16px; background: transparent; box-shadow: none; color: var(--ht-muted-strong);`
- `.widget-list .add-widget-launcher`: **fantasma píldora** `border: 1px dashed #00000047; border-radius: 99px; color: var(--ht-ink); padding: 6px 14px; font-size: 12px;` hover `background: var(--ht-ink); color: #fff;` y `svg path { fill: currentColor; }` en ambos estados.
- `.item-group-container` (Home.vue): mantener grid/columnas; `gap: 1rem;` sin cambios estructurales.
- `.no-data` (Home.vue): `border: 1px solid var(--ht-hairline); border-radius: 16px; background: transparent; color: var(--ht-ink); font-family: var(--font-headings); font-weight: 600;`

### 2.5 Botones de settings/config y formularios

Selectores en `src/components/FormElements/Button.vue`, `Input.vue`, `Toggle.vue`, `Tabs.vue`, `Select/SchemaForm` (usa `.v-select` en `global-styles.scss`), `Settings/ConfigLauncher.vue`, `Configuration/ConfigContainer.vue`, `CustomCss.vue`, `JsonEditor.vue`, `InteractiveEditor/*`:

- **Base global de botones** (`:where(button)` de Button.vue y resto): **fantasma píldora** — `border-radius: 99px; min-height: 38px; padding: 0 16px; border: 1px solid var(--ht-hairline); background: transparent; color: var(--ht-ink); font-family: var(--font-body); font-weight: 500; font-size: 13px; letter-spacing: -0.01em; box-shadow: none;` `:hover:not(:disabled):not(.disallowed)`: `background: var(--ht-ink); color: #fff; border-color: var(--ht-ink);` `:disabled, .disallowed`: `opacity: var(--dimming-factor);`
  - Nota: `Button.vue` fija `font-size: 1.2rem; min-width: 10rem; padding: 0.5rem 0.75rem; margin: 0.5rem auto;` para `button`; sobrescribir con `html[data-theme='halftone'] button { font-size: 13px; min-width: 0; padding: 0 18px; height: 40px; margin: 0.25rem; }` y dejar que `Button` conserve `display:flex; gap:0.5rem; flex-direction: row-reverse;`.
- **Píldora negra (CTA primario)** — lista cerrada:
  - `button.save-button` (CustomCss.vue)
  - `.save-cancel-btn-container button` (SaveCancelButtons.vue)
  - `.action-bar button.primary-action` (JsonEditor.vue)
  - `.confirm-dialog .actions .confirm` (ConfirmDialog.vue; en `.danger` conserva `background: var(--danger)` y `color: #fff`)
  - `.edit-mode-bottom-banner .save-buttons-container button` — **Decisión:** los botones de guardado del banner de edición son la acción principal de esa superficie.
  Regla para todos: `background: var(--ht-ink); color: #fff; border: 1px solid var(--ht-ink); border-radius: 99px; height: 40px; padding: 0 8px 0 18px; gap: 10px;` con `svg { width: 24px; height: 24px; padding: 6px; border-radius: 50%; background: #fff; color: var(--ht-ink); transition: transform 0.45s var(--ht-ease); }` y `:hover svg { transform: rotate(45deg); }`.
- **Botón icono circular** (34–40px, radius 50%, bg ink, icono blanco 13–16px) — lista cerrada:
  - `.options-trigger` (36px)
  - `.nav-outer .burger` (36px)
  - `.page-titles svg.edit-icon` (32px)
  - `.modal-close-mobile` (40px)
  - `.panel-header .close-btn` (28px, ghost; excepción documentada)
  - `.options-panel .close-btn` (28px ghost)
  - `.widget-base button.action-btn` (28px ghost, hover ink)
  - `.collapse-toggle` / `.header-action` (28px ghost)
  - `.minimal-buttons .svg-button svg`, `.back-to-all-link` svg (32px ghost con hairline)
  - `.editor-toolbar .icon-btn` (32px ghost)
  - `.tab-scroll-btn` (32px ghost hairline)
  - `.clear-search` (30px ghost hairline)
- **Inputs de texto**:
  - `div.input-container input.input-field`: `border-radius: 99px; height: 44px; padding: 0 18px; border: 1px solid var(--ht-hairline); background: var(--ht-glass); backdrop-filter: blur(14px) saturate(1.4); color: var(--ht-ink); font-family: var(--font-body); font-size: 14px; font-weight: 500;` `:focus { border-color: var(--ht-hairline-strong); box-shadow: 0 0 0 2px #00000012; outline: none; }`
  - `label.input-label`: mono uppercase 10.5px `letter-spacing: 0.03em; text-transform: uppercase; color: var(--ht-muted-strong);`
  - `p.input-description`: 12px, `color: var(--ht-muted-strong); opacity: 1;`
  - `textarea.css-editor, .css-editor`: **card 16px** (no píldora): `border-radius: 16px; border: 1px solid var(--ht-hairline); background: var(--ht-glass); padding: 14px 16px; font-family: var(--font-monospace); font-size: 12.5px; color: var(--ht-ink);` `:focus { border-color: var(--ht-hairline-strong); box-shadow: 0 0 0 2px #00000012; }` (elimina la sombra gigante actual).
  - `.v-select .vs__dropdown-toggle`, `.theme-dropdown div.vs__dropdown-toggle, .base-theme-wrapper div.vs__dropdown-toggle`: `border-radius: 99px; border: 1px solid var(--ht-hairline); background: var(--ht-glass); min-height: 40px; padding: 0 12px; color: var(--ht-ink);`; `ul.vs__dropdown-menu`: `border-radius: 16px; background: var(--ht-paper); border: 1px solid var(--ht-hairline); box-shadow: var(--ht-shadow-soft);`; opción highlight `background: var(--ht-ink); color: #fff;`.
  - `.side-bar-search` y `form.normal input`: píldora (§2.2 y §2.10).
  - `label.toggle-switch`: `--on-color: #fff; --on-bg: #0e0e0e; --off-color: #8a877f; --off-bg: #dcd9d1; --switch-bg: #dcd9d1;` quitar `box-shadow` de `.switch`, `::after`, `::before`.
- **Botones de configuración**:
  - `a.config-button, button.config-button` (ConfigContainer.vue) y `button.config-button`: **fantasma píldora** ancha — `border-radius: 99px; border: 1px solid var(--ht-hairline); background: transparent; color: var(--ht-ink); min-width: 0; width: 100%; max-width: 24rem; height: 44px; padding: 0 18px; font-size: 13px; font-weight: 500;` hover `background: var(--ht-ink); color: #fff;`
  - `.config-buttons`: `background: transparent;`
  - `div.code-container .yaml-action-buttons`: `border: 1px solid var(--ht-rule); border-radius: 16px; background: var(--ht-paper);` y `a.yaml-button`: píldora con hairline (no underline permanente).
  - `.config-note`: `border: 1px solid var(--ht-rule); border-radius: 16px; background: transparent; color: var(--ht-muted-strong); opacity: 1;`
  - `.cm-container.min-box`: `border-radius: 16px; border: 1px solid var(--ht-hairline);` `.cm-editor`: `background: var(--ht-paper); color: var(--ht-ink);` `.cm-editor .cm-gutters`: `background: #eceae4; border-right: 1px solid var(--ht-rule); color: var(--ht-muted-strong);` `.cm-activeLine, .cm-activeLineGutter`: `background: #00000008;`.
  - `.editor-toolbar`, `.action-bar`: `background: var(--ht-paper); border-color: var(--ht-rule);`
  - `.editor-toolbar .format-btn`: **fantasma píldora** (radio 99px, hairline, 30px alto).
  - `.editor-status` chips: mantener radios 999px y colores semánticos.
  - `.tabs .tab__pagination`: `border-bottom: 1px solid var(--ht-rule); gap: 4px; padding: 4px;`
  - `.tab__nav__item`: **píldora** `border-radius: 99px; border: 0; background: transparent; color: var(--ht-ink); font-size: 13px; font-weight: 500; padding: 8px 14px;` hover `background: #0000000a;` `span { color: inherit; }`; `&.active { background: var(--ht-ink); span { color: #fff; font-weight: 500; } border-bottom-color: transparent; }` `:focus-visible { outline: 2px solid var(--ht-ink); outline-offset: 2px; }`
  - `.tab-item`: `background: var(--ht-paper) !important;`
  - `.display-options svg` (global-styles.scss): **círculo** 34px, `border-radius: 50%; border: 1px solid var(--ht-hairline); background: transparent; color: var(--ht-ink); height: 34px; width: 34px;` `&:hover, &.selected { background: var(--ht-ink); color: #fff; border-color: var(--ht-ink); }`
  - `.config-launcher` / `.theme-configurator-wrapper` / `.view-switcher`: fondo paper, hairline, radio 16px, sin backdrop-filter.
  - `.options-label, .theme-label` (global-styles.scss): mono uppercase 10.5px, `letter-spacing: 0.03em; color: var(--ht-muted-strong); opacity: 1;`
  - `.edit-mode-top-banner` / `div.edit-mode-top-banner`: `background: var(--ht-ink); opacity: 1;` `span { color: #fff; font-family: var(--font-mono); font-size: 11px; text-transform: uppercase; letter-spacing: 0.03em; font-weight: 400; }`
  - `div.edit-mode-bottom-banner`: `background: var(--ht-paper); border-top: 1px solid var(--ht-rule); box-shadow: 0 -10px 30px -20px #00000040;`
  - `.save-cancel-btn-container`: `border-top: 1px solid var(--ht-rule);` (no dashed); `button:focus { box-shadow: 0 0 0 2px #00000012; }` (no la sombra de color).

### 2.6 Modales y diálogos

Selectores en `src/components/FormElements/Modal.vue`, `ConfirmDialog.vue`, `LinkItems/IframeModal.vue`, `Settings/ConfigLauncher.vue`:

- `.modal-overlay`: `background: #0e0e0e66;` (scrim plano; sin backdrop-filter).
- `dialog.dashy-modal`: **card 20px** — `border-radius: 20px; background: var(--ht-paper); border: 1px solid var(--ht-hairline); box-shadow: 0 0 0 1px #00000008, 0 10px 30px -14px #00000040;` (sustituye la sombra `0 40px 70px…` y el borde `1px 1px 6px var(--primary)`).
- `dialog.dashy-modal .modal-close-mobile`: **círculo** 40px, `border-radius: 50%; background: var(--ht-ink); color: #fff;` hover `background: var(--ht-ink); color: #fff;`
- `dialog.dashy-modal .tabs` y `.tab__nav__items`: fondo transparente, gap 4px, tabs píldora (§2.5).
- `.confirm-dialog`: `border-radius: 20px; border: 1px solid var(--ht-hairline); background: var(--ht-paper); color: var(--ht-ink); box-shadow: 0 10px 30px -14px #00000040;` `.confirm-dialog::backdrop { background: #0e0e0e66; }` `.title { border-bottom: 1px solid var(--ht-rule); color: var(--ht-ink); font-family: var(--font-headings); font-weight: 600; font-size: 16px; letter-spacing: -0.02em; }` `.actions .btn`: fantasma píldora; `.actions .confirm`: píldora negra.
- `.interactive-editor-inner`: `background: var(--ht-paper); color: var(--ht-ink);` `h3`: sans 600 tracking -0.02em.
- `.close-button` (IframeModal.vue): **círculo** 36px anclado top-right con `right: 8px; top: 8px; border-radius: 50%; background: var(--ht-ink); color: #fff; border: 0;` hover igual.

### 2.7 Context menu

Selectores en `ItemContextMenu.vue` / `SectionContextMenu.vue`:

- `div.context-menu`: **card 16px** `background: var(--ht-paper); color: var(--ht-ink); border: 1px solid var(--ht-rule); border-radius: 16px; box-shadow: var(--ht-shadow-soft); opacity: 1; padding: 4px;`
- `div.context-menu ul.menu-section li`: `border-bottom: 1px solid var(--ht-rule); padding: 0.5rem 0.75rem; font-size: 13px;` hover `background: #0000000a;` (el CSS actual usa `--context-menu-secondary-color` como bg de hover; al ser ahora `#dcd9d1` da un hover gris correcto, pero el override lo fija a `#0000000a`).
- `div.context-menu ul.menu-section li.section-title`: mono uppercase 10.5px `color: var(--ht-muted-strong); letter-spacing: 0.03em;`
- `div.context-menu ul.menu-section.disabled li`: `opacity: 0.45;`

### 2.8 Toasts

Los estilos de toast se inyectan desde `src/utils/Toast.js` (`#dashy-toasts`, `.dashy-toast`); no se edita JS, se sobrescribe desde el tema:

- `.dashy-toast`: **píldora/16px** `border-radius: 16px; background: var(--ht-ink); color: #fff; border: 0; box-shadow: 0 10px 30px -14px #00000040; padding: 0.65rem 1rem; font-family: var(--font-body); font-size: 13px; font-weight: 500;`
- `.dashy-toast--success, .dashy-toast--error, .dashy-toast--warning`: `background: var(--ht-ink); color: #fff; border: 0;` y barra lateral semántica: `box-shadow: inset 3px 0 0 var(--success / --danger / --warning), 0 10px 30px -14px #00000040;` (cada variante con su color).
- `.dashy-toast__action`: `border: 1px solid #ffffff59; border-radius: 99px; padding: 2px 12px; font-size: 12px;` hover `background: #ffffff26;`
- `.dashy-toast__close`: `opacity: 0.6;` hover `opacity: 1;`

### 2.9 Footer

Selector en `Header/PageStrcture/Footer.vue` (`footer`, `:global(footer a)`):

- `footer`: `background: transparent; border-top: 1px solid var(--ht-rule); color: var(--ht-muted-strong); opacity: 1; padding: 0.75rem 1rem; margin-top: 2rem;`
- `footer a` y `footer *`: `font-family: var(--font-mono); font-size: 10.5px; letter-spacing: 0.03em; text-transform: uppercase;`
- `footer a`: `color: var(--ht-muted-strong); text-decoration: none;` hover `color: var(--ht-ink); text-decoration: underline; text-underline-offset: 3px;`
- `footer a:hover:after` / enlaces de nav reutilizables: no añadir pseudo-elementos nuevos aquí.

### 2.10 Widgets

Selectores en `WidgetBase.vue`, `views/Minimal.vue`, `Workspace/WidgetView.vue`:

- `.widget-base`: **card 16px** — `border-radius: 16px; background: var(--ht-paper); border: 1px solid var(--ht-hairline); box-shadow: none; padding: 1rem;` (el fondo `transparent` de `--widget-base-background` se cambia aquí porque los widgets necesitan superficie propia sobre la card de sección; **Decisión**).
- `.widget-label`: mono uppercase 10.5px, `letter-spacing: 0.03em; color: var(--ht-muted-strong);`
- `.widget-base button.action-btn`: **círculo** 28px ghost, `border-radius: 50%; background: transparent; color: var(--ht-ink); opacity: 1; border: 0; width: 28px; height: 28px; padding: 0; display: grid; place-items: center;` hover `background: var(--ht-ink); color: #fff;` (icons: `svg { width: 14px; height: 14px; }`).
- `.widget-base .widget-wrap.has-error`: `background: color-mix(in srgb, var(--warning) 12%, transparent); border-radius: 12px;` hover `background: transparent;`
- `.widget-base .widget-error p.error-msg`: `color: var(--warning); font-size: 13px; font-weight: 600;` `p.error-output`: mono 11px ink; `p.retry-link`: ink, underline 1px.
- `.widget-wrap` interno (charts, tablas, listas, iframes): **no sobrescribir** colores de fondo/texto ni `svg` genéricos aquí; los widgets que traen su propio tema usan sus variables (`--widget-text-color`, `--widget-background-color`, `--widget-accent-color`). Ver §5.

### 2.11 Minimal view

Selectores en `views/Minimal.vue`, `MinimalHeading.vue`, `MinimalSection.vue`, `MinimalSearch.vue`:

- `.minimal-home`: `background: var(--ht-paper); color: var(--ht-ink);`
- `.title-and-search h1`: `font-weight: 900; letter-spacing: -0.02em; color: var(--ht-ink); font-family: var(--font-headings);`
- `.minimal-section-heading` / `div.minimal-section-heading`: **card superior 20px** — `background: var(--ht-paper); color: var(--ht-ink); border: 1px solid var(--ht-hairline); border-bottom: none; border-radius: 20px 20px 0 0;` `h3.section-title`: sans 14px 600 tracking -0.02em; `&.selected { background: var(--ht-ink); }` `&.selected h3.section-title, &.selected .section-icon { color: var(--ht-paper); }`
- `.minimal-section-inner`: `background: var(--ht-paper); border: 1px solid var(--ht-hairline); border-top: 0; border-radius: 0 0 20px 20px;` `&.selected { border-color: #00000047; }`
- `.minimal-headings-wrap, .minimal-headings-row`: `gap: 4px;` (sin fondo).
- `.minimal-headings-wrap .tab-scroll-btn`: **círculo** 32px ghost hairline.
- `.minimal-buttons .svg-button svg`: círculo 34px ghost (borde hairline), `border-radius: 50%;`
- `.minimal-home .minimal-buttons .view-switcher`: card 16px paper + hairline.
- `.minimal-home .no-data`: `background: var(--ht-paper); color: var(--ht-ink); border: 1px solid var(--ht-rule); border-radius: 16px;`
- `.minimal-section-inner .minimal-widget-wrap`: `padding: 1rem;` mantiene el padding; `.widget-base` dentro sigue §2.10.
- `form.minimal input`: píldora §2.2.

### 2.12 Workspace

Selectores en `views/Workspace.vue`, `Workspace/SideBar.vue`, `SideBarItem.vue`, `WebContent.vue`, `WidgetView.vue`:

- `nav.side-bar`: `background: var(--ht-paper); border-right: 1px solid var(--ht-rule); color: var(--ht-ink);`
- `nav.side-bar .side-bar-tools .side-bar-search`: **píldora** 36px, `border-radius: 99px; border: 1px solid var(--ht-hairline); background: transparent; padding: 0 12px; font-size: 12px;` focus `border-color: var(--ht-hairline-strong); box-shadow: 0 0 0 2px #00000012;`
- `nav.side-bar .side-bar-toggle, nav.side-bar .close-app`: **círculo** 34px; hover `background: var(--ht-sidebar-hover, #eceae4);`
- `.side-bar-tools .side-bar-toggle`: `border-radius: 50%; min-height: 34px;`
- `.side-bar-item`: **píldora** `border-radius: 99px; background: transparent; color: var(--ht-ink); min-height: 38px;` hover/`.active`: `background: #eceae4;` `.active { box-shadow: none; }` (elimina el `inset 3px 0 0`), `:focus-visible { outline: 2px solid var(--ht-ink); outline-offset: -2px; }`
- `.sub-side-bar`, `.sub-side-bar .sub-item-group`: `border-radius: 16px; background: transparent; border: 1px solid var(--ht-hairline);`
- `.side-bar-section:not(:last-child)`, `.open-apps`: `border-top/bottom: 1px solid var(--ht-rule);` (no dashed).
- `.open-apps .side-bar-label`: mono uppercase 10.5px muted-strong.
- `.web-content`, `.workspace-widget-view`: `background: var(--ht-paper);` (sin cambios de layout).
- `.switch-view-buttons a`: `border-radius: 50%;` hover `background: #eceae4;`

### 2.13 Tooltips

Estilos inyectados desde `src/directives/Tooltip.js` (`.dashy-tooltip .tooltip-inner`); sobrescribir desde el tema:

- `.dashy-tooltip .tooltip-inner`: `background: #0e0e0e; color: #fff; border: 1px solid #0e0e0e; border-radius: 12px; padding: 6px 10px; font-family: var(--font-mono); font-size: 11px; letter-spacing: 0.02em; line-height: 1.35;`
- `.dashy-tooltip .tooltip-arrow`: hereda el color de flecha de `--description-tooltip-color` (`#0e0e0e`), no tocar.
- `.dashy-tooltip .tooltip-inner` dentro de `StatusIndicator` (`--status-color`): mantener borde/color semántico solo si el componente lo fija con `!important`; si no, la regla de arriba gana y el dot ya comunica el estado.

---

## 3. Reglas de "acciones más simples"

Criterio único: **una acción = una forma**. Nada de dobles bordes, sombras apiladas ni fondos con degradado. Si un botón era texto con borde + fondo + sombra, queda en una de estas tres familias.

### 3.1 Botón icono circular (34–40px, `border-radius: 50%`, bg ink, icono blanco 13–16px)

Solo icono, sin label visible. Se usa para utilidades y apertura/cierre:

- Abrir/cerrar ajustes: `.options-trigger`
- Menú responsive: `.nav-outer .burger`
- Cerrar modal: `dialog.dashy-modal .modal-close-mobile`, `.close-button` (IframeModal)
- Cerrar panel/opciones: `.options-panel .close-btn`
- Acciones de widget: `.widget-base button.action-btn` (update/edit/remove)
- Colapsar sección / acciones de sección: `.collapse-toggle`, `.header-action`
- Limpiar búsqueda: `.clear-search`
- Iconos de toolbar del editor: `.editor-toolbar .icon-btn`
- Controles minimal/workspace: `.tab-scroll-btn`, `.side-bar-toggle`, `.side-bar-item` no (es píldora con texto), `.svg-button svg`, `.page-titles svg.edit-icon`, `.display-options svg`
- Variante **ghost** (transparente + hairline o sin borde, icono ink, hover bg ink + icono blanco) para los que viven dentro de cards/toolbars: `close-btn`, `action-btn`, `collapse-toggle`, `header-action`, `icon-btn`, `clear-search`, `tab-scroll-btn`, `svg-button`. Variante **sólida** (bg ink, icono `#fff`) para los que flotan sobre el fondo: `options-trigger`, `burger`, `modal-close-mobile`, `IframeModal .close-button`.

### 3.2 Píldora negra (CTA: bg ink, color #fff, `border-radius: 99px`, alto ~40px, padding `0 8px 0 18px`, icono en círculo blanco 24px que rota 45deg en hover)

Una sola por vista/superficie; es la acción que guarda o confirma:

- `button.save-button` (CustomCss)
- `.save-cancel-btn-container button`
- `.action-bar button.primary-action` (JsonEditor)
- `.confirm-dialog .actions .confirm` (danger: bg `--danger`, color `#fff`)
- `.edit-mode-bottom-banner .save-buttons-container button`
- El CTA "guardar" de `CloudBackupRestore` / `EditModeSaveMenu` cuando reutilice `Button` con clase primaria (aplicar cualquiera de los selectores previos; si no existe clase, usar `button.primary` como hook).

No añadir píldora negra a: navegación, tabs activos (esos usan bg ink pero son chips, no CTA), ni botones repetidos en listas.

### 3.3 Píldora fantasma (transparente, border 1px hairline, radio 99px, texto ink)

Acciones secundarias, filtros, opciones, confirmaciones no destructivas:

- Base de `:where(button)` (Button.vue) y todos los botones de `OptionsPanel`, `ConfigContainer` (`a.config-button, button.config-button`), `JsonEditor` (`format-btn`, `.action-bar button` no primario), `EditModeBottomBanner` (resto de botones), `.options-panel .action-btn`, `.auth-row` botones, `schema-editor.scss` botones, `SaveCancelButtons` cancelar, `.confirm-dialog .actions .btn:not(.confirm)`, `.config-note`, `.add-widget-launcher`, `.theme-selector-section svg.color-button` (circular si es solo icono; con texto, píldora).

### 3.4 Fantasma sin borde (texto + subrayado 1px en hover)

Enlaces y navegación, donde el peso visual no debe competir con el contenido:

- `.nav-outer nav .nav-item` (con subrayado `::after` scaleX)
- `footer a`
- `.page-titles span.subtitle` (no interactivo)
- `a.config-button` dentro de `config-buttons` puede quedarse como píldora fantasma ancha; no mezclar ambas en la misma lista.

### 3.5 Qué se elimina

- **Sombras**: `--item-shadow`, `--item-hover-shadow`, `--item-group-shadow`, `--settings-container-shadow`, la sombra de `dialog.dashy-modal` (`0 40px 70px -2px…`), la de `ConfirmDialog` (`0 20px 50px -10px…`), la de `.dashy-toast` (`0 4px 12px…`), las de toggle (`box-shadow: inset…`, `0 0 1px #666`, `0 0 0 3px rgba(0,0,0,.1)`) y las de `.css-editor:focus`. Quedan solo: hairline (`1px solid #00000012`) y **una** sombra suave (`0 10px 30px -14px #00000040`) en inputs de búsqueda, modales, paneles, context menus y toasts.
- **Gradientes**: `background: linear-gradient(0deg, var(--background) 0%, var(--background-darker) 100%)` en `section.settings-outer > section` (SettingsContainer.vue) y cualquier `getBackgroundImage()` heredado del usuario (no tocar la lógica de imagen de fondo del usuario; el tema solo fija el fondo por defecto).
- **Bordes dobles**: `border: 1px solid var(--primary)` + `box-shadow: 1px 1px 6px var(--primary)` en modales, inputs y `Button`; `outline` + `border` simultáneos en foco (sustituir por `outline: 2px solid var(--ht-ink)` o `box-shadow: 0 0 0 2px #00000012`, no ambos); `border-bottom` + `border-radius` en `.search-field` y tabs.
- **Dashed** en chrome permanente: `.section-header`, `.auth-row`, `.save-cancel-btn-container`, `.side-bar-section`, `.open-apps` pasan a `solid var(--ht-rule)`; dashed solo en affordances de "añadir" (`.add-new-section`, `.add-new-item a`, `.item.add-new`, `.add-widget-launcher`, `.no-items`).
- **Efectos**: `backdrop-filter` se queda **solo** en inputs píldora translúcidos (`form.normal input`, `form.minimal input`, `input.input-field`, `.css-editor`, `.v-select .vs__dropdown-toggle`, `nav.side-bar .side-bar-search`) y nunca en modales, header, sidebar ni paneles.
- **Escala/filtros de iconos**: `--item-icon-transform` y `--item-icon-transform-hover` a `none`; sin `transform: scale()` en hover de items ni status indicators.
- **Uppercase decorativo**: se limita a labels mono (`label`, `.options-label`, `.theme-label`, `.subtitle`, `.widget-label`, `.section-title` de context menu, `.side-bar-label`, `footer`). Títulos `h1/h2/h3` de secciones y páginas van en Inter Tight 600/900, tracking -0.02em, **sin** uppercase.

---

## 4. Tipografía y motion

### 4.1 Tipografía

- `--font-body: 'Inter Tight', Arial, sans-serif;`
- `--font-headings: 'Inter Tight', Arial, sans-serif;`
- `--font-monospace: 'Geist Mono', ui-monospace, monospace;`
- `@font-face` en `_halftone.scss` (fuera del bloque `html[data-theme]`): Inter Tight variable 100–900, `font-display: swap`; Geist Mono 400–500, `font-display: swap`.
- Cuerpo/UI: `font-weight: 500`, `letter-spacing: -0.02em` en títulos; `-0.01em` en texto de 13–14px; nunca tracking positivo en sans.
- Títulos: `h1, h2, .heading` → `font-weight: 900; letter-spacing: -0.02em; line-height: 0.95–1.05;` (page title, minimal title). `h3` de secciones → 600.
- Labels micro: mono, uppercase, `font-size: 10.5px–11px`, `letter-spacing: 0.02em–0.04em`, `color: var(--ht-muted-strong)` (AA). Se aplica a: `.options-label, .theme-label, .editor label, form.normal label, label.input-label, .widget-label, .section-title, .side-bar-label, .subtitle, footer, .clock`-like metadatos.
- Números: `font-variant-numeric: tabular-nums;` en relojes/versiones/contadores de widgets que lo ya permitan (solo en los contenedores Dashy, no dentro de widgets de terceros).
- Inputs y placeholders: Inter Tight 500/600; placeholders en `#b9b6ae`.
- Normalizar en el tema: `html[data-theme='halftone'] { body, div, p, a, span, label, input, button, .text { font-family: var(--font-body); letter-spacing: -0.01em; } code, pre, pre *, .jsoneditor *, .mono * { font-family: var(--font-monospace); letter-spacing: 0; } }` — respetar `typography.scss` y no romper CodeMirror (usa `var(--font-monospace)` ya).

### 4.2 Motion

- Curva estándar: `--ht-ease: cubic-bezier(0.2, 0.7, 0.2, 1)`.
- Transiciones de transform (arrow chevrons, icono de CTA `rotate(45deg)`, `edit-icon`, reset): `transform 0.45s var(--ht-ease)`.
- Transiciones de color/borde/fondo: `0.2s ease` (o `0.15s` en chips/tabs).
- Subrayado nav: `::after` con `transform: scaleX(0)` → `scaleX(1)`, `transform-origin` 100% → 0, `0.45s var(--ht-ease)`.
- Sin animaciones de `box-shadow` ni `filter`; sin keyframes nuevos.
- `@media (prefers-reduced-motion: reduce)`: dentro del bloque del tema, `*, *::before, *::after { transition-duration: 0.01ms !important; animation-duration: 0.01ms !important; animation-iteration-count: 1 !important; scroll-behavior: auto !important; }` (decisión: cubre globalmente los componentes que hoy no lo respetan, respetando el guard existente de `SettingsContainer.vue` y `Toast.js`).

---

## 5. Casos que NO se deben romper (5–8)

1. **Legibilidad de widgets con contenido propio**: `Chart.js`/canvas de `Gauge.vue`, `PercentageChart.vue`, `Clock.vue`, `Chat`/listas de `AdGuardStats.vue`, `Gl*`, `CryptoPriceChart.vue`, `CustomApi.vue`, `EmbedWidget.vue` (iframe) y `Weather` fijan colores propios o usan `--widget-*`. No aplicar `color`, `background`, `filter` ni `svg { fill }` genéricos sobre `.widget-wrap *`; los overrides del tema se detienen en `.widget-base`, `.widget-label`, `.widget-error` y los `button.action-btn`. Los iframes (`.web-content iframe`, `.frame`, EmbedWidget) no deben recibir filtros ni fondos forzados.
2. **Estados hover / disabled / seleccionado**: mantener `:disabled`, `.disallowed`, `.disabled-link`, `.item.add-new`, `.drag-sort-ghost`, `.options-trigger.open`, `.side-bar-item.active`, `.tab__nav__item.active`, `.view-btn.is-active`, `.minimal-section-heading.selected` con un cambio visible de color/borde (nunca solo `opacity` por debajo de 0.45). `--dimming-factor: 0.7` se mantiene; todo texto interactivo deshabilitado ≥ 0.45.
3. **Foco por teclado**: conservar o mejorar los anillos de foco existentes (`outline: 2px solid var(--ht-ink); outline-offset: 2px` en `.item:focus`, `.nav-outer .burger:focus-visible`, `.tab__nav__item:focus-visible`, `.side-bar-item:focus-visible`, `.close-app:focus-visible`, `button:focus-visible`, `input:focus-visible`, `a:focus-visible`, `.options-panel .action-btn:focus-visible`). No usar `outline: none` sin sustituir por un `outline`/`box-shadow` de contraste equivalente; sobre fondo ink usar `outline-color: #fff`. `.close-app` sigue siendo alcanzable por teclado pese a `clip-path` (no tocar).
4. **Contraste AA en texto real**: ink sobre paper cumple de sobra; `#8a877f` (muted) sobre paper es bajo para texto de cuerpo, por eso el tema define `--ht-muted-strong: #6f6c65` y lo usa en cualquier label que sea necesario leer (formularios, errores, instrucciones, footer enlazado). `#8a877f` queda para metadatos decorativos y texto ≥ 0.8rem no esencial. Verificar contraste con una herramienta antes de dar por cerrado; si `#6f6c65` no llega a 4.5:1, oscurecer a `#63615b`. Blancos sobre `--danger`/`--warning`/`--success`: comprobar; si un chip semántico falla, usar texto ink sobre el color o el color oscurecido en `--error`/`--danger`/`--warning`.
5. **Modales, scrims y scroll**: `dialog.dashy-modal` mantiene `max-width: 72rem`, `max-height: 72rem`, `overflow: auto`, `resizable`, y en `phone` el fullscreen con `border-radius: 0` (no sobreescribir el radio móvil con 20px). `.modal-overlay` conserva `z-index: 50`; `.interactive-editor-inner` conserva su scroll; `ConfirmDialog` conserva `::backdrop`; el `modal-close-mobile` debe seguir visible en móvil (`display: inline-flex` en `phone`).
6. **Edit mode y drag-and-drop**: `.item.add-new`, `.add-new-section`, `.add-new-item a.border-dashed`, `.drag-sort-active`, `.drag-sort-ghost` (`outline: 2px dashed` + `opacity: .4`) deben seguir siendo visibles sobre paper; usar `--ht-hairline-strong`/`--ht-muted-strong` en lugar de `var(--primary)` donde el CSS actual asume color de contraste. `.edit-mode-top-banner` y `.edit-mode-bottom-banner` mantienen contraste texto/fondo (ink/paper invertido) y no deben tapar la barra de guardado; `body` no debe recibir `overflow: hidden` desde el tema.
7. **Status indicators y semántica de color**: los `.dot` de `StatusIndicator.vue` (`dot-green/red/yellow/grey`), el modo `a11y-mode` (formas cuadrado/triángulo/rombo) y los colores de `Toggle` ON/OFF y de `JsonEditor .editor-status` (`chip-ok/chip-warn/chip-err`) no se redefinen a monocromo: son información, no decoración. Los estados de error (`p.config-disabled-note`, `p.no-permission-note`, `.widget-error p.error-msg`) deben seguir distinguiéndose por color y no solo por peso.
8. **Minimal view y Workspace responsive**: `.minimal-section-heading`, `.minimal-section-inner`, `.minimal-section-inner.selected` (min-height 300px) y `.item-group-container` conservan sus grids y breakpoints (`--minimal-col-count`, `--col-count`, `--item-col-count`); `nav.side-bar` conserva `--side-bar-width`/`--side-bar-width-expanded` y el layout horizontal colapsado en `phone`, con `overflow-x: auto`; no fijar `height`/`width` en px que rompan el colapso ni ocultar `.title` cuando `expanded`.
