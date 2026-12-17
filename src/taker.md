---
title: Taker-Side Volume
---

<div class="page-hero">
  <div class="page-eyebrow">Kalshi</div>
  <h1>Taker-Side Volume</h1>
  <p class="page-lead">The closest thing Kalshi has to sportsbook handle — the dollars staked by the bettor who takes the price on each trade rather than waiting for it.</p>
</div>

```js
const fmtUSD  = n => { const a = Math.abs(n ?? 0), s = n < 0 ? "-$" : "$"; return a > 0 && a < 0.5 ? (n < 0 ? "-" : "") + "<$1" : s + (a >= 1e9 ? (a/1e9).toFixed(2)+"B" : a >= 1e6 ? (a/1e6).toFixed(1)+"M" : a >= 1e3 ? (a/1e3).toFixed(0)+"k" : a.toFixed(0)); };
const fmtDate = d => d?.toLocaleDateString("en-US", {month: "short", day: "numeric", year: "numeric", timeZone: "UTC"}) ?? "";
const fmtCount = n => { const a = Math.abs(n ?? 0), s = n < 0 ? "-" : ""; return s + (a >= 1e9 ? (a/1e9).toFixed(2)+"B" : a >= 1e6 ? (a/1e6).toFixed(1)+"M" : a >= 1e3 ? (a/1e3).toFixed(0)+"k" : String(Math.round(a))); };
const fmtPct = n => `${((n ?? 0) * 100).toFixed((n ?? 0) >= 0.1 ? 1 : 2)}%`;
const fmtPrice = p => p == null || p === "" ? "-" : `${Number(p) % 1 === 0 ? Number(p).toFixed(0) : Number(p).toFixed(2)}¢`;
```

```js
import {createRemoteDataAttachment} from "./components/remote-data.js";
const DataAttachment = createRemoteDataAttachment(d3);
display(DataAttachment.marker);
// No await: each file is its own promise, which Framework awaits in every cell that reads it.
const taker = DataAttachment("data/taker_notional_daily.csv").csv({typed: true});
const cashoutDaily = DataAttachment("data/parlay_cashout_daily.csv").csv({typed: true});
const takerVolByCategory = DataAttachment("data/taker_volume_by_category_daily.csv").csv({typed: true});
const historicalCategoryMix = DataAttachment("data/daily_top_categories.csv").csv({typed: true});
const categoryLeaderboard = DataAttachment("data/category_leaderboard.csv").csv({typed: true});
const freshness = DataAttachment("data/freshness_manifest.json").json();
import {askPageLink, fileUpdatedAt, freshnessPanel, latestDate} from "./components/freshness.js";
import {hashGet, hashInput} from "./components/hash-state.js";
import {dateBrush} from "./components/date-brush.js";
import {bestName, fmtStrike} from "./components/ticker-names.js";
import {buildReportTickerToCat, estimateHistoricalTakerCategoryRows, reconcileTakerCategoryRows, TAKER_DETAIL_ORDER, TAKER_DETAIL_COLORS, TAKER_GENERAL_MAP, TAKER_GENERAL_ORDER, TAKER_GENERAL_COLORS} from "./components/taker-categories.js";
```

```js
display(freshnessPanel({
  items: [
    {label: "Taker-side volume", date: latestDate(taker), updatedAt: fileUpdatedAt(freshness, "taker_notional_daily.csv"), meta: "Recent-window refreshable; can be within minutes locally"},
    {label: "Taker volume by category", date: latestDate(takerVolByCategory), updatedAt: fileUpdatedAt(freshness, "taker_volume_by_category_daily.csv"), meta: "Every trade, no settlement needed; direct taker-side categories since Apr 15, 2026, earlier mix estimated"},
    {label: "Largest trades", value: "All-time leaderboard", updatedAt: fileUpdatedAt(freshness, "large_trades.csv"), meta: "Settlement-dependent; refreshes every ~4h"}
  ],
  note: "This page can update more frequently than settlement-based P&L because it does not need final outcomes."
}));
display(askPageLink({
  question: "Analyze recent taker-side volume and whether yes-side or no-side takers are driving the change.",
  context: "Taker-Side Volume page using taker_notional_daily.csv."
}));
```

```js
function rollingMean(rows, key) {
  return rows.map((d, i) => ({
    date: d.date,
    ma: d3.mean(rows.slice(Math.max(0, i - 6), i + 1), r => r[key])
  })).filter((_, i) => i >= 6);
}
const ma7 = rollingMean(taker, "notional_total");
```

```js
const totalTakerVolume = d3.sum(taker, d => d.notional_total);
const peakDay       = taker.reduce((b, d) => d.notional_total > b.notional_total ? d : b, taker[0]);
const recentRows    = taker.slice(-30);
const recentAvg     = d3.mean(recentRows, d => d.notional_total);
const recentPctYes  = d3.mean(recentRows, d => d.notional_total ? d.notional_yes / d.notional_total * 100 : 0);
```

