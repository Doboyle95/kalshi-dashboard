---
title: OG/Crypto.com · Economics
---

<div class="page-hero" data-accent="nadex">
  <div class="page-eyebrow">OG/Crypto.com</div>
  <h1>What it charges</h1>
  <p class="page-lead">What one side pays to trade on OG/Crypto.com, and what that works out to per dollar of contract.</p>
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
const ACCENT = "var(--accent-nadex)";
const VENUE = "OG/Crypto.com";
// feeRows applies the Crypto.com/Nadex redenomination restatement; on every other
// venue contractDollars is 1 and this is a straight fees/contracts ratio.
const rows = feeRows(competitorDaily.filter(d => d.platform === "Crypto.com/Nadex"), VENUE);
const shape = rows.length ? rateShape(rows) : null;
const totalFees = d3.sum(rows, d => d.fees);
const totalContracts = d3.sum(rows, d => d.contracts);
```

```js
if (!rows.length) display(html`<div class="instruction-line" style="border-left-color:var(--accent-warning)"><strong>No fee data is published for this venue.</strong></div>`);
```

<h2 id="fees-per-day" tabindex="-1">OG/Crypto.com: fees per day</h2>

```js
const feesDayRange = view(dateBrush({data: rows, valueAccessor: d => d.fees, color: ACCENT, width}));
```

```js
if (rows.length) display(feesDaily({rows: rows.filter(inDateRange(feesDayRange)), width, color: ACCENT}));
```

```js
if (rows.length) display(html`<div class="instruction-line" style="border-left-color:var(--theme-foreground-muted)">${fmtUSD(totalFees)} across ${fmtCount(totalContracts)} contracts, on ${rows.length.toLocaleString()} days with a fee estimate.</div>`);
```

<h2 id="cumulative" tabindex="-1">OG/Crypto.com: cumulative fees to date</h2>

```js
const feesCumRange = view(dateBrush({data: rows, valueAccessor: d => d.fees, color: ACCENT, width}));
```

```js
if (rows.length) display(feesDaily({rows: rows.filter(inDateRange(feesCumRange)), width, color: ACCENT, cumulative: true}));
```

<h2 id="effective-rate" tabindex="-1">OG/Crypto.com: effective fee rate per $1 traded</h2>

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
  <p><strong>Until June 29, 2026, a flat fee.</strong> Each contract is charged the exchange's posted fee: $1 on a $100 contract, 10&cent; on $10, 2&cent; on $1.</p>
  <p><strong>From June 30, 2026, a fee that depends on price.</strong> <a href="https://help.crypto.com/en/articles/11373970-prediction-trading">Crypto.com</a> and <a href="https://help.og.com/en/articles/12958828-fees-limits">OG</a> charge takers <code>0.07 &times; P &times; (1 &minus; P)</code> per contract, so 1.75&cent; at 50&cent; and much less on long shots. The daily bulletin has volumes but no trade prices, so the average fee comes from the exchange's trade records and is applied to the bulletin's volume. For singles that average is measured every day, except between October 27 and December 30, 2026, when it was measured about once a week and the days between are filled in from the ones either side.</p>
  <p><strong>It could be higher.</strong> The exchange's <a href="https://www.cftc.gov/IndustryOversight/IndustryFilings/TradingOrganizationRules/70885">filed schedule</a> also allows a flat 2&cent; for some customers, depending on how they connect, and the records don't show who paid it.</p>
  <p><strong>Why a fee rate moves at all.</strong> Most of these venues charge a parabola in price &mdash; roughly <code>&Theta; &times; contracts &times; p &times; (1&minus;p)</code> &mdash; which peaks at 50&cent; and falls to nearly nothing in the tails. So an effective rate tracks <em>where on the probability axis the venue traded</em>, not a change in its published schedule.</p>
  <p><strong>Restated per $1 of contract.</strong> OG/Crypto.com redenominated twice ($100 → $10 → $1) and the source counts one of each as a single contract, so the raw ratio would draw the first 141 days at 100¢ against Kalshi's 0.84¢ — a 119× cost gap that never existed, since $1.00 on a $100 contract is the same ~1%.</p>
</details>

<div class="instruction-line" style="border-left-color:var(--theme-foreground-muted)">See also: <a href="./nadex">OG/Crypto.com &middot; Activity</a>, and <a href="./compare-fees">Fees across venues</a> for the comparison.</div>
