# Line-by-Line Guide & Learning Roadmap for `streamlit_app/app.py`

> Target file: [app.py](file:///c:/Users/moina/Videos/e-commerce-real-time-data-analytics-new_final-main/streamlit_app/app.py) (`1,257` lines total)

---

## High-Level Architecture (How the File Works)

Streamlit normally re-runs your Python script top-to-bottom on every interaction. To show **live 1-second streaming data** without blocking the UI or reconnecting WebSockets every second, `app.py` splits the work into two layers:

```text
[Background Daemon Thread]                  [Streamlit UI Thread (every 1s)]
LiveStreamClient._run_loop()                @st.fragment(run_every=1.0)
  ├─ Connects via ws_connect()                └─ render_dashboard_body()
  ├─ Parses JSON frames                            ├─ client.get_state() (with Lock)
  └─ Updates deques under threading.Lock           └─ Draws KPIs, Charts, Grids, Ticker
```

---

## Part 1: Line-by-Line Explanation (Lines 1–1257)

### 1. Module Docstring, Imports & Constants (`L1–L25`)
- **`L1–L5`**: Module docstring explaining that this Streamlit UI talks to the exact same FastAPI endpoints (`/ws/analytics` and `/api/v1/metrics`) as the HTML/JS dashboard.
- **`L7–L15`** (Standard library imports):
  - `deque` (`L7`): Double-ended queue with automatic `maxlen` eviction (used for chart history, ticker items, and deduplication IDs).
  - `datetime` (`L8`): Parses ISO-8601 timestamps into local time.
  - `html` (`L9`): Escapes untrusted strings (`html.escape(...)`) before injecting into `unsafe_allow_html=True` to prevent XSS.
  - `json` (`L10`): Decodes incoming WebSocket text frames into Python dicts.
  - `math` (`L11`): `pi`, `cos`, `sin`, `radians` for SVG donut, pie, and arc geometry.
  - `threading` (`L12`): Runs the WebSocket listener in a background thread (`Thread`) protected by a `Lock` and `Event`.
  - `time` (`L13`): `time.monotonic()` for chart throttling and `time.sleep(2.0)` for reconnect backoff.
  - `typing` (`L14`): Type hints (`Any`, `Dict`, `List`, `Optional`).
  - `urlparse` (`L15`): Safely converts `http://...` URLs into `ws://...` or `wss://...`.
- **`L17–L19`** (Third-party imports):
  - `httpx` (`L17`): Synchronous HTTP client used for REST fallback (`/api/v1/metrics`).
  - `streamlit as st` (`L18`): Core UI framework.
  - `connect as ws_connect` (`L19`): Synchronous WebSocket client from `websockets.sync.client` (runs inside our background thread).
- **`L22–L25`** (Global constants):
  - `MAX_CHART_POINTS = 30` (`L22`): Keep the last 30 points in Velocity & Revenue line/area charts.
  - `MAX_TICKER_ITEMS = 25` (`L23`): Keep the latest 25 purchase/return cards in the Live Purchase Stream.
  - `MAX_SEEN_IDS = 200` (`L24`): Track the last 200 `event_id`s so duplicate ticker items are never inserted twice.
  - `DEFAULT_BACKEND_URL = "http://127.0.0.1:8000"` (`L25`): Default FastAPI server address shown in the sidebar input.

---

### 2. Number Formatting Helpers (`L28–L74`)
- **`format_inr(value)` (`L28–L46`)**:
  - `L30–L33`: Coerces `None` safely via `float(value or 0.0)`, extracts `"-"` if negative (`L31`), takes `abs(num)` (`L32`), and splits `"123456.78"` into `whole="123456"` and `frac="78"` (`L33`).
  - `L34–L35`: If `len(whole) <= 3`, no comma needed.
  - `L36–L45`: Splits off `last_three` (`"456"`), then loops over `rest` slicing 2 digits at a time from the right (`while len(rest) > 2`), building Indian grouping (`1,23,456`).
  - `L46`: Returns `f"{sign}₹{grouped}.{frac}"`.
- **`format_indian_int(value)` (`L49–L64`)**:
  - Same Indian comma grouping logic (`2-2-3`), but for whole integers (`int(value or 0)`) with no decimal part.
- **`format_compact_int(value)` (`L67–L74`)**:
  - `L70–L71`: Formats `>= 1,000,000` as `"1.2M"` (stripping trailing `.0`).
  - `L72–L73`: Formats `>= 10,000` as `"12.5K"`.
  - `L74`: Below `10,000`, falls back to `format_indian_int(num)` (so `896` or `1,733` displays verbatim).

---

### 3. SVG Chart Builders (`L77–L282`)

#### `_distribute_callout_ys(ys, min_gap, y_min, y_max)` (`L77–L94`)
Prevents label collisions on the left/right sides of the Category Share donut:
- `L79–L80`: Early return if list is empty.
- `L81`: Clamps every initial `y` into `[y_min, y_max]`.
- `L82–L84`: Top-to-bottom pass: if label `i` is closer than `min_gap` to label `i-1`, pushes `i` down.
- `L85–L89`: If the bottom label got pushed past `y_max`, clamps it to `y_max` and walks backwards (`len-2` down to `0`) pulling earlier labels up to preserve `min_gap`.
- `L90–L93`: If even the top label got pushed above `y_min`, falls back to evenly spacing all labels across `[y_min, y_max]`.

#### `build_category_share_svg(cat_counts, t, theme_name)` (`L97–L222`)
Draws the segmented Category Share donut with inner radial ticks, center total, and callouts:
- `L99–L106`: Filters positive counts and sorts descending; returns `""` if `total <= 0`.
- `L108–L117`: Color palette, SVG center `(220, 114)`, donut radii (`r_in=51`, `r_out=73`), decorative outer ring (`80`), inner tick ring (`43`), callout anchor (`62`), elbow (`90`), and theme-aware line/tick colors.
- `L119–L125`: Starts `<svg viewBox="0 0 440 228">`, draws the outer thin border circle (`L122`) and inner radial tick circle using `stroke-dasharray="1.3 4.0"` (`L123–L124`).
- `L127–L131`: Reserves a `2.4°` gap per slice (if `> 1` category) so segments have crisp separations, starting at `-90°` (12 o'clock).
- `L133–L140`: Computes each slice's percentage, angular `sweep_deg` (clamped to `>= 1.5°` so tiny categories remain visible), `start_deg`, `end_deg`, and midpoint `mid_deg`.
- `L142–L148`: Single-category edge case (`len(items) == 1`): SVG arcs cannot draw `360°` when start equals end, so it renders a full `<circle>` with `stroke-width="22"` and hover `<title>`.
- `L149–L170`: Multi-category arc math: converts `start_deg`/`end_deg` to radians (`L150–L151`), computes the 4 corners (`os`, `oe`, `ie`, `is` on outer & inner circles, `L152–L159`), sets `large_arc` (`1` if `> 180°`, `L160`), builds SVG path `M ... A ... L ... A ... Z` (`L161–L166`), and appends `<path>` with `<title>` tooltip (`L167–L170`).
- `L172–L187`: Calculates each slice's midpoint anchor `(ax, ay)` and outward elbow `(ex, ey)` and marks whether it sits on the right (`cos(m_rad) >= 0`) or left side.
- `L189–L193`: Splits callouts into right-side and left-side lists, sorts each top-to-bottom by `ey`, and spreads their `y` coordinates via `_distribute_callout_ys`.
- `L195–L212`: Loops over both sides and draws the `<polyline>` leader line, `<circle>` anchor dot, category `<text>`, and percentage `<text>`.
- `L214–L222`: Draws the center `Total` count + `"Total"` label, closes `</svg>`, and returns the joined SVG string.

#### `build_event_distribution_horizontal_bar_svg(views, carts, purchases, returns, t)` (`L225–L282`)
Draws the 4-bar horizontal chart for Event Distribution:
- `L229–L237`: Defines the 4 `(label, count, color)` tuples (`Product Views`, `Added to Cart`, `Purchases`, `Returns`) and exits with `""` if `total <= 0`.
- `L239–L243`: Computes `max_count` (bars scale relative to the largest event type) and sets geometry constants (`bar_x=102`, `max_bar_w=242`, `bar_h=22`, `row_ys=[34, 82, 130, 178]`).
- `L245–L256`: Opens `<svg viewBox="0 0 440 228">` and draws 5 subtle vertical gridlines (`0%, 25%, 50%, 75%, 100%`).
- `L258–L279`: For each event row, computes `pct` and `fill_w` (minimum `4px` if `count > 0`), formats `count (pct%)`, and renders a `<g>` group containing `<title>` tooltip, right-aligned label, full-width background track `<rect>`, colored data bar `<rect>`, and left-aligned value text.
- `L281–L282`: Closes `</svg>` and returns the SVG string.

---

### 4. Time & URL Helpers (`L285–L301`)
- **`format_local_time(timestamp_str)` (`L285–L293`)**: Normalizes trailing `"Z"` to `"+00:00"`, parses ISO-8601 datetime, converts `.astimezone()` to local OS timezone, and formats `"11:26:09 AM"` (falling back to `"--:--:--"` on invalid/missing strings).
- **`to_ws_url(http_url)` (`L296–L301`)**: Uses `urlparse` to map `https://` → `wss://` or `http://` → `ws://`, appending `/ws/analytics`.

---

### 5. Real-Time WebSocket Client (`L304–L402`)
- **`LiveStreamClient` (`L304–L396`)**:
  - `__init__` (`L307–L323`): Stores URLs (`L308–L309`), creates `threading.Lock()` (`L310`) and `threading.Event()` (`L311`), initializes status, `latest_snapshot`, `eps_history`, `revenue_history`, `ticker_items`, deduplication `deque`/`set` (`L313–L320`), and starts a daemon thread running `self._run_loop` (`L322–L323`).
  - `_ingest_payload(data)` (`L325–L351`):
    - `L326–L327`: Ignores non-dicts and `"pong"` heartbeat frames.
    - `L329–L336`: Under `self._lock`, saves `latest_snapshot`, and appends to `eps_history`/`revenue_history` if the message is a `periodic_refresh` or at least `0.9s` has elapsed since the last chart tick (prevents instant purchase bursts from squishing the time axis).
    - `L338–L351`: Iterates `reversed(recent)` (oldest-to-newest) so newer items end up at index `0` via `appendleft(item)` (`L351`), deduplicating by `event_id` using a bounded `MAX_SEEN_IDS` window (`L345–L350`).
  - `_run_loop()` (`L353–L372`): Infinite loop until `_stop_event` is set; connects via `ws_connect(..., open_timeout=3.0)`, sets `"LIVE STREAM"`, receives frames with `timeout=2.0` (so `TimeoutError` lets the loop check `_stop_event`), and on disconnect sets `"DISCONNECTED"` and waits `2.0s` before reconnecting.
  - `fetch_rest_fallback()` (`L374–L383`): Synchronous `httpx.get` to `/api/v1/metrics` used on initial load or when WebSocket is disconnected.
  - `get_state()` (`L385–L393`): Thread-safe snapshot returning copies (`list(...)`) of all mutable deques under `self._lock` so UI rendering never hits race conditions.
  - `stop()` (`L395–L396`): Signals `_stop_event` to stop the background thread.
- **`@st.cache_resource get_stream_client(backend_url)` (`L399–L402`)**: Ensures Streamlit creates **one persistent `LiveStreamClient` per backend URL** across all re-runs instead of spawning a new thread every second.

---

### 6. Themes & Custom CSS (`L405–L825`)
- **`THEMES` (`L405–L460`)**: Dictionary holding `"Dark"` (`L406–L432`) and `"Light"` (`L433–L459`) color palettes (radial gradients, backgrounds, text colors, border opacity, emerald `#10b981` / `#059669`, rose `#f43f5e` / `#e11d48`, and return card colors).
- **`inject_custom_css(theme_name)` (`L463–L825`)**:
  - `L468`: Imports `Google Sans Flex` from Google Fonts.
  - `L469–L477`: Applies `'Google Sans Flex'` globally while explicitly excluding `:not([data-testid="stIconMaterial"]):not(.material-symbols-rounded)` so Streamlit's own Material UI icons don't break.
  - `L478–L504`: Styles Streamlit header, sidebar, `.stApp` background, `.block-container` max-width (`1560px`), and tight `0.65rem` column/block gaps.
  - `L505–L588`: Header bar (`.ps-header`, `.ps-icon`, `.ps-title`), engine badge, and connection status pill (`.ps-pill.live`, `.connecting`, `.off`) with tight `2px` corners.
  - `L589–L630`: Uniform `118px`-tall `.ps-kpi-card` styles and flex layout for the Purchase-to-View pie row (`.ps-kpi-donut-row`).
  - `L631–L667`: Panel boxes (`.ps-panel`), equal-height 2-column CSS Grid (`.ps-grid-2` with `align-items: stretch`), and fixed-height (`734px`) scrollable ticker container (`.ps-ticker-scroll`).
  - `L668–L729`: Purchase ticker cards (`.ps-ticker-item`), red return overrides (`.ps-ticker-item.return`, `.ps-ticker-price.return`, `.ps-return-badge`), and device traffic badges (`.ps-device-row`).
  - `L730–L821`: Stretched flex lists for **Revenue By Product Category** (`.ps-cat-grid`, `.ps-cat-card`) and **Top Selling Products** (`.ps-top-list`, `.ps-top-item`, `.ps-top-rank`).

---

### 7. Main Dashboard Renderer (`L828–L1221`)
- **Fetch State & Header (`L828–L865`)**:
  - `L830–L837`: Reads `client.get_state()`; if no snapshot yet or not live, calls `fetch_rest_fallback()`.
  - `L839–L865`: Maps connection status to pill class/emoji and renders the top header HTML.
- **Extract Snapshot Metrics (`L867–L876`)**: Safely extracts `total_revenue_lifetime`, `rolling_revenue_60s`, `events_per_second`, `total_events_lifetime`, `conversion_rate_percent`, `views_count`, `cart_additions_count`, `purchases_count`, `returns_count`.
- **4 KPI Cards (`L879–L940`)**:
  - `c1` (`L880–L890`): Gross Revenue (GMV) + 60s rolling subtitle.
  - `c2` (`L891–L901`): Live Velocity (EPS).
  - `c3` (`L902–L912`): Total Processed Events.
  - `c4` (`L913–L940`): Purchase-to-View Ratio rendered as a filled SVG pie chart (`r=40` background circle + `r=20, stroke-width=40` dashed wedge rotated `-90°`) with `{conv_rate:.2f}%` centered using `paint-order: stroke` halo text.
- **2-Column Body Split (`L945`)**: `st.columns([1.85, 1.0])` creates the wide left analytics area and narrower right live stream column.
- **Left Column (`L947–L1167`)**:
  - **Top Row (`L949–L1064`)**: Two side-by-side `st.vega_lite_chart` area charts inside `vel_col` (EPS, indigo `#6366f1`) and `rev_col` (60s Rolling Revenue, emerald, `rev_domain_min` supporting negative return dips).
  - **Middle Row (`L1066–L1096`)**: Renders `Event Distribution` (horizontal bar SVG) and `Category Share` (donut callout SVG) together inside one `.ps-grid-2` CSS Grid so both cards stay exact same height.
  - **Bottom Row (`L1098–L1167`)**: Renders `Revenue By Product Category` (sorted descending by revenue, showing event count & percentage share) and `Top Selling Products` (`#1`–`#5` ranked by net revenue) inside a second `.ps-grid-2` CSS Grid.
- **Right Column (`L1169–L1221`)**:
  - `L1170–L1174`: Calculates Desktop / Mobile / Tablet percentages.
  - `L1176–L1205`: Iterates `state["ticker_items"]`, detects returns (`event_type == "return" or raw_amount < 0`), escapes all strings with `html.escape`, applies `.return` classes and `RETURN` badge, and builds `.ps-ticker-scroll` (or a `734px` waiting placeholder).
  - `L1207–L1221`: Renders the **Live Purchase Stream** panel with the ticker list and bottom device badges.

---

### 8. Entry Point & Live Fragment (`L1224–L1257`)
- **`main()` (`L1224–L1254`)**:
  - `L1225–L1229`: `st.set_page_config(...)` sets tab title, icon, and wide layout (must be the first Streamlit command).
  - `L1231–L1239`: Builds the sidebar controls (`Theme Mode`, `FastAPI Backend URL`, `Live Auto-Refresh (1s)` toggle).
  - `L1241–L1242`: Injects theme CSS and retrieves the cached `LiveStreamClient`.
  - `L1244–L1249`: When `live_enabled` is `True`, defines `@st.fragment(run_every=1.0)` so **only `live_fragment()`** refreshes every 1 second instead of reloading the sidebar and page config.
  - `L1250–L1253`: When auto-refresh is off, renders once and shows a manual `"Refresh Snapshot Now"` button.
- **`L1256–L1257`**: Standard `if __name__ == "__main__": main()` entry guard.

---

## Part 2: How to Learn Every Piece (6-Stage Roadmap)

| Stage | Focus Area | Lines in `app.py` | What to Practice |
| :--- | :--- | :--- | :--- |
| **1. Python Fundamentals** | `deque`, slicing, `f-strings`, `urlparse`, `html.escape` | `L7–L74`, `L285–L301` | Write a small standalone script testing `deque(maxlen=5)` and Indian comma formatting on negative numbers (`-123456.78`). |
| **2. Concurrency & WebSockets** | `threading.Thread`, `threading.Lock`, `Event`, `websockets.sync` | `L304–L396` | Build a 20-line Python script that connects to `ws://127.0.0.1:8000/ws/analytics` in a daemon thread and prints `eps` every second safely with a `Lock`. |
| **3. Streamlit Lifecycle** | `set_page_config`, `@st.cache_resource`, `@st.fragment(run_every=...)` | `L399–L402`, `L1224–L1254` | Experiment by printing `time.time()` inside `main()` vs inside `live_fragment()` to see why `@st.cache_resource` and `@st.fragment` prevent re-creating threads. |
| **4. CSS Grid, Flexbox & Theme Dicts** | Theme dictionaries, CSS variables, `grid-template-columns`, `align-items: stretch` | `L405–L825` | Change `"Dark"` colors in `THEMES`, toggle `border-radius`, and test how `.ps-grid-2` keeps two sibling cards identical in height. |
| **5. Vega-Lite Declarative Charts** | JSON chart specs (`data`, `mark`, `encoding`, `scale`, `tooltip`) | `L962–L1064` | Modify `st.vega_lite_chart` to switch `"type": "area"` to `"type": "line"` or add a moving-average rule line. |
| **6. Custom SVG Math** | Polar coordinates (`cos`/`sin`), SVG `<path>` arcs (`M`, `A`, `L`, `Z`), `stroke-dasharray` | `L77–L282`, `L913–L938` | Sketch a circle on paper (`0°` = right, `-90°` = top) and trace how `cx + r * cos(rad)` places each arc endpoint and callout dot. |

### Recommended Learning Order (Don't try to memorize all 1,257 lines at once!)
1. **First pass (15 min):** Read only `main()` (`L1224–L1257`) → `LiveStreamClient` (`L304–L402`) → `render_dashboard_body` (`L828–L945`). Ignore CSS and SVG math on pass 1 so you master the data flow first.
2. **Second pass (20 min):** Read `THEMES` and `inject_custom_css` (`L405–L825`) alongside the live dashboard open in Chrome DevTools (`Inspect Element`) to see each `.ps-*` class visually.
3. **Third pass (20 min):** Read the two SVG helpers (`L77–L282`) and the Vega-Lite specs (`L962–L1064`), tweaking one chart at a time while Streamlit auto-reloads.