<div class="kpi-grid">
  <div class="kpi-card" data-accent="kalshi">
    <div class="kpi-label">All-time taker-side volume</div>
    <div class="kpi-value">${fmtUSD(totalTakerVolume)}</div>
    <div class="kpi-meta">dollars staked by takers</div>
  </div>
  <div class="kpi-card" data-accent="warning">
    <div class="kpi-label">Peak single day</div>
    <div class="kpi-value">${fmtUSD(peakDay?.notional_total)}</div>
    <div class="kpi-meta">${fmtDate(peakDay?.date)}</div>
  </div>
  <div class="kpi-card">
    <div class="kpi-label">30-day daily avg</div>
    <div class="kpi-value">${fmtUSD(Math.round(recentAvg))}</div>
    <div class="kpi-meta">dollars/day</div>
  </div>
  <div class="kpi-card">
    <div class="kpi-label">Recent yes-side share</div>
    <div class="kpi-value">${recentPctYes?.toFixed(1)}%</div>
    <div class="kpi-meta">of taker-side volume (30-day avg)</div>
  </div>
</div>

```js
// ── Category classification (report_ticker -> cat, sport-by-sport instead of Kalshi's own
// coarse kalshi_category) is shared across this page and taker-pnl.md - see
// components/taker-categories.js for the order/color/general-map definitions.
const reportTickerToCat = buildReportTickerToCat(categoryLeaderboard);

// taker_volume_by_category_daily.csv: taker-side dollars per day x detailed category x side, from
// EVERY trade (the trade aggregate), rebuilt right after each aggregate refresh. It needs no
// settlement and does not wait on the settlement or P&L jobs. The producer applies this page's own
// report_ticker -> cat lookup from category_leaderboard.csv (unmapped = "Uncategorized"), so the
// page loads ~200 KB instead of two per-series files (the by-side one had outgrown the 15 MiB
// publishing budget). value = taker-side volume in DOLLARS (not contracts) - Kalshi contracts price
// 1-99 cents, so contract counts would overweight categories full of cheap, high-count contracts.
const rawTakerCatRows = takerVolByCategory.map(d => ({
  date: d.date,
  category: d.category || "Uncategorized",
  value: (+d.taker_yes_usd || 0) + (+d.taker_no_usd || 0),
  estimated: false
}));

// The category file follows the 4-hourly trade aggregate, so its newest day trails the near-live
// daily total. Reconcile each day's category mix to that total so the two charts agree on every
// day, including today's still-partial one.
const takerCategoryDirectStart = d3.min(rawTakerCatRows, d => d.date);
const historicalTakerCatRows = estimateHistoricalTakerCategoryRows(
  historicalCategoryMix,
  reportTickerToCat,
  taker,
  takerCategoryDirectStart
);
const takerCatRows = [
  ...historicalTakerCatRows,
  ...reconcileTakerCategoryRows(rawTakerCatRows, taker)
];

const takerCatDaily = Array.from(
  d3.rollup(takerCatRows, rows => d3.sum(rows, r => r.value), d => +d.date),
  ([t, value]) => ({date: new Date(t), value})
).sort((a, b) => a.date - b.date);
```

<h2 id="daily-taker-side-volume" tabindex="-1">Kalshi: daily taker-side volume ($)</h2>

<p class="section-intro">Dollars staked by the aggressor on each trade — the handle equivalent. Because it weighs each bet by what it cost, a 99¢ contract counts for far more than a 1¢ one.</p>

<div class="instruction-line"><strong>Useful trick:</strong> when taker dollars spike but contract volume on the Volume page doesn't, the action moved into pricier, higher-conviction contracts — not just more of them.</div>

```js
const dr = view(dateBrush({data: taker, valueAccessor: d => d.notional_total, color: "var(--accent-kalshi)", width}));
```

```js
const [s1, e1] = dr;
const fd    = taker.filter(d => d.date >= s1 && d.date <= e1);
const ma7fd = ma7.filter(d => d.date >= s1 && d.date <= e1);
```

<div class="plot-shell">

```js
Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: 360,
  marginLeft: 80,
  x: {type: "utc", label: null},
  y: {label: "Taker-side volume ($)", grid: true},
  marks: [
    Plot.rectY(fd, {
      x1: d => d.date,
      x2: d => new Date(d.date.getTime() + 864e5),
      y: d => d.notional_total || 0,
      fill: "var(--accent-kalshi)",
      fillOpacity: 0.6
    }),
    Plot.lineY(ma7fd, {
      x: "date", y: "ma",
      stroke: "#e15759", strokeWidth: 2, curve: "monotone-x"
    }),
    Plot.ruleX(fd, Plot.pointerX({x: "date", stroke: "currentColor", strokeOpacity: 0.2})),
    Plot.tip(fd, Plot.pointerX({
      x: "date",
      title: d => [
        fmtDate(d.date),
        `Total: ${fmtUSD(d.notional_total)}`,
        `Yes-side: ${fmtUSD(d.notional_yes)} (${(d.notional_total ? d.notional_yes/d.notional_total*100 : 0).toFixed(1)}%)`,
        `No-side:  ${fmtUSD(d.notional_no)}  (${(d.notional_total ? d.notional_no/d.notional_total*100 : 0).toFixed(1)}%)`
      ].join("\n")
    })),
    Plot.ruleY([0])
  ]
})
```

