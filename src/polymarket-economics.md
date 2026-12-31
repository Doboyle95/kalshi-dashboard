---
title: Polymarket US · Economics
---

<div class="page-hero" data-accent="polymarket">
  <div class="page-eyebrow">Polymarket US</div>
  <h1>What it charges</h1>
  <p class="page-lead">What takers pay on Polymarket US, and what that works out to per dollar of contract.</p>
</div>

```js
import {createRemoteDataAttachment} from "./components/remote-data.js";
import {feeRows, feesDaily, realizedRate, rateShape, fmtCount, fmtUSD} from "./components/venue-modules.js";
import {dateBrush, inDateRange} from "./components/date-brush.js";
const DataAttachment = createRemoteDataAttachment(d3);
display(DataAttachment.marker);
const competitorDaily = await DataAttachment("data/competitor_daily.csv").csv({typed: true});
```

```js
const ACCENT = "var(--accent-polymarket)";
const VENUE = "Polymarket US";
// feeRows applies the Crypto.com/Nadex redenomination restatement; on every other
// venue contractDollars is 1 and this is a straight fees/contracts ratio.
const rows = feeRows(competitorDaily.filter(d => d.platform === "Polymarket_US"), VENUE);
const shape = rows.length ? rateShape(rows) : null;
const totalFees = d3.sum(rows, d => d.fees);
const totalContracts = d3.sum(rows, d => d.contracts);
```

```js
if (!rows.length) display(html`<div class="instruction-line" style="border-left-color:var(--accent-warning)"><strong>No fee data is published for this venue.</strong></div>`);
```

<h2 id="fees-per-day" tabindex="-1">Polymarket US: fees per day</h2>

```js
const feesDayRange = view(dateBrush({data: rows, valueAccessor: d => d.fees, color: ACCENT, width}));
```

```js
if (rows.length) display(feesDaily({rows: rows.filter(inDateRange(feesDayRange)), width, color: ACCENT}));
```

```js
if (rows.length) display(html`<div class="instruction-line" style="border-left-color:var(--theme-foreground-muted)">${fmtUSD(totalFees)} across ${fmtCount(totalContracts)} contracts, on ${rows.length.toLocaleString()} days with a fee estimate, at the 0.0695 rate from September 17.</div>`);
```

```js
const rangeRows = competitorDaily
  .filter(d => d.platform === "Polymarket_US" && d.fees_low != null && d.fees_low !== "" && +d.fees_high > 0)
  .map(d => ({date: d.date, low: +d.fees_low, fees: +d.fees, high: +d.fees_high}))
  .sort((a, b) => a.date - b.date);
```

<h2 id="fee-range" tabindex="-1">Polymarket US: how much daily fees could be, from November 6</h2>

```js
if (rangeRows.length) display(Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width, height: 300, marginLeft: 72, marginBottom: 34,
  x: {label: null, type: "utc"},
  y: {label: "Fees ($)", grid: true, tickFormat: d => fmtUSD(d)},
  marks: [
    Plot.ruleY([0]),
    Plot.areaY(rangeRows, {x: "date", y1: "low", y2: "high", fill: ACCENT, fillOpacity: 0.22, curve: "monotone-x"}),
    Plot.lineY(rangeRows, {x: "date", y: "fees", stroke: ACCENT, strokeWidth: 2, curve: "monotone-x"}),
    Plot.tip(rangeRows, Plot.pointerX({x: "date", y: "fees",
      title: d => `${d.date.toLocaleDateString("en-US", {month: "short", day: "numeric", timeZone: "UTC"})}\nLowest: ${fmtUSD(d.low)}\nAt 0.0695: ${fmtUSD(d.fees)}\nHighest: ${fmtUSD(d.high)}`}))
  ]
}));
```

```js
if (rangeRows.length) display(html`<div class="instruction-line" style="border-left-color:var(--theme-foreground-muted)">Between ${fmtUSD(d3.sum(rangeRows, d => d.low))} and ${fmtUSD(d3.sum(rangeRows, d => d.high))} in total. Since November 6 the rate has depended on who is trading, and trade records don't name anyone. The top of the band has everyone paying the small-trader app rate; the bottom has everyone trading through the API, which gave back 70% of fees from November 21 to December 31. The line is the 0.0695 rate used everywhere else on this site.</div>`);
```

<h2 id="cumulative" tabindex="-1">Polymarket US: cumulative fees to date</h2>

```js
const feesCumRange = view(dateBrush({data: rows, valueAccessor: d => d.fees, color: ACCENT, width}));
```

```js
if (rows.length) display(feesDaily({rows: rows.filter(inDateRange(feesCumRange)), width, color: ACCENT, cumulative: true}));
```

<h2 id="effective-rate" tabindex="-1">Polymarket US: effective fee rate per $1 traded</h2>

```js
const rateRange = view(dateBrush({data: rows, valueAccessor: d => d.centsPerContract, color: ACCENT, width}));
```

```js
if (rows.length) display(realizedRate({rows: rows.filter(inDateRange(rateRange)), width, color: ACCENT}));
```

```js
// The SHAPE of this line is the finding, and it is read from the data rather than
// written in: a venue charging a posted flat fee draws a flat line, and saying so
// is more useful than a caption implying a trend was discovered. rateShape judges
// on 0.05c clusters, not distinct values -- see its comment for why.
if (shape) display(html`<div class="instruction-line" style="border-left-color:var(--theme-foreground-muted)">${
  shape.flat
    ? html`A posted flat fee, not a market outcome: <strong>${shape.levels[0].toFixed(2)}¢</strong> per $1 of contract on every day published.`
    : shape.posted
      ? html`A posted rate the venue changed, not a market outcome — it has only ever sat at ${shape.levels.map(v => `${v.toFixed(2)}¢`).join(" and ")} per $1 of contract.`
      : html`The rate moves with where on the probability axis the venue traded, from <strong>${shape.lo.toFixed(3)}¢</strong> to <strong>${shape.hi.toFixed(3)}¢</strong> per $1 of contract.`
}</div>`);
```

<details class="surface-card compact-details">
  <summary>How this is measured</summary>
  <p><strong>Estimated fees divided by reported contracts.</strong> Polymarket US publishes trades but not fees, so each trade is charged at the published rate for its day. Its volume rebates to large takers, 3% to 30%, are not taken off.</p>
  <p><strong>Why a fee rate moves at all.</strong> Most of these venues charge a parabola in price &mdash; roughly <code>&Theta; &times; contracts &times; p &times; (1&minus;p)</code> &mdash; which peaks at 50&cent; and falls to nearly nothing in the tails. So an effective rate tracks <em>where on the probability axis the venue traded</em>, not a change in its published schedule. Polymarket's schedule did change, on 17 September 2026 (the coefficient) and 25 September 2026 (a surcharge on parlays). The parlay surcharge rose again on 11 November; it had already gone up by 9 November, on a day Polymarket US hasn't published, so parlay fees just before that are a little low.</p>
</details>

<div class="instruction-line" style="border-left-color:var(--theme-foreground-muted)">See also: <a href="./polymarket">Polymarket US &middot; Activity</a>, and <a href="./compare-fees">Fees across venues</a> for the comparison.</div>
