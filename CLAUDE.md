# @xeplr/ui-charts — map

React `<XeplrChart>` over Apache ECharts used directly: a semantic, CSS-like `ChartOptions` object (`type.js`) is
translated to an ECharts option, with conditional formatting from `@xeplr/rules`. Used by BI widgets. Not a theme source (themes come from `@xeplr/ui-utils` `resolveTheme` → `variant.chart`) and not
MVC-split: CommonJS, `React.createElement`, no JSX, no build, no design validator. Props/shape: see README → XeplrChart props, ChartOptions.

## Where things are
- `index.js` — CommonJS exports: `XeplrChart`, `chartOptionsToOption`, `Chart`, `buildOption`, `useECharts`, `echarts`.
- `type.js` — JSDoc typedefs for `ChartOptions` (Font, Margin, Style, Positioning, axes, legend, …): the contract.
- `lib/chart-options.js` — `chartOptionsToOption(co, {rootFontSize})` → `{ option, seriesLabel, chartType, warnings }`.
  Sections in order: title, axes (`axisToEcharts`), legend, tooltip, chartArea; then data + series: `co.data` → `dataset`,
  `axes.x.labels[0]` = category field, each `axes.y.labels` entry = a series; `resolveChartType` via `ALIAS` (area, donut,
  hbar, stackedBar, stackedHbar, stackedArea); `BINDING` (radar/treemap/heatmap) and `NON_CARTESIAN` change data binding;
  `seriesShapeOf` (mixed bar/line/scatter, `MIXABLE`), `applySeriesColour`, `applySeriesLine`, `applyMarks` (`co.marks[type]`),
  `bandSeries`/`withBandSpans` (`co.bands`), `VALUE_HEADROOM`, `isZeroBased`; palette; finally `applyRules(co, option, ctx)`.
  CSS helpers: `parseSize`, `fontToTextStyle`, `styleToEcharts`, `resolvePosition`, `edgesFrom`, `applyOpacity`.
- `lib/rules.js` — `applyRules()`: conditional formatting per target `mark` (itemStyle callbacks), `dataLabel` and
  `axisX`/`axisY` (formatter + `rich`); `MARK_KEYS`, `TEXT_KEYS`, `richSafe`, `DEFAULT_PALETTE`; conditions via `@xeplr/rules` `matches`, `formatNumber`.
- `lib/XeplrChart.js` — component: memo `chartOptionsToOption`, warnings → `onWarnings` or `console.warn`, `useECharts`, `containerStyle`.
- `lib/use-echarts.js` — `useECharts(option, {theme, renderer, optimize, onEvents, notMerge})` → `{containerRef, getInstance}`:
  init once, `setOption` on change (after `optimize`), ResizeObserver, dispose.
- `lib/register.js` — configured `echarts/core` with Bar/Line/Pie/Scatter/Funnel/Radar/Treemap/Heatmap + components + both renderers.
- `lib/container-style.js` — `containerStyle(props)`: width/height/top/left from props or `chartOptions` (default 100% × 320).
- `lib/build-option.js` + `lib/deep-merge.js` — lower-level `buildOption(spec)` for the ECharts-mirror `spec` used by `lib/Chart.js` (`<Chart spec>`).
- `demo.html` — does not run (README → Tests says it loads a removed `lib/theme.js`).

## Flow
`<XeplrChart chartOptions>` → `useMemo(chartOptionsToOption)` → title/axes/legend/tooltip/area → dataset + series by
`resolveChartType` → marks/colours/bands → `applyRules` (callbacks/formatters) → `{option, warnings}` → warnings surfaced →
`useECharts` → `optimize?(option)` → `chart.setOption(option, {notMerge: true, lazyUpdate: true})`.

## To change X, edit Y
- A new `ChartOptions` property → `type.js` (typedef) + `lib/chart-options.js` (map it, or `ctx.warn` it) + README → ChartOptions.
- A new chart-type alias → `chart-options.js` → `ALIAS`; a type with its own data shape → `BINDING`/`NON_CARTESIAN` and the series block.
- A new ECharts series type or component at runtime → `lib/register.js` (`echarts.use`) — otherwise it draws an empty box.
- Axis appearance / value axis defaults → `axisToEcharts()`, `VALUE_HEADROOM`, `isZeroBased()`.
- Per-series colour or line style → `applySeriesColour()`, `applySeriesLine()`; mixed series → `seriesShapeOf()`.
- Shaded bands → `bandSeries()`, `withBandSpans()`.
- Conditional formatting targets/keys → `lib/rules.js` (`TARGETS`, `MARK_KEYS`, `TEXT_KEYS`, `applyMarkRules`, `applyLabelRules`,
  `applyAxisRules`); the condition language itself lives in `@xeplr/rules`, not here.
- CSS unit parsing → `parseSize()`; container size → `lib/container-style.js`.
- Lifecycle (resize, events, merge) → `lib/use-echarts.js`.

## Rules and traps
- `chartOptionsToOption` is pure (no echarts/react import); keep it so — tests run it in plain node.
- Never silently drop a property: unmappable ones go to `warnings`.
- Data-label styling must go through `label.formatter` + `rich`; `label: { color: fn }` writes the function's source into SVG.
- No `visualMap` for rules (can't test strings, paints unmatched black, one replaces another) — use itemStyle callbacks.
- `theme`, `renderer` and `onEvents` are fixed at init; change them by remounting (React `key`).
- `notMerge` defaults to true (structural replace); pass `false` to animate/merge.
- CommonJS + `var` + no JSX throughout; consumers' bundlers must handle CJS.
- The header comment in `chart-options.js` calls it "styling only" — it also builds dataset/series/bands now.

## Test
- `npm test` = `node --test test/*.test.js`; needs `npm install` (`@xeplr/rules`). No echarts, React or DOM used.
- `test/chart-options.test.js` (types, aliases, bindings, axis defaults, rules, warnings), `test/build-option.test.js`,
  `test/container-style.test.js`. Rendering is only checked inside an app.