</div>

<div class="inline-legend">
  <span class="legend-chip is-active"><span style="display:inline-block;width:10px;height:10px;border-radius:999px;background:var(--accent-kalshi)"></span>Daily taker-side volume</span>
  <span class="legend-chip is-active"><span style="display:inline-block;width:16px;height:0;border-top:2px solid #e15759"></span>7-day average</span>
</div>

<h2 id="daily-taker-stakes-excluding-parlay-cash-outs" tabindex="-1">Kalshi: daily taker stakes, excluding parlay cash-outs</h2>

<p class="section-intro">The daily taker-side volume above, with the trades we infer to be parlay cash-outs taken out. A cash-out is a bettor selling a parlay back before it settles, and it shows up as a no-side taker buying. The inference is ours, not Kalshi's, and it only runs from 4 September 2025, so this chart starts there.</p>

```js
// parlay_cashout_daily.csv covers 2025-09-04 onward. cashout_notional is the no-side taker's cost,
// the same unit as taker-side volume, so it comes straight off the day's total. Days the inference
// has not classified are left out rather than shown as if they had no cash-outs.
const takerByDate = new Map(taker.map(d => [+d.date, d]));
const isCashoutProv = d => String(d.is_provisional).toLowerCase() === "true";
// parlay_cashout_daily.csv covers 2025-09-04 onward. cashout_notional is the no-side taker's cost, the same
// unit as taker-side volume. A day is measured only once its cash-out count is sealed. A day that is still
// provisional, or has no row yet, is estimated from the median cash-out share of the 14 most recent sealed
// days, and drawn lighter. Before the first sealed day there is nothing to estimate from, so nothing is drawn.
const SHARE_WINDOW = 14;
const cashByDate = new Map(cashoutDaily.map(d => [+d.date, d]));
const sealedRow = t => {
  const c = cashByDate.get(+t.date);
  return c && !isCashoutProv(c) ? c : null;
};
const medianOf = xs => {
  const s = xs.slice().sort((a, b) => a - b), m = s.length >> 1;
  return s.length % 2 ? s[m] : (s[m - 1] + s[m]) / 2;
};
const takerExCashout = [];
const sealedShares = [];
for (const t of [...taker].sort((a, b) => a.date - b.date)) {
  const total = t.notional_total || 0;
  const row = sealedRow(t);
  if (row) {
    const cashout = row.cashout_notional || 0;
    const share = total ? cashout / total : 0;
    if (total) sealedShares.push(share);
    takerExCashout.push({date: t.date, total, cashout, net: total - cashout, estimate: false, share});
  } else if (sealedShares.length >= 5) {
    const share = medianOf(sealedShares.slice(-SHARE_WINDOW));
    const cashout = total * share;
    takerExCashout.push({date: t.date, total, cashout, net: total - cashout, estimate: true, share});
  }
}
const exCashoutMa7 = rollingMean(takerExCashout, "net");
```

```js
const ecr = view(dateBrush({data: takerExCashout, valueAccessor: d => d.net, color: "var(--accent-kalshi)", width}));
```

```js
const [es, ee] = ecr;
const ecFd  = takerExCashout.filter(d => d.date >= es && d.date <= ee);
const ecMa  = exCashoutMa7.filter(d => d.date >= es && d.date <= ee);
```

<div class="plot-shell">

```js
Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: 360,
  marginLeft: 80,
  x: {type: "utc", label: null},
  y: {label: "Taker stakes excl. cash-outs ($)", grid: true},
  marks: [
    Plot.rectY(ecFd, {
      x1: d => d.date,
      x2: d => new Date(d.date.getTime() + 864e5),
      y: d => d.net || 0,
      fill: "var(--accent-kalshi)",
      fillOpacity: d => (d.estimate ? 0.25 : 0.6)
    }),
    Plot.lineY(ecMa, {
      x: "date", y: "ma",
      stroke: "#e15759", strokeWidth: 2, curve: "monotone-x"
    }),
    Plot.ruleX(ecFd, Plot.pointerX({x: "date", stroke: "currentColor", strokeOpacity: 0.2})),
    Plot.tip(ecFd, Plot.pointerX({
      x: "date",
      title: d => [
        fmtDate(d.date),
        `Taker-side volume: ${fmtUSD(d.total)}`,
        `Inferred parlay cash-outs: −${fmtUSD(d.cashout)}`,
        `Excluding cash-outs: ${fmtUSD(d.net)} (${(d.total ? d.net/d.total*100 : 0).toFixed(1)}%)`,
        d.estimate ? `Estimated: this day's cash-outs aren't sealed yet, so they use the median share of the last ${SHARE_WINDOW} sealed days (${(d.share * 100).toFixed(1)}%)` : ""
      ].filter(Boolean).join("\n")
    })),
    Plot.ruleY([0])
  ]
})
```

