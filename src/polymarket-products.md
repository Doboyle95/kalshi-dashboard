---
title: Polymarket US · Products
---

<div class="page-hero" data-accent="polymarket">
  <div class="page-eyebrow">Polymarket US</div>
  <h1>What trades here</h1>
  <p class="page-lead">The mix of contract categories Polymarket US lists, day by day.</p>
</div>

```js
import {createRemoteDataAttachment} from "./components/remote-data.js";
import {bucketOf, BUCKETS, bucketColor, categoryMix, categoryBars, categoryTotals, sportsSplit, fmtCount, fmtPct} from "./components/venue-modules.js";
import {dateBrush, inDateRange} from "./components/date-brush.js";
const DataAttachment = createRemoteDataAttachment(d3);
display(DataAttachment.marker);
// No await: each file is its own promise, which Framework awaits in every cell that reads it.
const cats = DataAttachment("data/polymarket_categories_daily.csv").csv({typed: true});
const split = DataAttachment("data/polymarket_sports_split_daily.csv").csv({typed: true});
```

```js
const ACCENT = "var(--accent-polymarket)";
// bucketOf keys on the SHORT venue name, not the display name -- "Polymarket US" is what
// carries this venue's parlay-bucket exception in the shared taxonomy.
const rows = cats
  .filter(d => d.date && d.category != null && d.category !== "")
  .map(d => ({...d, category: bucketOf("Polymarket US", String(d.category).trim())}));
const present = BUCKETS.filter(b => rows.some(d => d.category === b && +d.contracts > 0));
const totals = categoryTotals(rows);
```

<h2 id="the-mix-day-by-day" tabindex="-1">Polymarket US: product mix, day by day</h2>

<div class="control-strip">

```js
const mixMeasure = view(Inputs.radio(["Share", "Contracts"], {label: "Measure", value: "Share"}));
```

</div>

```js
const mixRange = view(dateBrush({data: rows, valueAccessor: d => +d.contracts, color: ACCENT, width}));
```

```js
display(categoryMix({rows: rows.filter(inDateRange(mixRange)), width, measure: mixMeasure, categories: present, colorOf: bucketColor}));
```

<div class="instruction-line" style="border-left-color:var(--theme-foreground-muted)">Share answers what the venue is for; contracts answers how big it got. Same buckets as <a href="./categories-venues">Products across venues</a>.</div>

<h2 id="sports-and-everything-else" tabindex="-1">Polymarket US: sports vs everything else</h2>

```js
const splitRange = view(dateBrush({data: split, valueAccessor: d => +d.contracts_total || (+d.contracts_sports || 0) + (+d.contracts_nonsports || 0), color: ACCENT, width}));
```

```js
display(sportsSplit({rows: split.filter(inDateRange(splitRange)), width, color: ACCENT, measure: mixMeasure}));
```

```js
display(html`<div class="instruction-line" style="border-left-color:var(--theme-foreground-muted)">Sports is ${fmtPct(d3.sum(split, d => +d.contracts_sports || 0) / Math.max(1, d3.sum(split, d => +d.contracts_total || 0)))} of all contracts this venue has published. Parlays count as sports. Polymarket doesn't say which bets are inside a parlay, and those sold since October 15, 2026 may include other subjects.</div>`);
```

<h2 id="volume-by-category" tabindex="-1">Polymarket US: volume by category</h2>

```js
display(categoryBars({rows, width, categories: present, colorOf: bucketColor}));
```

<div class="instruction-line" style="border-left-color:var(--theme-foreground-muted)">All time, in contracts. Share is of this venue's whole volume, so the bars add to 100%.</div>

## Every bucket, all time

```js
display(Inputs.table(totals, {
  columns: ["category", "contracts", "share", "days", "firstSeen", "lastSeen"],
  header: {category: "Bucket", contracts: "Contracts", share: "Share", days: "Days traded", firstSeen: "First", lastSeen: "Last"},
  format: {contracts: d => fmtCount(d), share: d => fmtPct(d)},
  align: {contracts: "right", share: "right", days: "right"},
  width: {category: 190}, rows: 12
}));
```

<details class="surface-card compact-details">
  <summary>How the buckets are built</summary>
  <p>Categories are rolled into seven shared buckets so venues can be read side by side. The taxonomy is broad because the broadest venue sets the ceiling &mdash; Kalshi publishes one <em>Sports</em> value where others name the sport, and inventing a split for it would be fabrication.</p>
  <p><strong>&ldquo;Other&rdquo;</strong> is volume whose subject the ticker does not say, or that we have not classified yet. Parlays have their own bucket at every venue that lists them.</p>
</details>

<div class="instruction-line" style="border-left-color:var(--theme-foreground-muted)">See also: <a href="./polymarket">Polymarket US &middot; Activity</a> for volume and top markets, and <a href="./categories-venues">Products across venues</a> for the comparison.</div>
