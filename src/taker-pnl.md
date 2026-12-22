---
title: Taker P&L
---

<div class="page-hero">
  <div class="page-eyebrow">Kalshi</div>
  <h1>Taker P&L</h1>
  <p class="page-lead">How Kalshi's aggressive bettors — the takers who cross the spread — did once their markets settled: what they won or lost, what fees cost them, and which categories did the damage.</p>
</div>

```js
import {createRemoteDataAttachment} from "./components/remote-data.js";
const DataAttachment = createRemoteDataAttachment(d3);
display(DataAttachment.marker);
// No await: each file is its own promise, which Framework awaits in every cell that reads it.
const daily = DataAttachment("data/taker_pnl_daily.csv").csv({typed: true});
const makerDaily = DataAttachment("data/maker_pnl_daily.csv").csv({typed: true});
const takerVolumeDaily = DataAttachment("data/taker_notional_daily.csv").csv({typed: true});
const pnlByTicker = DataAttachment("data/taker_pnl_by_ticker_daily.csv.gz").csv({typed: true});
const categoryLeaderboard = DataAttachment("data/category_leaderboard.csv").csv({typed: true});
const sportsDaily = DataAttachment("data/taker_sports_daily.csv").csv({typed: true});
const pnlByMarket = DataAttachment("data/taker_pnl_by_market_leaderboard.csv").csv({typed: true});
const marketLeaderboard = DataAttachment("data/market_leaderboard.csv").csv({typed: true});
const calibrationCurve = DataAttachment("data/calibration_three_way.csv").csv({typed: true});
const calibrationClusters = DataAttachment("data/calibration_three_way_clusters.csv").csv({typed: true});
const freshness = DataAttachment("data/freshness_manifest.json").json();
import {askPageLink, fileUpdatedAt, freshnessPanel, latestDate} from "./components/freshness.js";
import {dateBrush, inDateRange} from "./components/date-brush.js";
import {hashGet, hashInput} from "./components/hash-state.js";
import {buildReportTickerToCat, TAKER_GENERAL_MAP} from "./components/taker-categories.js";
import {bestName, fmtWinner, fmtStrike, parseMarketDateFromKey} from "./components/ticker-names.js";
import {normalizeCalibration, actualVsImplied, calibrationVerdict} from "./components/calibration.js";
```

```js
display(freshnessPanel({
  items: [
    {label: "Settled taker P&L", date: latestDate(daily), updatedAt: fileUpdatedAt(freshness, "taker_pnl_daily.csv"), meta: "Settlement-dependent; recent-window refreshable", tone: "settlement"},
    {label: "Settled maker P&L", date: latestDate(makerDaily), updatedAt: fileUpdatedAt(freshness, "maker_pnl_daily.csv"), meta: "Settlement-dependent; recent-window refreshable", tone: "settlement"},
    {label: "Taker-side volume", date: latestDate(takerVolumeDaily), updatedAt: fileUpdatedAt(freshness, "taker_notional_daily.csv"), meta: "Can be within minutes locally"},
    {label: "Category P&L", date: latestDate(pnlByTicker), updatedAt: fileUpdatedAt(freshness, "taker_pnl_by_ticker_daily.csv.gz"), meta: "Settlement-dependent category split", tone: "settlement"},
    {label: "Market P&L leaderboard", date: null, value: `${pnlByMarket.length.toLocaleString()} markets`, updatedAt: fileUpdatedAt(freshness, "taker_pnl_by_market_leaderboard.csv"), meta: "All-time, refreshed once daily (not the settlement-cycle cadence above)", tone: "settlement"},
    {label: "Price calibration", date: null, value: "Settlement cycle", updatedAt: fileUpdatedAt(freshness, "calibration_three_way_clusters.csv"), meta: "Event-clustered outcomes", tone: "settlement"}
  ],
  note: "Recent dates can look incomplete until markets settle. Open interest is not part of the fast window refresh because it requires full rolling position state."
}));
display(askPageLink({
  question: "Explain recent taker P&L and price calibration, including whether results are complete enough to interpret and which categories drove the result.",
  context: "Kalshi Outcomes page using settled taker and maker P&L files plus calibration_three_way.csv and its event-clustered sidecar."
}));
```