</div>

<div class="inline-legend">
  <span class="legend-chip is-active"><span style="display:inline-block;width:10px;height:10px;border-radius:999px;background:var(--accent-kalshi)"></span>Taker stakes excluding cash-outs</span>
  <span class="legend-chip is-active"><span style="display:inline-block;width:16px;height:0;border-top:2px solid #e15759"></span>7-day average</span>
</div>

<h2 id="yes-vs-no-takers" tabindex="-1">Kalshi: taker-side volume, yes vs no</h2>

<p class="section-intro">Which way the aggressive money is leaning. A steady yes-side majority means buyers are pushing harder than sellers across the board.</p>

```js
const drYesNo = view(dateBrush({data: taker, valueAccessor: d => d.notional_total, color: "var(--accent-kalshi)", width}));
```

```js
const [sYN, eYN] = drYesNo;
const fdYesNo = taker.filter(d => d.date >= sYN && d.date <= eYN);
const fdStack = fdYesNo.flatMap(d => {
  const yes = d.notional_yes || 0;
  const no = d.notional_no || 0;
  return [
    {date: d.date, side: "Yes", y1: 0, y2: yes},
    {date: d.date, side: "No",  y1: yes, y2: yes + no}
  ];
});
```

<div class="plot-shell">

```js
Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: 300,
  marginLeft: 80,
  x: {type: "utc", label: null},
  y: {label: "Taker-side volume ($)", grid: true},
  color: {domain: ["Yes", "No"], range: ["var(--accent-kalshi)", "#e15759"], legend: false},
  marks: [
    Plot.rectY(fdStack, {
      x1: d => d.date,
      x2: d => new Date(d.date.getTime() + 864e5),
      y1: "y1",
      y2: "y2",
      fill: "side",
      fillOpacity: 0.75
    }),
    Plot.ruleX(fdYesNo, Plot.pointerX({x: "date", stroke: "currentColor", strokeOpacity: 0.2})),
    Plot.tip(fdYesNo, Plot.pointerX({
      x: "date",
      title: d => [
        fmtDate(d.date),
        `Yes: ${fmtUSD(d.notional_yes)} (${(d.notional_total ? d.notional_yes/d.notional_total*100 : 0).toFixed(1)}%)`,
        `No:  ${fmtUSD(d.notional_no)}  (${(d.notional_total ? d.notional_no/d.notional_total*100 : 0).toFixed(1)}%)`
      ].join("\n")
    })),
    Plot.ruleY([0])
  ]
})
```

</div>

<div class="inline-legend">
  <span class="legend-chip is-active"><span style="display:inline-block;width:10px;height:10px;border-radius:999px;background:var(--accent-kalshi)"></span>Yes-side takers</span>
  <span class="legend-chip is-active"><span style="display:inline-block;width:10px;height:10px;border-radius:999px;background:#e15759"></span>No-side takers</span>
</div>

<h2 id="taker-volume-by-category" tabindex="-1">Kalshi: taker-side volume by category</h2>

<p class="section-intro">Which categories the aggressive (taker) money is actually flowing into, in the same taker-side volume dollars as the chart above — just broken out by category. Sports are broken out sport-by-sport rather than lumped into Kalshi's single "Sports" bucket — switch to Detailed for the sport-by-sport split.</p>

<p class="chart-note">Before ${fmtDate(takerCategoryDirectStart)}, category shares are estimated from Kalshi's full contract mix and scaled to the daily taker-dollar total. From that date onward, the chart uses direct taker-side category data. Daily totals match the chart above throughout.</p>

```js
const drCat = view(dateBrush({data: takerCatDaily, valueAccessor: d => d.value, color: "#8E24AA", width}));
```

<div class="control-strip">

```js
const takerCatDetail = view(hashInput("takerCatDetail", Inputs.radio(["General", "Detailed"], {value: hashGet("takerCatDetail", "General"), label: "Categories"})));
```

</div>

```js
const [sCat, eCat] = drCat;
const activeCatOrder  = takerCatDetail === "Detailed" ? TAKER_DETAIL_ORDER  : TAKER_GENERAL_ORDER;
const activeCatColors = takerCatDetail === "Detailed" ? TAKER_DETAIL_COLORS : TAKER_GENERAL_COLORS;

const fdCat = takerCatRows
  .filter(d => d.date >= sCat && d.date <= eCat)
  .map(d => ({date: d.date, category: takerCatDetail === "Detailed" ? d.category : (TAKER_GENERAL_MAP[d.category] || "Uncategorized"), value: d.value, estimated: d.estimated}));

const catTotalsInRange = Array.from(
  d3.rollup(fdCat, rows => d3.sum(rows, r => r.value), d => d.category),
  ([category, value]) => ({category, value})
).sort((a, b) => b.value - a.value);

// Manual cumulative stack (mirrors the Yes/No section above) rather than relying on an
// implicit mark-level stack transform, since this needs one bar segment per category
// per day, in a fixed draw order, skipping zero/missing categories cleanly. Grouping by
// date first, then re-summing per category, correctly merges rows that collapse onto the
// same General bucket (e.g. NFL + College Football -> Football).
const catByDate = d3.group(fdCat, d => +d.date);
const stackedCat = [];
for (const [t, rowsForDate] of catByDate) {
  const byCategory = new Map();
  for (const r of rowsForDate) byCategory.set(r.category, (byCategory.get(r.category) || 0) + r.value);
  const estimated = rowsForDate.some(r => r.estimated);
  let cum = 0;
  for (const cat of activeCatOrder) {
    const v = byCategory.get(cat) || 0;
    if (v <= 0) continue;
    stackedCat.push({date: new Date(+t), category: cat, y1: cum, y2: cum + v, value: v, estimated});
    cum += v;
  }
}
```

