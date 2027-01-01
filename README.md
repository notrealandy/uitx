# uitx

Minimalist, GPU-accelerated UI toolkit for **Tox** built on top of `wintx` and `drwtx`.

`uitx` uses a **flat-array frame tree** (`Vec<UiNode>` with integer indices — zero per-node heap allocations), GPUI-style fluent styling (`uitx:style():w(...):pad(...):bg(...)`), and indented container blocks (`ui:div(...)` / `ui:row(...)` / `ui:col(...)` / `ui:end_el()`).

Because it hooks onto any `wintx` + `drwtx` frame instead of owning the app loop, you can use it for:
- Standalone desktop apps (with native macOS `BLUR_HUD` vibrancy glass)
- 2D game HUDs and menus rendered right over your game world
- 3D game overlays later without changing the UI layer

---

## Table of Contents

- [Project Setup](#project-setup)
- [Recommended Folder Structure](#recommended-folder-structure)
- [Minimal Starter App](#minimal-starter-app)
- [Frame Lifecycle](#frame-lifecycle)
- [Containers & Layout](#containers--layout)
- [Styling Reference (`uitx:style()`)](#styling-reference-uitxstyle--uitxid)
- [Unitless Stylesheets (`.tcss`)](#unitless-stylesheets-tcss)
- [Widgets Reference](#widgets-reference)
- [Keyboard Shortcuts (`text_input`)](#keyboard-shortcuts-text_input)
- [Interaction Helpers](#interaction-helpers)
- [Reusable Components](#reusable-components)
- [macOS Frosted Glass Style](#macos-frosted-glass-style)
- [Performance Tips](#performance-tips)

---

## Project Setup

### 1. Create `tox.toml`

```toml
[package]
name = "my_app"
version = "0.1.0"
description = "My Tox desktop app"

[dependencies]
wintx = "0.1.0"
drwtx = "0.1.0"
uitx = "0.1.0"
```

### 2. Add the libraries into `toxlibs/`

```bash
mkdir -p toxlibs
cp -R /path/to/wintx toxlibs/wintx
cp -R /path/to/drwtx toxlibs/drwtx
cp -R /path/to/uitx  toxlibs/uitx
```

### 3. Build & bundle (macOS `.app`)

```bash
toxc_bs bundle .
open target/release/my_app.app
```

If your app loads images or custom fonts from `assets/`, `toxc_bs bundle` automatically copies `assets/` into `Contents/Resources/assets/`.

---

## Recommended Folder Structure

Keep files small and focused (~50–150 lines each) instead of dumping everything into `main.tox`:

```text
my_app/
├── tox.toml
├── assets/                 # Optional images, icons, fonts
├── toxlibs/
│   ├── wintx/
│   ├── drwtx/
│   └── uitx/
└── src/
    ├── main.tox            # Window, resize callback, event loop
    ├── state/
    │   └── mod.tox         # AppState struct + create_state()
    └── ui/
        ├── mod.tox         # Top-level render_frame() layout composer
        ├── components.tox  # Reusable widgets/cards/pills
        ├── sidebar.tox     # Left navigation pane
        └── content.tox     # Main scrollable view
```

---

## Minimal Starter App

`src/main.tox`:

```tox
import std:time
import @toxlibs::wintx
import @toxlibs::drwtx
import @toxlibs::uitx

struct AppState
    r Renderer
    ui Ui
    w float
    h float
    scale float
    count int64
    query string
    volume float
    dark bool
end

fun render_frame(mut st AppState)
    let r Renderer = st.r
    let ui Ui = st.ui

    if !r:begin(0.0, 0.0, 0.0, 0.0) then
        st.r = r
        return
    end

    ui:start(st.w, st.h)

    ui:col(uitx:style():w(st.w):h(st.h):middle())
        ui:col(
            uitx:style()
                :w(380.0)
                :pad(28.0)
                :gap(14.0)
                :radius(18.0)
                :bg(drwtx:color_rgba(18, 22, 28, 0.56))
                :border(1.0, drwtx:color_rgba(255, 255, 255, 0.12))
                :box_shadow(20.0, drwtx:color_rgba(0, 0, 0, 0.45))
        )
            ui:label("Hello uitx", 26.0, drwtx:color_white())

            let s_val string = st.query
            if ui:text_input("search", 324.0, mut s_val, "Type something...") then
                st.query = s_val
            end

            ui:checkbox("dark_chk", "Dark mode", mut st.dark)
            ui:slider("vol_slider", 324.0, mut st.volume, 0.0, 1.0)
            ui:bar(324.0, 14.0, st.volume, drwtx:hex("#1DB954"))

            ui:row(uitx:style():w(324.0):gap(10.0))
                if ui:button_primary("inc", "+1") then
                    st.count = st.count + 1
                end

                if ui:button_danger("reset", "Reset") then
                    st.count = 0
                end
            ui:end_el()
        ui:end_el()
    ui:end_el()

    ui:draw(mut r)
    r:end_frame()

    st.r = r
    st.ui = ui
end

fun handle_resize(mut st AppState, w float, h float)
    st.w = w
    st.h = h

    let r Renderer = st.r
    r:resize(w, h, st.scale)
    st.r = r

    render_frame(mut st)
end

fun on_resize(ctx *void, w float, h float)
    wintx:with_resize_ctx<AppState>(ctx, w, h, handle_resize)
end

pub fun main()
    let win Window = wintx:new()
        :title("my_app")
        :width(900.0)
        :height(640.0)
        :centered()
        :titlebar(TITLEBAR_SEAMLESS)
        :blur(BLUR_HUD)
        :dark_mode(true)
        :create()

    let scale float = win:backing_scale()
    let r Renderer = drwtx:new(win:native_view(), win.width, win.height, scale)
    let ui Ui = uitx:new()
    let st AppState = AppState(r, ui, win.width, win.height, scale, 0, "", 0.6, true)

    unsafe
        let rslot ResizeSlot = ResizeSlot((&st) as *void, on_resize)
        wintx:set_resize_slot(&win, &rslot)
    end

    win:show()

    let ev Event = Event(EVENT_NONE, KEY_UNKNOWN, 0, MOUSE_NONE, 0.0, 0.0, 0.0, 0.0)
    let last_input_ms int64 = time:now_ms()

    while win:is_open() do
        let frame_t0 int64 = time:now_ms()
        let got_event bool = false

        while win:next_event(mut ev) do
            got_event = true
            last_input_ms = frame_t0

            let u Ui = st.ui
            u:event(&ev)
            let typing bool = u:has_focus()
            st.ui = u

            if !typing &&
                  ev.kind == EVENT_KEY_DOWN &&
                  ev.key == KEY_ESCAPE then
                win:close()
                break
            end

            if ev.kind == EVENT_RESIZE then
                st.w = win.width
                st.h = win.height
                st.scale = win:backing_scale()

                let rr Renderer = st.r
                rr:resize(st.w, st.h, st.scale)
                st.r = rr
            end
        end

        if !win:is_open() then
            break
        end

        render_frame(mut st)

        /* Cap to ~60 Hz while active; slow to ~20 Hz when idle to save power */
        let target_ms int64 = 16
        if !got_event &&
              frame_t0 - last_input_ms > 500 then
            target_ms = 50
        end

        let elapsed int64 = time:now_ms() - frame_t0
        if elapsed < target_ms then
            time:sleep_ms(target_ms - elapsed)
        end
    end

    let dr Renderer = st.r
    drwtx:destroy(move dr)
    wintx:destroy(move win)
end
```

---

## Frame Lifecycle

Every rendered frame follows 4 steps:

1. **`ui:event(&ev)`** — feed every `wintx` event from the inner `poll_event()` drain loop. Tracks mouse position (flipped to top-down coords automatically), clicks, releases, scroll deltas, `Shift`/`Cmd`, typing, Backspace, Enter, and Escape.
2. **`ui:start(st.w, st.h)`** — clears the flat node pool while preserving allocated capacity.
3. **Declare your tree** — call `ui:div(...)`, `ui:col(...)`, `ui:row(...)`, widgets, and `ui:end_el()` (add `:overflow_x()` / `:overflow_y()` / `:overflow_auto()` to scroll).
4. **`ui:draw(mut r)`** — runs:
   - **Pass 1 (`measure_node`):** bottom-up intrinsic sizing (uses `drwtx:text_size` / `measure_text`)
   - **Pass 2 (`layout_node`):** top-down flexbox positioning, wrapping, and smooth eased scrolling
   - **Pass 3 (`paint_node`):** emits `drwtx` GPU draw calls and records hit rectangles for the next frame

Then resets edge-triggered input flags (`mouse_clicked`, `key_buf`, `backspace_count`, `scroll_dx`, `scroll_dy`).

---

## Containers & Layout

Every container opened with `col`, `row`, or `scroll` **must** be closed with `ui:end_el()`.

| Call | Description |
|---|---|
| `ui:div(style)` | Universal flex container (defaults to `row`; switch with `:flex_col()`). |
| `ui:col(style)` | Vertical flex column. Children stack top-to-bottom. |
| `ui:row(style)` | Horizontal flex row. Children flow left-to-right. |
| `ui:end_el()` | Closes the most recently opened container. |
| `ui:spacer(weight)` | Invisible flexible spacer that expands to fill leftover space in a `row` or `col` (e.g. put one on each side of a pill to center it). |
| `ui:hr(col)` | 1px horizontal divider rule (replaces empty `ui:row(h=1.0)` spacer hacks). |

> **Tip:** To render a game world underneath `uitx`, draw your 2D/3D scene with `drwtx` right after `r:begin(...)`, then call `ui:start(...)` → build HUD/menus → `ui:draw(mut r)` → `r:end_frame()`.

---

## Styling Reference (`uitx:style()` / `uitx:id()`)

`uitx:style()` creates a pure value `Style` struct. You can also start with `uitx:id("play_btn")` or `uitx:class("card")` to attach stylesheet selectors:

```tox
ui:div(
    uitx:style()
        :flex_col()
        :w(320.0)
        :pad_xy(16.0, 10.0)
        :gap(12.0)
        :radius(14.0)
        :bg(drwtx:color_rgba(255, 255, 255, 0.08))
        :bg_hover(drwtx:color_rgba(255, 255, 255, 0.16))
        :border(1.0, drwtx:color_rgba(255, 255, 255, 0.10))
)
    ...
ui:end_el()
```

### Sizing & Spacing

| Setter | Description |
|---|---|
| `:w(val float)` | Fixed width in logical pixels. |
| `:h(val float)` | Fixed height in logical pixels. |
| `:min_w(val float)` / `:max_w(val float)` | Minimum / maximum width bounds (`0.0` = unset). |
| `:min_h(val float)` / `:max_h(val float)` | Minimum / maximum height bounds (`0.0` = unset). |
| `:pad(val float)` | Equal inner padding on all 4 sides. |
| `:pad_xy(px float, py float)` | Horizontal (`px`) and vertical (`py`) inner padding. |
| `:pad_trbl(t, r, b, l)` | Individual top, right, bottom, left inner padding. |
| `:margin(val float)` | Equal outer margin on all 4 sides. |
| `:margin_xy(mx float, my float)` | Horizontal (`mx`) and vertical (`my`) outer margin. |
| `:margin_trbl(t, r, b, l)` | Individual top, right, bottom, left outer margin. |
| `:gap(val float)` | Spacing between adjacent child elements. |
| `:grow(weight float)` | Expands element to share leftover space along the parent's main axis (and fills width for buttons inside a `col`). |

### Flex Alignment & Positioning

| Setter | Description |
|---|---|
| `:align_start()` / `:align_center()` / `:align_end()` / `:align_stretch()` | Cross-axis child alignment (vertical in a `row`, horizontal in a `col`). |
| `:justify_start()` / `:justify_center()` / `:justify_end()` | Main-axis packing. |
| `:justify_between()` / `:justify_around()` / `:justify_evenly()` | Main-axis space distribution. |
| `:middle()` | Shorthand for `:align_center():justify_center()`. |
| `:flex_row()` / `:flex_col()` | Direction for `ui:div(...)` (defaults to `row`). |
| `:flex_wrap()` | Wraps overflowing children of a `row` onto new lines (responsive card grids). |
| `:absolute(x float, y float)` | Positions element at exact window coordinates (great for corner HUDs). |

### Visuals & Interactivity

| Setter | Description |
|---|---|
| `:radius(val float)` | Corner radius in logical pixels. |
| `:opacity(alpha float)` | Subtree opacity (`0.0..1.0`), multiplied down to all children. |
| `:clip()` | Clips overflowing children to this container's rounded bounds (`overflow: hidden`). |
| `:overflow_x()` / `:overflow_y()` / `:overflow_auto()` | Turns any `div`/`row`/`col` (with an `id`) into a smooth eased scroll container on X, Y, or both axes with auto-sized pill scrollbars. |
| `:scrollbar_width(val float)` | Custom scrollbar pill thickness (default `4.0`). |
| `:scrollbar_color(col Color)` | Custom scrollbar pill color (defaults to macOS translucent white). |
| `:bg(col Color)` | Solid or translucent background fill. |
| `:bg_hover(col Color)` | Hover fill (requires `:key(id)` on containers; automatic on buttons). |
| `:bg_active(col Color)` | Pressed/active fill while mouse button is held down. |
| `:grad(c1 Color, c2 Color)` | Vertical linear gradient fill from `c1` (top) to `c2` (bottom). |
| `:grad_dir(c1, c2, dx, dy)` | Angled linear gradient along `(dx, dy)`. |
| `:border(width float, col Color)` | Uniform border stroke width and color. |
| `:border_hover(col Color)` | Border color override on hover. |
| `:border_t/r/b/l(width, col)` | Per-side hairline borders (eliminates divider spacer rows). |
| `:box_shadow(blur float, col Color)` | Soft analytical GPU drop shadow. |
| `:key(id string)` | Assigns a stable string ID to a container so it supports `:bg_hover(...)`, `:bg_active(...)`, `:border_hover(...)`, `ui:hovered(id)`, and `ui:clicked(id)`. |

> **Colors:** Use `drwtx` helpers — `drwtx:color_rgb(r, g, b)`, `drwtx:color_rgba(r, g, b, a)` (`r,g,b` in `0..255`, `a` in `0.0..1.0`), `drwtx:hex("#1DB954")`, `drwtx:hexa("#1DB954", 0.5)`, `drwtx:color_white()`, `drwtx:color_transparent()`.

---

## Unitless Stylesheets (`.tcss`)

`uitx` supports external **unitless `.tcss` stylesheets** (no `px` or `pt` suffixes — numbers match your `.tox` layout values directly).

### Loading stylesheets

Call `ui:load_css(path)` once at startup (works both from disk and inside bundled `.app` `Contents/Resources/` via `drwtx:resolve_resource`):

```tox
let ui Ui = uitx:new()
ui:load_css("assets/app.tcss")
```

In debug (`-dev`) builds, `uitx` **automatically live-reloads** all loaded `.tcss` files (including `@import`s) every `250ms` by swapping `ui.sheet` in place — zero restart, zero flicker, and all app state stays intact. In release builds it is completely disabled (zero overhead). Override manually anytime with `ui:set_css_hot_reload(true/false)`.

Split styles across multiple files with recursive `@import`:

```css
/* assets/app.tcss */
@import "sidebar.tcss";
@import "content.tcss";
@import "player.tcss";

.pill {
    height: 26;
    padding: 0 10;
    border-radius: 13;
    background: rgba(255, 255, 255, 0.08);
    align-items: center;
}

.pill:hover {
    background: rgba(255, 255, 255, 0.18);
}

.pill-active {
    background: white;
}
```

### Automatic File Scoping (CSS Modules style)

Every imported `.tcss` file is automatically scoped by its **filename stem** (so `.panel` in `sidebar.tcss` and `.panel` in `content.tcss` never collide):

```tox
ui:col(uitx:class("sidebar:panel"):h(height))        /* matches .panel in sidebar.tcss */
ui:col(uitx:class("content:panel"):w(width):h(h))    /* matches .panel in content.tcss */
ui:row(uitx:class("pill pill-active"))               /* matches multiple unscoped classes */
ui:row(uitx:id("play_btn"):cls("icon-btn"))          /* #id + .class + inline overrides */
```

### Cascade Order

1. Earlier `@import` files → later files
2. `.class` / `scope:class` (left-to-right for space-separated classes)
3. `#id`
4. `:hover` / `:active` pseudo-states
5. **Inline `uitx:style():...` overrides always win** (tracked via `set_flags` bitmask)

### Supported Properties (all unitless)

- **Sizing:** `width`, `height`, `min-width`, `max-width`, `min-height`, `max-height`
- **Spacing:** `padding`, `padding-{top,right,bottom,left}`, `margin`, `margin-{top,right,bottom,left}`, `gap`, `flex-grow` / `grow`
- **Layout:** `flex-direction` (`row` / `column` / `col`), `flex-wrap`, `align-items`, `justify-content`
- **Scrolling & Clip:** `overflow` (`hidden` / `auto` / `scroll`), `overflow-x`, `overflow-y`, `scrollbar-width`, `scrollbar-color`
- **Visuals:** `background` / `background-color` (solid colors or `linear-gradient(...)`), `border-radius`, `opacity`, `border`, `border-{top,right,bottom,left}`, `border-color`, `box-shadow`
- **Colors:** `#RRGGBB`, `rgb(...)`, `rgba(...)`, `transparent`, `none`, `white`, `black`
- **States:** `:hover`, `:active`

---

## Widgets Reference

### Display

| Call | Description |
|---|---|
| `ui:label(text, size, col)` | Single-line text using `drwtx`'s default font. |
| `ui:h1(text, col)` / `ui:h2(text, col)` / `ui:h3(text, col)` | Heading shorthands (`32.0`, `22.0`, `17.0`). |
| `ui:p(text, max_w, col)` | Wrapped paragraph shorthand (`14.0`). |
| `ui:label_font(text, size, font_name, col)` | Single-line text using a specific CoreText font (or custom font loaded via `drwtx:load_font`). |
| `ui:label_ellipsis(text, size, col, max_w)` | Truncates text with `...` to fit `max_w`. Results are memoized in `ui.ell_cache` and measured via `drwtx:measure_text` (zero wasted GPU textures). |
| `ui:label_wrapped(text, size, max_w, col)` | Multi-line word-wrapped text backed by `drwtx`'s cached wrap engine. |
| `ui:dot(radius, col)` | Filled circular swatch/badge. |
| `ui:bar(width, height, frac, fill)` | Horizontal progress bar (`frac` clamped to `0.0..1.0`). |
| `ui:image(&tex, width, height, radius)` | Renders a `drwtx` `Texture` (PNG, JPG, WebP, SVG, ICNS, or offscreen render target) with GPU rounded corners. |

### Interactive

| Call | Returns | Description |
|---|---|---|
| `ui:button(id, label)` | `bool` | Neutral dark button (`true` on click frame). |
| `ui:button_primary(id, label)` | `bool` | Primary green gradient button. |
| `ui:button_danger(id, label)` | `bool` | Danger button (turns red on hover). |
| `ui:button_styled(id, label, style)` | `bool` | Fully custom button using any `uitx:style()` style. |
| `ui:checkbox(id, label, mut checked)` | `bool` | Toggleable checkbox (`true` when toggled). |
| `ui:slider(id, width, mut val, min_v, max_v)` | `bool` | Smooth draggable horizontal slider (`true` when changed). |
| `ui:text_input(id, width, mut value, placeholder)` | `bool` | Single-line editable input with focus, blinking cursor, clipping, and shortcuts (`true` when changed). |

---

## Keyboard Shortcuts (`text_input`)

- **Click inside** to focus; **click outside** or press **`Escape`** to unfocus.
- **`Shift`** — uppercase letters (`A–Z`).
- **`Backspace`** — deletes last character (or deletes full selection after `Cmd+A`).
- **`Cmd + A`** — selects all text (blue highlight; typing or Backspace replaces it).
- **`Cmd + Backspace`** — clears the entire input.

Check `ui:has_focus()` in your event loop so hotkeys like `Space` (play/pause) or `Escape` (quit) don't trigger while the user is typing.

---

## Interaction Helpers

You can turn **any** `row` or `col` into a clickable card, list item, or icon button by attaching `:key(id)`:

```tox
ui:row(
    uitx:style()
        :key("card_0")
        :w(220.0)
        :h(68.0)
        :pad(10.0)
        :gap(12.0)
        :radius(12.0)
        :bg(drwtx:color_rgba(255, 255, 255, 0.06))
        :bg_hover(drwtx:color_rgba(255, 255, 255, 0.14))
        :align_center()
)
    ui:image(&cov, 48.0, 48.0, 8.0)
    ui:label_ellipsis("Liked Songs", 14.0, drwtx:color_white(), 140.0)
ui:end_el()

if ui:clicked("card_0") then
    st.active_playlist = 0
end
```

| Helper | Description |
|---|---|
| `ui:hovered(id)` | `true` while cursor is over the keyed widget/container. |
| `ui:clicked(id)` | `true` on the exact frame the keyed widget/container is clicked. |
| `ui:has_focus()` | `true` while any `text_input` has keyboard focus. |

---

## Reusable Components

Components are just plain Tox functions taking `mut ui Ui`:

```tox
pub fun stat_pill(mut ui Ui, dot_col Color, label string)
    ui:row(
        uitx:style()
            :w(136.0)
            :h(32.0)
            :pad_xy(12.0, 0.0)
            :gap(10.0)
            :radius(10.0)
            :bg(drwtx:color_rgba(0, 0, 0, 0.45))
            :border(1.0, drwtx:color_rgba(255, 255, 255, 0.14))
            :align_center()
            :justify_between()
    )
        ui:dot(7.0, dot_col)
        ui:label(label, 14.0, drwtx:color_white())
    ui:end_el()
end
```

Call it anywhere:

```tox
components:stat_pill(mut ui, drwtx:hex("#9E6B38"), "20 wood")
components:stat_pill(mut ui, drwtx:hex("#FFD638"), "10 gold")
```

---

## macOS Frosted Glass Style

To get the native macOS vibrancy look (like `spotify_demo`):

1. Add `:titlebar(TITLEBAR_SEAMLESS)` and `:blur(BLUR_HUD)` to `wintx:new()`.
2. Clear the Metal frame with `alpha = 0.0`: `r:begin(0.0, 0.0, 0.0, 0.0)`.
3. Use translucent fills (`drwtx:color_rgba(12, 16, 22, 0.36)`) and subtle hairline dividers (`1.0` wide/tall, `drwtx:color_rgba(255, 255, 255, 0.07)`).
4. Leave `28.0–30.0` top clearance inside the left sidebar so macOS traffic lights sit cleanly inside the glass.

---

## Performance Tips

Your UI function runs every frame (60–120 Hz on ProMotion displays). Keep it zero-allocation in the hot loop:

- **Pre-allocate static IDs & labels once in `AppState`** — don't write `"card_|i|"` or `vec:new<string>()` inside render loops. Build `pl_ids`, `tr_ids`, `num_strs`, `dur_strs`, and filter lists once during `create_state()`.
- **Cache dynamic formatted strings** — for example, only recompute `state:fmt_time(st.progress)` when `(st.progress as int64)` changes once per second.
- **Load images and procedural icons once at startup** — pass `&tex` into `ui:image(...)` every frame.
- **Use `ui:label_ellipsis(...)`** for variable-length titles — `uitx` caches truncated results automatically.
- **Cap your main loop (60 Hz + idle sleep)** — an uncapped `while win:is_open()` busy-loop will spin CPU/GPU at 100% and pull 30–50W. Sleep the remaining frame budget (`16ms` active, `50ms` idle when paused with no input) to stay around **1–3W**.

---