```js
// 2026-08-05 — SETTLEMENT-COMPLETENESS BANNER.
//
// taker_pnl_daily.csv deliberately publishes through TODAY so the newest days are
// visible while still settling (PROVISIONAL PUBLISH, exporter_common.py). The gap
// that leaves: a day at ~11% settled renders a real-looking number that is not
// comparable to a matured one. On 2026-08-05 the page showed
//   08-03  -$13.2M at 76.6% settled      <- matured
//   08-04    -$158k at 11.6% settled      <- 98% of the day missing
// and the only hedge was the generic freshnessPanel note "recent dates can look
// incomplete", which names no day and no number.
//
// This is NOT the same situation as parlay.md's provisional note. There the metric
// is a win RATE, and numerator and denominator move together, so the figure stays
// honest while incomplete. Absolute P&L does not: it scales with how much has
// settled, so a provisional day understates the eventual total AND can change sign
// — 2026-08-02 read +$800,818 at 18% settled and matured to -$8.72M.
//
// pct_settled is already a published column, so this needs no schema change: adding
// one would trip windowed_merge's column assertion and its `merged[old_cols]`
// reprojection, and export_settled_daily_pnl is shared with maker P&L and covered by
// smoke tests. Reading the existing column is the smaller blast radius.
const PNL_PROVISIONAL_PCT_FLOOR = 40;
const isProvPnl = d => d?.pct_settled != null && d.pct_settled < PNL_PROVISIONAL_PCT_FLOOR;
const provPnlDays = daily.filter(isProvPnl).sort((a, b) => a.date - b.date);
display(provPnlDays.length
  ? html`<div class="chart-note" style="border-left:3px solid var(--accent-negative); padding-left:.75rem;">
      ○ The most recent ${provPnlDays.length === 1 ? "day is" : provPnlDays.length + " days are"}
      <strong>provisional</strong> —
      ${provPnlDays.map(d => `${fmtDate(d.date)} at ${d.pct_settled.toFixed(1)}% settled`).join(", ")}.
      Only contracts that have already settled are counted, so the P&L shown is a
      <strong>fraction of the eventual figure</strong>, not a small result — and it can
      still change sign as the rest resolve. The same applies to maker P&L below.
    </div>`
  : html`<span></span>`);  // not html``: that is null, which prints as the word "null"
```

```js
const fmtCount = n => {
  const a = Math.abs(n ?? 0), s = n < 0 ? "-" : "";
  return s + (a >= 1e9 ? (a / 1e9).toFixed(2) + "B" : a >= 1e6 ? (a / 1e6).toFixed(1) + "M" : a >= 1e3 ? (a / 1e3).toFixed(0) + "k" : String(Math.round(a)));
};
const fmtUSD = n => { const a = Math.abs(n ?? 0); return (n < 0 ? "-" : "") + (a > 0 && a < 0.5 ? "<$1" : "$" + fmtCount(a)); };
const fmtUSDWhole = n => Math.abs(n) > 0 && Math.abs(n) < 0.5 ? (n < 0 ? "-" : "") + "<$1" : "$" + Math.round(n).toLocaleString();
const fmtPct = n => `${(n ?? 0).toFixed(1)}%`;
const fmtROI = n => `${(n ?? 0).toFixed(2)}%`;
const fmtDate = d => d?.toLocaleDateString("en-US", {month: "short", day: "numeric", year: "numeric", timeZone: "UTC"}) ?? "";
const positive = "var(--accent-positive)";
const negative = "var(--accent-negative)";
const grossColor = "#f4a736";
const netColor = "var(--accent-negative)";
const makerGrossColor = "#2f7dd1";
const makerNetColor = "#0b4f8a";
const takerPnlSeries = ["Before fees", "After fees"];
const takerPnlColors = {"Before fees": "#5FD0C2", "After fees": "#0A7B6C"};  // cumulative: light/dark teal
const makerPnlSeries = ["Before maker fees", "After maker fees"];
const makerPnlColors = {"Before maker fees": makerGrossColor, "After maker fees": makerNetColor};
const sportsSegmentSeries = ["Sports", "Non-sports"];
const sportsSegmentColors = {"Sports": "#1a9641", "Non-sports": "var(--accent-kalshi)"};
```

<details class="surface-card compact-details">
  <summary>How this is calculated</summary>
  <p>Gross P&L shows how settled taker bets performed before fees; net P&L subtracts the fees they paid. Maker P&L is the other side of those same trades. ROI is measured against the taker's entry cost (the yes price for yes bets, 100 minus the price for no bets), counting only the settled share of each day's stakes so it matches the settled-only P&L.</p>
</details>

```js
const takerVolumeByDate = new Map(takerVolumeDaily.map(d => [+d.date, d]));
const dailyWithTakerVolume = daily.map(d => {
  const n = takerVolumeByDate.get(+d.date) ?? {};
  return {
    ...d,
    notional_yes: n.notional_yes || 0,
    notional_no: n.notional_no || 0,
    notional_total: n.notional_total || 0
  };
});

// The KPI cards above the first chart follow that chart's brush (Cumulative Taker P&L).
const filteredDaily = dailyWithTakerVolume
  .filter(inDateRange(cumTakerRange))
  .sort((a, b) => a.date - b.date);

// pnl_gross/pnl_net/fees_taker cover SETTLED contracts only; notional_total covers every
// contract staked. Dividing one by the other flatters recent dates, where little has settled
// yet (all-time coverage ~95%, but the last 30 days are ~78% and the newest day under 10%).
// Scale each day's taker-side volume by that day's settled share so both sides match.
const settledStake = d => d.contracts_total ? (d.notional_total || 0) * (d.contracts_settled || 0) / d.contracts_total : 0;

const totals = {
  gross: d3.sum(filteredDaily, d => d.pnl_gross || 0),
  net: d3.sum(filteredDaily, d => d.pnl_net || 0),
  fees: d3.sum(filteredDaily, d => d.fees_taker || 0),
  takerVolume: d3.sum(filteredDaily, d => d.notional_total || 0),
  settledVolume: d3.sum(filteredDaily, settledStake),
  settled: d3.sum(filteredDaily, d => d.contracts_settled || 0),
  total: d3.sum(filteredDaily, d => d.contracts_total || 0)
};
totals.netPerFace = totals.settled ? totals.net / totals.settled * 100 : 0;
totals.feesPerFace = totals.settled ? totals.fees / totals.settled * 100 : 0;
totals.grossRoi = totals.settledVolume ? totals.gross / totals.settledVolume * 100 : 0;
totals.netRoi = totals.settledVolume ? totals.net / totals.settledVolume * 100 : 0;
totals.feeDragRoi = totals.settledVolume ? totals.fees / totals.settledVolume * 100 : 0;
totals.coverage = totals.total ? totals.settled / totals.total * 100 : 0;
```