<div class="plot-shell">

```js
Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: 380,
  marginLeft: 80,
  x: {type: "utc", label: null},
  y: {label: "Taker-side volume ($)", grid: true, tickFormat: d => fmtUSD(d)},
  color: {legend: true, domain: activeCatOrder, range: activeCatOrder.map(c => activeCatColors[c])},
  marks: [
    Plot.rectY(stackedCat, {
      x1: d => d.date,
      x2: d => new Date(d.date.getTime() + 864e5),
      y1: "y1",
      y2: "y2",
      fill: "category",
      tip: true,
      title: d => `${fmtDate(d.date)}\n${d.category}: ${fmtUSD(d.value)}${d.estimated ? "\nEstimated category mix" : ""}`
    }),
    Plot.ruleY([0])
  ]
})
```

</div>

<p class="chart-note">Top categories in the brushed window: ${catTotalsInRange.slice(0, 5).map(d => `${d.category} (${fmtUSD(d.value)})`).join(", ")}.</p>

<h2 id="yes-no-skew-by-category" tabindex="-1">Kalshi: yes/no skew by category</h2>

<p class="section-intro">Which categories takers only want to bet one way on. A category near 50/50 means the aggressive money is split; a category leaning hard to one side means takers overwhelmingly buy Yes (or fade to No) there. Same General/Detailed toggle as the chart above.</p>

```js
const drSkew = view(dateBrush({data: takerCatDaily, valueAccessor: d => d.value, color: "#8E24AA", width}));
```

```js
// Same file and categories as "Taker volume by category" above, on this chart's own
// window, split by taker side instead of summed.
const [sSkew, eSkew] = drSkew;
const takerSideRows = takerVolByCategory.flatMap(d => [
  {date: d.date, category: d.category || "Uncategorized", side: "yes", value: +d.taker_yes_usd || 0},
  {date: d.date, category: d.category || "Uncategorized", side: "no",  value: +d.taker_no_usd || 0}
]);

const fdCatSide = takerSideRows
  .filter(d => d.date >= sSkew && d.date <= eSkew)
  .map(d => ({...d, category: takerCatDetail === "Detailed" ? d.category : (TAKER_GENERAL_MAP[d.category] || "Uncategorized")}));

const skewByCategory = Array.from(
  d3.rollup(fdCatSide, rows => {
    const yes = d3.sum(rows.filter(r => r.side === "yes"), r => r.value);
    const no  = d3.sum(rows.filter(r => r.side === "no"),  r => r.value);
    return {yes, no, total: yes + no, yesShare: (yes + no) ? yes / (yes + no) * 100 : null};
  }, d => d.category),
  ([category, v]) => ({category, ...v})
).filter(d => d.total > 0).sort((a, b) => b.total - a.total);

const skewBars = skewByCategory.flatMap(d => [
  {category: d.category, side: "Yes", y1: 0, y2: d.yes, total: d.total, yesShare: d.yesShare},
  {category: d.category, side: "No",  y1: d.yes, y2: d.total, total: d.total, yesShare: d.yesShare}
]);

const mostYesSkewed = [...skewByCategory].sort((a, b) => b.yesShare - a.yesShare)[0];
const mostNoSkewed  = [...skewByCategory].sort((a, b) => a.yesShare - b.yesShare)[0];
```

<div class="plot-shell">

```js
Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: skewByCategory.length * 26 + 44,
  marginLeft: 130,
  x: {label: "Taker-side volume ($)", grid: true, tickFormat: d => fmtUSD(d)},
  y: {label: null, domain: skewByCategory.map(d => d.category)},
  color: {legend: true, domain: ["Yes", "No"], range: ["var(--accent-kalshi)", "#e15759"]},
  marks: [
    Plot.barX(skewBars, {
      x1: "y1",
      x2: "y2",
      y: "category",
      fill: "side",
      tip: true,
      title: d => `${d.category}\n${d.side}: ${fmtUSD(d.y2 - d.y1)}\nYes share: ${d.yesShare.toFixed(1)}%\nTotal: ${fmtUSD(d.total)}`
    }),
    Plot.ruleX([0])
  ]
})
```

</div>

