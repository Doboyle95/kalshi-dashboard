---
title: Rothera · Outcomes
---

<div class="page-hero">
  <div class="page-eyebrow">Rothera</div>
  <h1>Do the prices come true?</h1>
  <p class="page-lead">Every Rothera trade since July 28, 2026 whose market has finished, compared with how that market turned out.</p>
</div>

```js
import {createRemoteDataAttachment} from "./components/remote-data.js";
import {normalizeCalibration, actualVsImplied, errorByPrice, calibrationVerdict, fmtCount} from "./components/calibration.js";
const DataAttachment = createRemoteDataAttachment(d3);
display(DataAttachment.marker);
const calib = await DataAttachment("data/rothera_calibration.csv").csv({typed: true});
```

```js
const ACCENT = "var(--accent-rothera)";
const GROUP_LABEL = {ALL: "All markets"};
const ORDER = ["ALL", "Football", "Basketball", "Baseball", "Hockey", "Tennis", "Crypto"];
const present = Array.from(new Set(calib.map(d => d.group)));
const groups = ORDER.filter(g => present.includes(g)).concat(present.filter(g => !ORDER.includes(g)));
const widths = Array.from(new Set(calib.map(d => +d.bin_width))).filter(Number.isFinite).sort((a, b) => a - b);
```

<div class="control-strip">

```js
const group = view(Inputs.select(groups, {label: "Category", value: groups[0], format: g => GROUP_LABEL[g] ?? g}));
```

```js
const bandWidth = view(Inputs.radio(widths, {label: "Band width", value: widths.includes(10) ? 10 : widths[0], format: w => `${w}¢`}));
```

</div>

```js
// x is the contract-weighted price actually paid, not the middle of the band.
const rows = normalizeCalibration(calib.filter(d => d.group === group && +d.bin_width === bandWidth), {
  bin: d => d.price_bin,
  width: d => d.bin_width,
  implied: d => (+d.n_contracts > 0 ? +d.sum_price_contracts / +d.n_contracts / 100 : null),
  actual: d => d.actual_win_rate_wt,
  se: d => d.se_clustered,
  contracts: d => d.n_contracts,
  trades: d => d.n_trades,
  events: d => d.n_events
});
const verdict = calibrationVerdict(rows, {eventNoun: "events"});
const totalEvents = +(calib.find(d => d.group === group && +d.bin_width === bandWidth)?.n_events_total ?? 0);
```

<h2 id="actual-vs-price-paid" tabindex="-1">Rothera: actual win rate vs price paid</h2>

<div class="instruction-line">The diagonal is a perfectly priced contract. Bars are &plusmn;2 standard errors, so a bar crossing the diagonal is not measurably mispriced.</div>

```js
if (rows.length) display(actualVsImplied({rows, color: ACCENT, width, eventNoun: "events"}));
```

```js
if (rows.length) display(html`<div class="instruction-line" style="border-left-color:var(--theme-foreground-muted)"><strong>${verdict.clearing} of ${verdict.measurable}</strong> bands are distinguishable from a fair price across ${totalEvents.toLocaleString()} events. A game counts as one event, and so does each day of crypto markets.</div>`);
```

<h2 id="calibration-error-by-price" tabindex="-1">Rothera: calibration error by price</h2>

<div class="instruction-line">Actual minus the price paid. <span style="color:var(--accent-positive);font-weight:600">Green</span> means the contract was underpriced, <span style="color:var(--accent-negative);font-weight:600">red</span> overpriced.</div>

```js
if (rows.length) display(errorByPrice({rows, width, eventNoun: "events"}));
```

```js
if (rows.length && verdict.meanPaid != null) display(html`<div class="instruction-line" style="border-left-color:var(--theme-foreground-muted)">Contracts were bought at a mean <strong>${(100 * verdict.meanPaid).toFixed(2)}&cent;</strong> and won <strong>${(100 * verdict.meanWon).toFixed(2)}%</strong> of contracts &mdash; a tilt of <strong>${verdict.tilt >= 0 ? "+" : "−"}${Math.abs(100 * verdict.tilt).toFixed(2)}&cent;</strong> on ${fmtCount(verdict.totalContracts)} contracts.</div>`);
```

<details class="surface-card compact-details">
  <summary>What is counted</summary>
  <p>Rothera does not say which side started a trade, so the price is what the buyer of the named contract paid. About 97% of contracts traded since July 28, 2026 have a yes or no result so far. Most of the rest are still open.</p>
  <p>Refunded and split markets are left out. So is about one set of hourly Bitcoin and Ether markets a day, because Rothera's files give no result for it.</p>
</details>

<div class="instruction-line" style="border-left-color:var(--theme-foreground-muted)">See also: <a href="./rothera">Rothera &middot; Activity</a> for volume and top markets, and <a href="./compare-accuracy">Accuracy &amp; outcomes</a> for the same measure at every exchange.</div>