```js
const filteredMakerDaily = makerDaily
  .filter(inDateRange(makerRange))
  .sort((a, b) => a.date - b.date);

const makerTotals = {
  gross: d3.sum(filteredMakerDaily, d => d.pnl_gross || 0),
  net: d3.sum(filteredMakerDaily, d => d.pnl_net || 0),
  fees: d3.sum(filteredMakerDaily, d => d.fees_maker || 0),
  settled: d3.sum(filteredMakerDaily, d => d.contracts_settled || 0)
};
```

<div class="kpi-grid">
  <div class="kpi-card" data-accent="negative">
    <div class="kpi-label">Net taker P&L</div>
    <div class="kpi-value" title="$${totals.net.toLocaleString()}">${fmtUSD(totals.net)}</div>
  </div>
  <div class="kpi-card" data-accent="warning">
    <div class="kpi-label">Taker fees paid</div>
    <div class="kpi-value" title="$${totals.fees.toLocaleString()}">${fmtUSD(totals.fees)}</div>
    <div class="kpi-meta">${fmtROI(totals.feeDragRoi)} of settled taker-side volume</div>
  </div>
  <div class="kpi-card" data-accent="secondary">
    <div class="kpi-label">Net ROI on taker cost</div>
    <div class="kpi-value">${fmtROI(totals.netRoi)}</div>
    <div class="kpi-meta" title="$${totals.settledVolume.toLocaleString()} settled taker-side volume, of $${totals.takerVolume.toLocaleString()} staked">${fmtUSD(totals.settledVolume)} settled taker-side volume · ${fmtPct(totals.coverage)} settled</div>
  </div>
  <div class="kpi-card" data-accent="kalshi">
    <div class="kpi-label">Settled coverage</div>
    <div class="kpi-value">${fmtPct(totals.coverage)}</div>
    <div class="kpi-meta" title="${totals.settled.toLocaleString()} settled contracts">${fmtCount(totals.settled)} settled contracts</div>
  </div>
</div>

```js
let runningGross = 0;
let runningNet = 0;
let runningTakerVolume = 0;
let runningSettledVolume = 0;
const cumulativeRows = filteredDaily.flatMap(d => {
  runningGross += d.pnl_gross || 0;
  runningNet += d.pnl_net || 0;
  runningTakerVolume += d.notional_total || 0;
  runningSettledVolume += settledStake(d);
  return [
    {date: d.date, series: "Before fees", value: runningGross, takerVolume: runningTakerVolume, settledVolume: runningSettledVolume},
    {date: d.date, series: "After fees", value: runningNet, takerVolume: runningTakerVolume, settledVolume: runningSettledVolume}
  ];
});

const cumulativeTip = Array.from(
  d3.rollup(
    cumulativeRows,
    rows => {
      const out = {date: rows[0].date};
      for (const row of rows) out[row.series] = row.value;
      out.takerVolume = rows[0].takerVolume;
      out.settledVolume = rows[0].settledVolume;
      out.netRoi = out.settledVolume ? out["After fees"] / out.settledVolume * 100 : 0;
      return out;
    },
    d => +d.date
  ),
  ([, value]) => value
).sort((a, b) => a.date - b.date);
```

<h2 id="cumulative-taker-p-and-l" tabindex="-1">Kalshi: cumulative taker P&amp;L</h2>

<p class="section-intro">The gap between the gross and net lines is fee drag. If both lines fall, takers are losing to outcomes before fees even enter the picture.</p>

```js
const cumTakerRange = view(dateBrush({data: daily, valueAccessor: d => d.contracts_total || 0, color: grossColor, width}));
```

<div class="plot-shell">

```js
Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: 340,
  marginLeft: 76,
  x: {type: "utc", label: null},
  y: {
    label: "Cumulative P&L (USD)",
    grid: true,
    tickFormat: d => fmtUSD(d)
  },
  color: {legend: true, domain: takerPnlSeries, range: takerPnlSeries.map(label => takerPnlColors[label])},
  marks: [
    Plot.lineY(cumulativeRows, {
      x: "date",
      y: "value",
      stroke: "series",
      strokeWidth: 2,
      curve: "monotone-x"
    }),
    Plot.ruleX(cumulativeTip, Plot.pointerX({x: "date", stroke: "currentColor", strokeOpacity: 0.25})),
    Plot.tip(cumulativeTip, Plot.pointerX({
      x: "date",
      title: d => `${fmtDate(d.date)}\nBefore fees: ${fmtUSD(d["Before fees"])} ($${d["Before fees"].toLocaleString()})\nAfter fees: ${fmtUSD(d["After fees"])} ($${d["After fees"].toLocaleString()})\nSettled taker-side volume: ${fmtUSD(d.settledVolume)} ($${d.settledVolume.toLocaleString()})\nNet ROI: ${fmtROI(d.netRoi)}`
    })),
    Plot.ruleY([0], {stroke: "currentColor", strokeOpacity: 0.35})
  ]
})
```