<p class="chart-note">Most yes-skewed in the brushed window: ${mostYesSkewed ? `${mostYesSkewed.category} (${mostYesSkewed.yesShare.toFixed(1)}% yes)` : "n/a"}. Most no-skewed: ${mostNoSkewed ? `${mostNoSkewed.category} (${(100 - mostNoSkewed.yesShare).toFixed(1)}% no)` : "n/a"}.</p>

<details class="surface-card compact-details">
  <summary>How taker-side volume is calculated</summary>
  <p>Every matched trade has an aggressor (taker) who crosses the spread and a liquidity provider (maker) who rests. The taker's cost depends on which side they take: a yes-side taker pays the yes price per contract; a no-side taker pays <em>1 − yes price</em> per contract. Summing those dollar amounts across all takers gives total taker-side volume — the prediction-market equivalent of handle in sports betting. Unlike raw contract count, taker-side volume is unaffected by artificial inflation from high-frequency trading in near-certain contracts.</p>
</details>

## Largest individual trades

<p class="section-intro">The single biggest prints Kalshi has published — raw contracts, the larger side's dollar stake and what the taker specifically put up don't always pick the same winners.</p>

```js
// Loaded HERE, not in the page's shared block at the top: build_chart_catalog.py credits a
// series to the nearest "##" heading ABOVE its DataAttachment call, so a file loaded from a
// shared block gets filed under whatever section happens to sit above it.
const largeTrades = await DataAttachment("data/large_trades.csv").csv({typed: true});
```

```js
const LT_METRIC_KEYS = {"Contracts": "contracts", "One-party stake": "one_party_stake", "Taker stake": "taker_stake"};

// DERIVED FROM THE FILE, not a hand-kept list: Kalshi flags an aggressor on every print so all
// three rankings exist today, but an option offered for a metric the producer stopped emitting
// would render an empty table rather than disappear.
const ltMetrics = Object.keys(LT_METRIC_KEYS).filter(label => largeTrades.some(d => d.metric === LT_METRIC_KEYS[label]));

function largeTradeRows(table, metricLabel) {
  const metricKey = LT_METRIC_KEYS[metricLabel];
  return largeTrades
    .filter(d => d.table === table && d.metric === metricKey)
    .sort((a, b) => +a.rank - +b.rank)
    .map(d => ({
      table,
      metric: metricKey,
      rank: +d.rank,
      date: d.date,
      // Same sport-by-sport classification the charts above use, falling back to Kalshi's own
      // coarser kalshi_category when a report_ticker is not in the leaderboard.
      category: reportTickerToCat.get(d.report_ticker) || d.kalshi_category || "Uncategorized",
      market: bestName({market_key: d.market_key, market_name: "", "i.market_name": ""}),
      market_key: d.market_key,
      outcome: fmtStrike(d.ticker_name, d.market_key),
      contracts: +d.contracts_traded || 0,
      price: d.price,
      taker_side: d.taker_side || "-",
      // Kalshi's own flag, captured at ingest from 2026-08-24 plus a backfill of the window
      // the trades API still serves. The file writes an unknown as "", which autoType turns
      // into null -- so null must NOT be rendered as "No".
      is_block_trade: d.is_block_trade,
      one_party_stake: d.one_party_stake,
      taker_stake: d.taker_stake,
      // "contracts" is the metric NAME, not a column: the count lives in contracts_traded.
      // Indexing the row by the metric name resolves for the two stake metrics and yields
      // undefined -> 0 for this one, so the ranking column read 0 on every row.
      metric_value: metricKey === "contracts" ? +d.contracts_traded || 0 : +d[metricKey] || 0,
      pct_of_market: d.pct_of_market === "" || d.pct_of_market == null ? null : +d.pct_of_market
    }));
}
```

```js
const tradeInspector = window.PredictChartsInspector;
const METRIC_LABELS = {contracts: "Contracts", one_party_stake: "One-party stake", taker_stake: "Taker stake"};
const tradeDay = date => date ? new Date(date).toISOString().slice(0, 10) : "unknown-date";

// Identity is built from the trade's own values, never its rank: the leaderboard is rebuilt
// every ~4h and a still-active market's denominator keeps moving, so a rank-keyed link would
// silently reopen a DIFFERENT trade.
const tradeIdentity = row => [row.table, row.metric, tradeDay(row.date), row.market_key || row.market, row.contracts, row.price].join("~");
const allInspectorTrades = ltMetrics.flatMap(metric => [
  ...largeTradeRows("overall", metric),
  ...largeTradeRows("small_market", metric)
]);

function tradeDetail(row) {
  if (!row) return null;
  const metricLabel = METRIC_LABELS[row.metric] || "Selected measure";
  const ranking = row.table === "small_market" ? "large relative to its market" : "largest individual prints";
  const context = [
    row.category ? {label: "Category", description: "Dashboard classification, sport by sport", value: row.category} : null,
    row.outcome && row.outcome !== "-" ? {label: "Outcome", description: "Decoded contract outcome", value: row.outcome} : null,
    row.market_key ? {label: "Market code", description: "Raw Kalshi identifier", value: row.market_key} : null
  ].filter(Boolean);
  const facts = [
    {label: "Date", value: fmtDate(row.date)},
    {label: "Contracts", value: fmtCount(row.contracts)},
    {label: "Price", value: fmtPrice(row.price)},
    {label: "Taker side", value: row.taker_side === "-" ? "Not published" : row.taker_side},
    {label: "Block trade", value: row.is_block_trade == null ? "Not known" : row.is_block_trade ? "Yes" : "No"},
    {label: "% of market", value: row.pct_of_market == null ? "Not in this ranking" : fmtPct(row.pct_of_market)}
  ];
  if (row.one_party_stake != null) facts.push({label: "One-party stake", value: fmtUSD(row.one_party_stake)});
  if (row.taker_stake != null) facts.push({label: "Taker stake", value: fmtUSD(row.taker_stake)});
  return {
    crumb: `${fmtCount(row.contracts)} trade`,
    eyebrow: "Individual trade · Kalshi",
    title: `${fmtCount(row.contracts)} contracts at ${fmtPrice(row.price)}`,
    subtitle: row.market || row.market_key || "Unnamed market",
    value: row.metric === "contracts" ? `${fmtCount(row.metric_value)} contracts` : fmtUSD(row.metric_value),
    delta: `#${row.rank ?? "—"} by ${metricLabel.toLowerCase()} among ${ranking}`,
    facts,
    sections: [
      {title: "Market context", items: context},
      {title: "Continue exploring", items: [
        {label: "Open Market Explorer", description: "Find this or related markets across supported venues", value: "→", href: "./market-explorer"},
        {label: "Compare against other venues", description: "The same rankings on every venue that publishes trade records", value: "→", href: "./trade-size"}
      ]}
    ],
    coverage: "Taker side and block trade are both Kalshi's own flags, but the block flag is only recoverable for trades from mid-2026 onward, so \"Not known\" is a gap in coverage rather than a denial. Market and outcome names are decoded from the ticker here rather than published by the exchange, so an unrecognised series falls back to its raw code.",
    state: {kind: "trade", source: "taker", venue: "Kalshi", trade: tradeIdentity(row)},
    ask: {
      question: `Explain why this ${fmtCount(row.contracts)}-contract Kalshi trade is notable. Use its price, taker side and share of the market it traded in.`,
      context: `Predict Charts Kalshi Taker-Side Volume selection: ${row.market || row.market_key} · ${tradeDay(row.date)} · ${fmtPrice(row.price)}.`
    }
  };
}

function openTradeDetail(row, source) {
  tradeInspector.open(tradeDetail(row), {replace: true, source});
}

// Namespaced "taker": /trade-size writes source:"trade-size" into the same pc_* query params,
// so without this a link copied from the comparison would reopen against this page's rows.
tradeInspector.restore("taker", state => {
  if (state.source !== "taker" || state.kind !== "trade" || !state.trade) return null;
  return tradeDetail(allInspectorTrades.find(row => tradeIdentity(row) === state.trade));
});

const marketCell = (value, index, data) => html`<button type="button" class="inspector-inline-button" onclick=${event => openTradeDetail(data[index], event.currentTarget)} aria-label=${`Inspect trade in ${value}`}>${value}</button>`;

// An em dash is "we cannot tell", not "No": most of this leaderboard predates the flag, and a
// blank cell would read as Kalshi denying it was a block.
const fmtBlockTrade = value => value == null ? "—" : value ? "Yes" : "No";
```

<div class="control-strip">

```js
const overallMetric = view(Inputs.radio(ltMetrics, {label: "Rank by", value: "Contracts"}));
```

</div>

```js
const overallRows = largeTradeRows("overall", overallMetric);
display(html`<div class="table-embed-host" id="taker-largest-individual-trades">
  ${overallRows.length
  ? Inputs.table(overallRows, {
      columns: ["date", "category", "market", "outcome", "contracts", "price", "taker_side", "is_block_trade", "metric_value"],
      header: {date: "Date", category: "Category", market: "Market", outcome: "Outcome", contracts: "Contracts", price: "Price", taker_side: "Taker side", is_block_trade: "Block trade", metric_value: overallMetric},
      format: {date: fmtDate, market: marketCell, contracts: fmtCount, price: fmtPrice, is_block_trade: fmtBlockTrade, metric_value: overallMetric === "Contracts" ? fmtCount : fmtUSD},
      align: {contracts: "right", metric_value: "right"},
      rows: 15
    })
  : html`<div class="instruction-line" style="border-left-color:var(--theme-foreground-muted)">No large-trade rows are being served.</div>`}</div>`);