</div>

```js
let runningMakerGross = 0;
let runningMakerNet = 0;
const makerCumulativeRows = filteredMakerDaily.flatMap(d => {
  runningMakerGross += d.pnl_gross || 0;
  runningMakerNet += d.pnl_net || 0;
  return [
    {date: d.date, series: "Before maker fees", value: runningMakerGross, dailyGross: d.pnl_gross || 0, dailyNet: d.pnl_net || 0, fees: d.fees_maker || 0, contracts: d.contracts_settled || 0},
    {date: d.date, series: "After maker fees", value: runningMakerNet, dailyGross: d.pnl_gross || 0, dailyNet: d.pnl_net || 0, fees: d.fees_maker || 0, contracts: d.contracts_settled || 0}
  ];
});

const makerCumulativeTip = Array.from(
  d3.rollup(
    makerCumulativeRows,
    rows => {
      const out = {date: rows[0].date, dailyGross: rows[0].dailyGross, dailyNet: rows[0].dailyNet, fees: rows[0].fees, contracts: rows[0].contracts};
      for (const row of rows) out[row.series] = row.value;
      return out;
    },
    d => +d.date
  ),
  ([, value]) => value
).sort((a, b) => a.date - b.date);
```

<h2 id="cumulative-maker-p-and-l" tabindex="-1">Kalshi: cumulative maker P&amp;L</h2>

<p class="section-intro">Maker P&L is the other side of those same settled taker trades. The gap between the lines is maker fees, which only apply in maker-fee markets and changed from flat per-contract pricing to a price-curve fee in July 2025.</p>

<div class="instruction-line"><strong>Useful trick:</strong> the maker chart is the taker chart flipped around — a steep taker loss means the market-makers on the other side won big.</div>

```js
const makerRange = view(dateBrush({data: makerDaily, valueAccessor: d => d.contracts_settled || 0, color: makerGrossColor, width}));
```

<div class="kpi-grid compact-kpis">
  <div class="kpi-card" data-accent="kalshi">
    <div class="kpi-label">Net maker P&L</div>
    <div class="kpi-value" title="$${makerTotals.net.toLocaleString()}">${fmtUSD(makerTotals.net)}</div>
  </div>
  <div class="kpi-card" data-accent="warning">
    <div class="kpi-label">Maker fees paid</div>
    <div class="kpi-value" title="$${makerTotals.fees.toLocaleString()}">${fmtUSD(makerTotals.fees)}</div>
  </div>
  <div class="kpi-card" data-accent="secondary">
    <div class="kpi-label">Gross maker P&L</div>
    <div class="kpi-value" title="$${makerTotals.gross.toLocaleString()}">${fmtUSD(makerTotals.gross)}</div>
  </div>
</div>

<div class="plot-shell">

```js
Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: 320,
  marginLeft: 76,
  x: {type: "utc", label: null},
  y: {
    label: "Cumulative maker P&L (USD)",
    grid: true,
    tickFormat: d => fmtUSD(d)
  },
  color: {legend: true, domain: makerPnlSeries, range: makerPnlSeries.map(label => makerPnlColors[label])},
  marks: [
    Plot.lineY(makerCumulativeRows, {
      x: "date",
      y: "value",
      stroke: "series",
      strokeWidth: 2,
      curve: "monotone-x"
    }),
    Plot.ruleX(makerCumulativeTip, Plot.pointerX({x: "date", stroke: "currentColor", strokeOpacity: 0.25})),
    Plot.tip(makerCumulativeTip, Plot.pointerX({
      x: "date",
      title: d => `${fmtDate(d.date)}\nBefore maker fees: ${fmtUSD(d["Before maker fees"])} ($${d["Before maker fees"].toLocaleString()})\nAfter maker fees: ${fmtUSD(d["After maker fees"])} ($${d["After maker fees"].toLocaleString()})\nDaily gross maker P&L: ${fmtUSD(d.dailyGross)}\nDaily net maker P&L: ${fmtUSD(d.dailyNet)}\nMaker fees: ${fmtUSD(d.fees)}\nSettled contracts: ${fmtCount(d.contracts)} (${d.contracts.toLocaleString()})`
    })),
    Plot.ruleY([0], {stroke: "currentColor", strokeOpacity: 0.35})
  ]
})
```

</div>

```js
const dailyBars = dailyWithTakerVolume
  .filter(inDateRange(swingRange))
  .filter(d => (d.contracts_settled || 0) >= 25000)
  .map(d => ({
    ...d,
    netPerFace: d.contracts_settled ? d.pnl_net / d.contracts_settled * 100 : 0,
    settledVolume: settledStake(d),
    netRoi: settledStake(d) ? d.pnl_net / settledStake(d) * 100 : 0
  }));
```

<h2 id="daily-outcome-swings" tabindex="-1">Kalshi: daily taker P&amp;L and return</h2>

<p class="section-intro">Each day's net result for takers, colored by return on what they staked — so a big-dollar day isn't mistaken for a high-percentage one.</p>