```

<p class="chart-note"><strong>Block trade</strong> is Kalshi's own flag for privately negotiated size recorded in the trade data; an em dash means we cannot tell, not that it was ordinary, because the flag is only recoverable for trades from mid-2026 onward.</p>

<div class="instruction-line"><strong>Useful trick:</strong> switch to "One-party stake" to surface trades at extreme prices, where one side risks close to the full dollar and the other almost nothing. Click any market name to open the trade.</div>

## Largest trades in small markets

<p class="section-intro">The same rankings restricted to trades that were unusually large <em>for the market they happened in</em> — a print that ate a big share of everything that market ever traded, not just a big number in isolation.</p>

<div class="control-strip">

```js
const smallMarketMetric = view(Inputs.radio(ltMetrics, {label: "Rank by", value: ltMetrics.includes("Taker stake") ? "Taker stake" : "Contracts"}));
```

</div>

```js
const smallMarketRows = largeTradeRows("small_market", smallMarketMetric);
display(html`<div class="table-embed-host" id="taker-largest-trades-small-markets">
  ${smallMarketRows.length
  ? Inputs.table(smallMarketRows, {
      columns: ["date", "category", "market", "outcome", "contracts", "price", "taker_side", "is_block_trade", "metric_value", "pct_of_market"],
      header: {date: "Date", category: "Category", market: "Market", outcome: "Outcome", contracts: "Contracts", price: "Price", taker_side: "Taker side", is_block_trade: "Block trade", metric_value: smallMarketMetric, pct_of_market: "% of market"},
      format: {date: fmtDate, market: marketCell, contracts: fmtCount, price: fmtPrice, is_block_trade: fmtBlockTrade, metric_value: smallMarketMetric === "Contracts" ? fmtCount : fmtUSD, pct_of_market: d => d == null ? "-" : fmtPct(d)},
      align: {contracts: "right", metric_value: "right", pct_of_market: "right"},
      rows: 15
    })
  : html`<div class="instruction-line" style="border-left-color:var(--theme-foreground-muted)">No small-market rows are being served.</div>`}</div>`);
```

<p class="chart-note">Every row here already clears Kalshi's 25,000-contract block minimum, so each one <em>could</em> have been a block &mdash; which makes an em dash in that column a gap in coverage rather than evidence either way.</p>

## Known block trades

<p class="section-intro">Every Kalshi print that Kalshi itself flags as a block trade, across the largest-trade rankings above. Each trade appears once, newest first.</p>

```js
const blockTrades = DataAttachment("data/block_trades.csv").csv({typed: true});
const blockRows = await blockTrades;
const knownBlockTrades = blockRows
  .slice()
  .sort((a, b) => new Date(b.date) - new Date(a.date) || b.contracts_traded - a.contracts_traded)
  .map(d => {
    // The file's yes_price is the YES price. A taker who bought NO paid 100 minus it.
    const yesPrice = d.yes_price == null || d.yes_price === "" ? null : Number(d.yes_price);
    const takerYes = String(d.taker_side).toLowerCase() === "yes";
    return {
      date: d.date,
      market: d.ticker_name,
      side: d.taker_side ? (takerYes ? "Yes" : "No") : "-",
      contracts: d.contracts_traded,
      odds: yesPrice == null ? "-" : takerYes ? yesPrice : 100 - yesPrice,
      source: d.source
    };
  });
```

```js
html`<div class="table-embed-host" id="taker-known-block-trades">
${Inputs.table(knownBlockTrades, {
  columns: ["date", "market", "side", "contracts", "odds", "source"],
  header: {
    date: "Date",
    market: "Contract ticker",
    side: "Taker side",
    contracts: "Contracts",
    odds: "Odds",
    source: "Source"
  },
  format: {
    date: fmtDate,
    side: value => value ?? "-",
    contracts: fmtCount,
    odds: value => value === "-" ? "-" : fmtPrice(value),
    source: value => value === "api_backfill" ? "API backfill" : "Trade store"
  },
  align: {contracts: "right", odds: "right"},
  rows: knownBlockTrades.length
})}
</div>`
```

<p class="chart-note">${knownBlockTrades.length
  ? html`Every trade Kalshi flags as a block trade in our trade data, from <strong>${fmtDate(new Date(knownBlockTrades[knownBlockTrades.length - 1].date))}</strong> onward, newest first. Trades before that date are not covered by the flag history, so this is not a record of every block trade Kalshi has ever had. Odds is the price the taker paid for the side they took, read as the chance that side wins. Taker side and odds come from Kalshi's own trade records, looked up once for each trade; a dash means that lookup has not found the trade yet. Market share is not shown.`
  : html`No block-flagged trades are in the published file at the moment.`}</p>


<details class="surface-card compact-details">
  <summary>How this is calculated</summary>
  <p>A trade qualifies here when it was at least 100,000 contracts <strong>and</strong> at least 20% of that market's entire lifetime volume in that one print, excluding parlays. Parlays are left out because a parlay combo is by construction its own tiny market, so almost any parlay trade looks like a huge share of a thin one — and the per-combo volume totals behind that ratio aren't reliable at that granularity. Parlays still appear in the table above, which has no market-share requirement.</p>
  <p>Because the denominator — the market's lifetime volume — keeps growing while a market is still active, a trade can drop out of this list over time even though the trade itself never changes.</p>
</details>

<div class="instruction-line" style="border-left-color:var(--theme-foreground-muted)">See also: <a href="./trade-size">Trading behavior across venues</a>, which ranks the same prints against every other venue's trade records.</div>