```js
const swingRange = view(dateBrush({data: daily, valueAccessor: d => d.contracts_settled || 0, color: netColor, width}));
```

<div class="plot-shell">

```js
Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: 300,
  marginLeft: 76,
  x: {type: "utc", label: null},
  y: {label: "Daily net P&L (USD)", grid: true, tickFormat: d => fmtUSD(d)},
  color: {
    type: "diverging",
    scheme: "RdYlGn",
    domain: [-20, 20],
    label: "Net ROI on taker cost",
    legend: true
  },
  marks: [
    Plot.rectY(dailyBars, {
      x1: d => d.date,
      x2: d => new Date(d.date.getTime() + 864e5),
      y: "pnl_net",
      fill: d => Math.max(-20, Math.min(20, d.netRoi)),
      title: d => `${fmtDate(d.date)}\nNet taker P&L: ${fmtUSD(d.pnl_net)}\nGross: ${fmtUSD(d.pnl_gross)}\nFees: ${fmtUSD(d.fees_taker)}\nSettled taker-side volume: ${fmtUSD(d.settledVolume)}\nNet ROI: ${fmtROI(d.netRoi)}\nSettled contracts: ${fmtCount(d.contracts_settled)}`,
      tip: true
    }),
    Plot.ruleY([0])
  ]
})
```

</div>

```js
// calibration_three_way.csv carries the venue-wide outcome curve; its clustered
// sidecar supplies the contract-weighted price actually paid and the matching
// event-clustered uncertainty. Join on the producer's stable (group, price_bin)
// key, exactly as the cross-venue Accuracy & Outcomes page does.
const calibrationClusterByBin = new Map(
  calibrationClusters
    .filter(d => d.group === "ALL")
    .map(d => [+d.price_bin, d])
);
const MIN_CALIBRATION_EFFECTIVE_EVENTS = 30;
const calibrationRows = normalizeCalibration(
  calibrationCurve.filter(d => d.group === "ALL"),
  {
    bin: d => d.price_bin,
    width: () => 5,
    implied: d => {
      const c = calibrationClusterByBin.get(+d.price_bin);
      return c?.mean_price_chk == null ? null : +c.mean_price_chk / 100;
    },
    actual: d => {
      const c = calibrationClusterByBin.get(+d.price_bin);
      return c?.actual_win_rate_chk ?? d.actual_win_rate_wt;
    },
    // Below 30 effective events the clustered SE is itself unstable. Keep the
    // descriptive dot, but omit its whisker and every inference based on it.
    se: d => {
      const c = calibrationClusterByBin.get(+d.price_bin);
      return +(c?.n_effective ?? 0) >= MIN_CALIBRATION_EFFECTIVE_EVENTS
        ? c.se_calib_error
        : null;
    },
    contracts: d => calibrationClusterByBin.get(+d.price_bin)?.n_contracts_chk ?? d.n_contracts,
    trades: d => calibrationClusterByBin.get(+d.price_bin)?.n_trades ?? d.n_trades,
    events: d => calibrationClusterByBin.get(+d.price_bin)?.n_effective
  }
);
const calibrationSummary = calibrationVerdict(calibrationRows, {eventNoun: "effective events"});
```

<h2 id="price-calibration" tabindex="-1">Kalshi: taker calibration by price and category</h2>

<p class="section-intro">For contracts bought at each price, how often the taker's chosen side actually won. The x-axis is the contract-weighted price paid inside each 5&cent; band, not the band midpoint; the diagonal is perfect calibration.</p>

<div class="instruction-line">Bars are &plusmn;2 event-clustered standard errors, because thousands of trades on markets tied to one event do not create thousands of independent outcomes. Circle area follows the effective event count, not prints or contracts.</div>

<div class="plot-shell">

```js
if (calibrationRows.length) display(actualVsImplied({
  rows: calibrationRows,
  color: "var(--accent-kalshi)",
  width,
  eventNoun: "effective events"
}));
```

</div>

```js
if (!calibrationRows.length) display(html`<div class="instruction-line" style="border-left-color:var(--accent-warning)"><strong>The calibration sidecar is unavailable or does not match the curve.</strong> The chart is withheld rather than substituting bin midpoints for the prices traders actually paid.</div>`);
if (calibrationRows.length) display(html`<div class="instruction-line" style="border-left-color:var(--theme-foreground-muted)"><strong>${calibrationSummary.measurable} of ${calibrationSummary.bands}</strong> bands have enough independent outcomes for inference; <strong>${calibrationSummary.clearing}</strong> of those differ from perfect calibration by more than two clustered standard errors.${calibrationSummary.meanPaid == null ? "" : html` Across all markets, takers paid a mean <strong>${(100 * calibrationSummary.meanPaid).toFixed(2)}&cent;</strong> and their chosen side won <strong>${(100 * calibrationSummary.meanWon).toFixed(2)}%</strong> of the time over ${fmtCount(calibrationSummary.totalContracts)} contracts.`}</div>`);
```

```js
// ── Category classification: report_ticker -> cat, sport-by-sport instead of Kalshi's own
// coarse kalshi_category (see components/taker-categories.js, shared with taker.md).
const reportTickerToCat = buildReportTickerToCat(categoryLeaderboard);
```

<div class="control-strip">

```js
const pnlCatDetail = view(hashInput("pnlCatDetail", Inputs.radio(["General", "Detailed"], {value: hashGet("pnlCatDetail", "General"), label: "Categories"})));
```

</div>

```js
// Reclassify the per-ticker DAILY P&L into detailed categories once, then collapse to General if
// that's the active toggle. Shared by the leaderboard below (summed to all-time) and the Focus
// category detail section further down (kept at daily grain there).
const pnlByTickerCatDaily = pnlByTicker.map(d => {
  const detailCat = reportTickerToCat.get(d.report_ticker) || "Uncategorized";
  return {
    date: d.date,
    category: pnlCatDetail === "Detailed" ? detailCat : (TAKER_GENERAL_MAP[detailCat] || "Uncategorized"),
    pnl_gross: d.pnl_gross || 0,
    pnl_net: d.pnl_net || 0,
    fees_taker: d.fees_taker || 0,
    fees_maker: d.fees_maker || 0,
    contracts_settled: d.contracts_settled || 0
  };
});

const pnlSummaryByCat = new Map();
const [catFrom, catTo] = catPnlRange;
for (const d of pnlByTickerCatDaily) {
  if (d.date < catFrom || d.date > catTo) continue;
  if (!(d.contracts_settled > 0)) continue;
  const acc = pnlSummaryByCat.get(d.category) || {category: d.category, gross: 0, net: 0, fees: 0, feesMaker: 0, settled: 0, days: new Set()};
  acc.gross += d.pnl_gross;
  acc.net += d.pnl_net;
  acc.fees += d.fees_taker;
  acc.feesMaker += d.fees_maker;
  acc.settled += d.contracts_settled;
  acc.days.add(+d.date);
  pnlSummaryByCat.set(d.category, acc);
}

const categoryRows = Array.from(pnlSummaryByCat.values())
  .map(d => ({
    category: d.category,
    gross: d.gross,
    net: d.net,
    fees: d.fees,
    feesMaker: d.feesMaker,
    settled: d.settled,
    n_days: d.days.size,
    netPerFace: d.settled ? d.net / d.settled * 100 : 0
  }))
  .sort((a, b) => d3.ascending(a.net, b.net));

// Top by |net| — categoryRows is sorted ascending (most negative first), so a bare
// slice could never show a category where takers WON if one ever goes positive.
const categoryTop = [...categoryRows]
  .sort((a, b) => d3.descending(Math.abs(a.net), Math.abs(b.net)))
  .slice(0, pnlCatDetail === "Detailed" ? 15 : 7);
```

<h2 id="market-leaderboard" tabindex="-1">Kalshi: taker P&amp;L by market</h2>

<p class="section-intro">The individual settled markets — specific real-world events, not categories or recurring series — where takers made or lost the most money. Toggle to see the biggest taker wins (maker losses) or the biggest taker losses (maker wins).</p>

```js
// Join the P&L-ranked leaderboard onto market_leaderboard.csv's display enrichment by
// market_key. market_leaderboard.csv is capped at its own top-1000-by-volume, so some
// big-P&L-swing markets outside that cutoff won't have a match here - bestName/fmtWinner/
// fmtStrike (components/ticker-names.js) already degrade gracefully to the raw market_key
// in that case, same fallback categories.md itself depends on.
const marketLeaderboardByKey = new Map(marketLeaderboard.map(d => [d.market_key, d]));

const marketPnlRows = pnlByMarket
  .filter(d => d.contracts_settled > 0)
  .map(d => {
    const enrich = marketLeaderboardByKey.get(d.market_key) || {};
    const merged = {...enrich, ...d};
    return {
      market_key: d.market_key,
      display_name: bestName(merged),
      winner_display: fmtWinner(merged),
      market_date: parseMarketDateFromKey(d.market_key) || (enrich.last_trade_date ? new Date(enrich.last_trade_date) : null),
      taker_pnl_gross: d.taker_pnl_gross || 0,
      taker_pnl_net: d.taker_pnl_net || 0,
      maker_pnl_net: d.maker_pnl_net || 0,
      taker_roi_pct: d.notional_settled ? (d.taker_pnl_net / d.notional_settled * 100) : 0,
      contracts_settled: d.contracts_settled || 0
    };
  });
```

<div class="control-strip">

```js
const marketPnlDirection = view(hashInput("marketPnlDirection", Inputs.radio(
  ["Takers profited", "Makers profited"],
  {value: hashGet("marketPnlDirection", "Takers profited"), label: "Direction"}
)));
```

</div>

```js
// Maker P&L is defined as the exact mirror of taker P&L (same trades, other side), so
// filtering on taker_pnl_net's sign alone is sufficient - no need to check both columns.
const marketPnlFiltered = marketPnlRows
  .filter(d => marketPnlDirection === "Takers profited" ? d.taker_pnl_net > 0 : d.taker_pnl_net < 0)
  .sort((a, b) => marketPnlDirection === "Takers profited"
    ? d3.descending(a.taker_pnl_net, b.taker_pnl_net)
    : d3.ascending(a.taker_pnl_net, b.taker_pnl_net));
```

<div class="plot-shell">

```js
const marketPnlTop = marketPnlFiltered.slice(0, 15);
Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: marketPnlTop.length * 30 + 44,
  marginLeft: 240,
  x: {label: "Net taker P&L (USD)", grid: true, tickFormat: d => fmtUSD(d)},
  y: {label: null},
  marks: [
    Plot.barX(marketPnlTop, {
      x: "taker_pnl_net",
      y: d => d.display_name,
      fill: d => d.taker_pnl_net >= 0 ? positive : negative,
      sort: {y: "x"},
      title: d => `${d.display_name}\nTaker net: ${fmtUSD(d.taker_pnl_net)}\nTaker gross: ${fmtUSD(d.taker_pnl_gross)}\nMaker net: ${fmtUSD(d.maker_pnl_net)}\nTaker ROI: ${d.taker_roi_pct.toFixed(2)}%\nSettled contracts: ${fmtCount(d.contracts_settled)}\nWinner: ${d.winner_display}`,
      tip: true
    }),
    Plot.ruleX([0])
  ]
})
```

</div>

<p class="chart-note">Ranked by net taker P&L magnitude within the selected direction. Includes only markets settled since 2026-04-15 (the start of the current P&L data scope) — pre-2026 markets, including the 2024 election, have no P&L data to rank by and won't appear here.</p>

```js
const marketPnlSearch = view(Inputs.search(marketPnlFiltered, {placeholder: "Search markets..."}));
```

```js
display(html`<div class="table-embed-host" id="market-pnl-leaderboard-table">
${Inputs.table(marketPnlSearch, {
  columns: ["display_name", "market_date", "taker_pnl_gross", "taker_pnl_net", "maker_pnl_net", "taker_roi_pct", "contracts_settled", "winner_display"],
  header: {
    display_name: "Market",
    market_date: "Date",
    taker_pnl_gross: "Taker P&L (before fees)",
    taker_pnl_net: "Taker P&L (after fees)",
    maker_pnl_net: "Maker P&L (after fees)",
    taker_roi_pct: "Taker ROI (% of stakes)",
    contracts_settled: "Settled contracts",
    winner_display: "Winner"
  },
  format: {
    taker_pnl_gross: d => fmtUSD(d),
    taker_pnl_net: d => fmtUSD(d),
    maker_pnl_net: d => fmtUSD(d),
    taker_roi_pct: d => fmtROI(d),
    contracts_settled: d => fmtCount(d),
    market_date: d => d ? d.toLocaleDateString("en-US", {timeZone: "UTC"}) : "—",
    display_name: v => html`<div title=${v ?? ""}>${v}</div>`
  },
  align: {taker_pnl_gross: "right", taker_pnl_net: "right", maker_pnl_net: "right", taker_roi_pct: "right", contracts_settled: "right"},
  width: {display_name: 280, market_date: 90},
  rows: 15
})}
</div>`)
```

<h2 id="category-leaderboard" tabindex="-1">Kalshi: taker P&amp;L by category</h2>

<p class="section-intro">The categories where takers won or lost the most net dollars — sports broken out sport-by-sport rather than lumped into one Kalshi "Sports" bucket. Switch to Detailed for the sport-by-sport split.</p>

```js
// Over the per-ticker rows the leaderboard sums, so the brush spans exactly their dates.
const catPnlRange = view(dateBrush({data: pnlByTicker, valueAccessor: d => d.contracts_settled || 0, color: netColor, width}));
```

<div class="plot-shell">

```js
Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: categoryTop.length * 30 + 44,
  marginLeft: 170,
  x: {label: "Net taker P&L (USD)", grid: true, tickFormat: d => fmtUSD(d)},
  y: {label: null},
  marks: [
    Plot.barX(categoryTop, {
      x: "net",
      y: "category",
      fill: d => d.net >= 0 ? positive : negative,
      sort: {y: "x"},
      title: d => `${d.category}\nNet: ${fmtUSD(d.net)}\nGross: ${fmtUSD(d.gross)}\nTaker fees: ${fmtUSD(d.fees)}\nMaker fees: ${fmtUSD(d.feesMaker)}\nNet per $1 settled: ${d.netPerFace.toFixed(2)}c\nSettled contracts: ${fmtCount(d.settled)}`,
      tip: true
    }),
    Plot.ruleX([0])
  ]
})
```

</div>

<p class="chart-note">Includes only markets settled since 2026-04-15 (the start of the current P&L data scope) — pre-2026 markets, including the 2024 election, have no P&L data to rank by and won't appear here.</p>

<details class="surface-card compact-details secondary-section">
  <summary>Maker fee revenue by category</summary>
  <p>The other side of the same trades: which categories generate the most fee revenue from market-makers, not just takers. Maker-fee markets are a small subset of Kalshi's book, so most categories show little or nothing here even when taker activity is high.</p>

```js
const makerFeeTop = [...categoryRows]
  .filter(d => d.feesMaker > 0)
  .sort((a, b) => d3.descending(a.feesMaker, b.feesMaker))
  .slice(0, pnlCatDetail === "Detailed" ? 15 : 7);
```

<div class="plot-shell">

```js
Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: Math.max(makerFeeTop.length, 1) * 30 + 44,
  marginLeft: 170,
  x: {label: "Maker fees (USD)", grid: true, tickFormat: d => fmtUSD(d)},
  y: {label: null},
  marks: [
    Plot.barX(makerFeeTop, {
      x: "feesMaker",
      y: "category",
      fill: makerGrossColor,
      sort: {y: "x"},
      title: d => `${d.category}\nMaker fees: ${fmtUSD(d.feesMaker)}\nSettled contracts: ${fmtCount(d.settled)}`,
      tip: true
    }),
    Plot.ruleX([0])
  ]
})
```

</div>

<p class="chart-note">${makerFeeTop.length === 0 ? "No maker-fee revenue in any category for the current toggle." : `${makerFeeTop.length} of ${categoryRows.length} categories have maker-fee revenue.`}</p>

</details>

```js
const sportsRows = sportsDaily
  .filter(inDateRange(sportsPnlRange))
  .map(d => ({
    date: d.date,
    segment: String(d.is_sports).toLowerCase() === "true" ? "Sports" : "Non-sports",
    pnl_net: d.pnl_net || 0
  }))
  .sort((a, b) => a.date - b.date);

const sportsCumulative = [];
for (const segment of ["Sports", "Non-sports"]) {
  let running = 0;
  for (const row of sportsRows.filter(d => d.segment === segment)) {
    running += row.pnl_net;
    sportsCumulative.push({...row, cumulative: running});
  }
}
```

<details class="surface-card compact-details secondary-section">
  <summary>Sports vs non-sports detail</summary>
  <p>Optional split between the newer sports regime and the older non-sports book.</p>

```js
const sportsPnlRange = view(dateBrush({data: sportsDaily, valueAccessor: d => d.contracts_settled || 0, color: "var(--accent-kalshi)", width}));
```

<div class="plot-shell">

```js
Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: 280,
  marginLeft: 76,
  x: {type: "utc", label: null},
  y: {label: "Cumulative net P&L (USD)", grid: true, tickFormat: d => fmtUSD(d)},
  color: {legend: true, domain: sportsSegmentSeries, range: sportsSegmentSeries.map(label => sportsSegmentColors[label])},
  marks: [
    Plot.lineY(sportsCumulative, {
      x: "date",
      y: "cumulative",
      stroke: "segment",
      strokeWidth: 2,
      curve: "monotone-x"
    }),
    Plot.ruleY([0])
  ]
})
```

</div>

</details>

<details class="surface-card compact-details secondary-section">
  <summary>Focus category detail</summary>
  <p>Optional drill-in for whether one category's losses came from a steady grind or a few sharp settlement events.</p>

<div class="control-strip">

```js
const focusCategory = view(Inputs.select(categoryRows.map(d => d.category), {
  label: "Focus category",
  value: categoryRows[0]?.category
}));
```

</div>

```js
const focusRange = view(dateBrush({data: pnlByTicker, valueAccessor: d => d.contracts_settled || 0, color: netColor, width}));
```

```js
// pnlByTickerCatDaily (defined above, next to the leaderboard) already has every report_ticker
// reclassified into the active toggle's categories - sum across every one that lands in
// focusCategory (a General bucket like "Football" spans multiple report_tickers).
const focusRows = Array.from(
  d3.rollup(
    pnlByTickerCatDaily.filter(d => d.category === focusCategory && d.date >= focusRange[0] && d.date <= focusRange[1]),
    rows => ({
      pnl_net: d3.sum(rows, r => r.pnl_net),
      contracts_settled: d3.sum(rows, r => r.contracts_settled)
    }),
    d => +d.date
  ),
  ([t, v]) => ({date: new Date(t), ...v})
).sort((a, b) => a.date - b.date);

let focusRunning = 0;
const focusCumulative = focusRows.map(d => {
  focusRunning += d.pnl_net || 0;
  return {...d, cumulative: focusRunning, netPerFace: d.contracts_settled ? d.pnl_net / d.contracts_settled * 100 : 0};
});
```

<div class="plot-shell">

```js
Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: 260,
  marginLeft: 76,
  x: {type: "utc", label: null},
  y: {label: `${focusCategory} cumulative net P&L`, grid: true, tickFormat: d => fmtUSD(d)},
  marks: [
    Plot.lineY(focusCumulative, {
      x: "date",
      y: "cumulative",
      stroke: netColor,
      strokeWidth: 2,
      curve: "monotone-x"
    }),
    Plot.dot(focusCumulative.filter(d => Math.abs(d.netPerFace) >= 10), {
      x: "date",
      y: "cumulative",
      fill: d => d.netPerFace >= 0 ? positive : negative,
      r: 3,
      title: d => `${fmtDate(d.date)}\nDaily net: ${fmtUSD(d.pnl_net)}\nNet per $1 settled: ${d.netPerFace.toFixed(2)}c`,
      tip: true
    }),
    Plot.ruleY([0])
  ]
})
```

</div>

</details>

```js
display(html`<div class="table-embed-host" id="category-pnl-leaderboard-table">
${Inputs.table(categoryRows.map(d => ({
  Category: d.category,
  "Net taker P&L": fmtUSDWhole(d.net),
  "Gross taker P&L": fmtUSDWhole(d.gross),
  "Taker fees": fmtUSDWhole(d.fees),
  "Maker fees": fmtUSDWhole(d.feesMaker),
  "Settled contracts": Math.round(d.settled).toLocaleString(),
  "Net cents / $1 settled": d.netPerFace.toFixed(2),
  "Active days": d.n_days
})), {
  rows: 12
})}
</div>`)
```
