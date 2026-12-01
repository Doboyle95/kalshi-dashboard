---
title: Kalshi Volume
---

<div class="page-hero">
  <div class="page-eyebrow">Kalshi</div>
  <h1>Kalshi Volume</h1>
  <p class="page-lead">How much trading runs through Kalshi and what's driving it — daily volume, how many trades it takes to get there, and the split between sports, non-sports, and parlays.</p>
</div>

```js
const fmtCount = n => { const a = Math.abs(n ?? 0), s = n < 0 ? "-" : ""; return s + (a >= 1e9 ? (a/1e9).toFixed(2)+"B" : a >= 1e6 ? (a/1e6).toFixed(1)+"M" : a >= 1e3 ? (a/1e3).toFixed(0)+"k" : String(Math.round(a))); };
// Short axis format (no $ prefix): "400M" instead of "400,000,000"
const fmtAxisNum = n => { const a = Math.abs(n ?? 0), s = n < 0 ? "-" : ""; return s + (a >= 1e9 ? (a/1e9).toFixed(1)+"B" : a >= 1e6 ? Math.round(a/1e6)+"M" : a >= 1e3 ? Math.round(a/1e3)+"k" : String(a)); };
const fmtUSD   = n => n > 0 && n < 0.5 ? "<$1" : "$" + fmtCount(n);
const fmtUSDWhole = n => n > 0 && n < 0.5 ? "<$1" : "$" + Math.round(n).toLocaleString();
const fmtDate  = d => d?.toLocaleDateString("en-US", {month: "short", day: "numeric", year: "numeric", timeZone: "UTC"}) ?? "";
// is_partial in daily_overall.csv is the string "TRUE"/"FALSE" (uppercase) which
// d3.autoType does not coerce to boolean, so naive truthiness fails. Use explicit check.
const isPartial = d => d.is_partial === true || d.is_partial === "TRUE";
```

```js
import {createRemoteDataAttachment} from "./components/remote-data.js";
import {positionedVolumeEvents, volumeEventMarks} from "./components/volume-events.js";
import {askPageLink, fileUpdatedAt, fileUpdatedDay, freshnessPanel, latestDate} from "./components/freshness.js";
import {dateBrushFromUrl} from "./components/url-range.js";
import {embedNeeds} from "./components/near-view.js";
const DataAttachment = createRemoteDataAttachment(d3);
display(DataAttachment.marker);
```

```js
// Everything the charts need. Deliberately EXCLUDES daily_top_categories_fees.csv --
// see the cell below. Splitting the loader out of this cell is what lets the two run
// concurrently: both depend only on the DataAttachment cell above, so neither waits
// on the other.
// No await: each file is its own promise, which Framework awaits in every cell that reads it,
// so the daily charts draw from daily_overall.csv alone instead of after all six files.
// In an embed, the hourly and category files load only if the embedded section reads them.
const daily = DataAttachment("data/daily_overall.csv").csv({typed: true});
const sports = DataAttachment("data/daily_sports_vs_nonsports.csv").csv({typed: true});
const freshness = DataAttachment("data/freshness_manifest.json").json();
const hourly = embedNeeds(["trading-activity-today", "typical-trading-week"])
  .then(() => DataAttachment("data/trades_by_hour.csv").csv({typed: true}));
// The two ~21 MB category tables are functions, not cell values: a cell that mentioned them would
// wait for them. The freshness panel reads them (as before); the Sports-vs-non-sports chart reads
// them only in its Sports-only / Non-sports-only views (loadVolWide / loadFeeWide below).
const onceOnly = fn => { let p; return () => (p ??= fn()); };
const loadTopDaily = onceOnly(() => embedNeeds(["sports-vs-non-sports-volume"])
  .then(() => DataAttachment("data/daily_top_categories.csv").csv({typed: true})));
import {splitCategoryRows, splitFinanceCategory, ECONOMICS_COLOR, FINANCE_COLOR} from "./components/non-sports-categories.js";
const catLeaderboard = embedNeeds(["sports-vs-non-sports-volume"])
  .then(() => DataAttachment("data/category_leaderboard.csv").csv({typed: true})).then(splitCategoryRows);
```

```js
// daily_top_categories_fees.csv is 10.6 MB -- over HALF this page's ~20.4 MB payload --
// and only two things read it: the optional Fees metric view, and one freshness row.
// While it shared a cell with the loads above, no chart on the page could paint until
// it had fully landed, which is what put /volume at 10-20s to first chart and over the
// render probe's budget whenever the box was under load (2026-08-28 render_broken).
//
// Its OWN cell, depending only on the DataAttachment cell, so it is fetched in parallel
// and only its two consumers wait for it. Do NOT fold this back into the cell above.
const loadTopDailyFees = onceOnly(() => embedNeeds(["sports-vs-non-sports-volume"])
  .then(() => DataAttachment("data/daily_top_categories_fees.csv").csv({typed: true})));
```

```js
const [topDaily, topDailyFees] = await Promise.all([loadTopDaily(), loadTopDailyFees()]);
display(freshnessPanel({
  items: [
    {label: "Daily volume", date: latestDate(daily), updatedAt: fileUpdatedAt(freshness, "daily_overall.csv"), meta: "Can be within 15 minutes locally when the collector is running"},
    {label: "Trades by hour", date: latestDate(hourly), updatedAt: fileUpdatedAt(freshness, "trades_by_hour.csv"), meta: "Current-day pulse in Eastern Time"},
    {label: "Sports split", date: latestDate(sports), updatedAt: fileUpdatedAt(freshness, "daily_sports_vs_nonsports.csv"), meta: "Can be within 15 minutes locally after near-live refresh"},
    {label: "Tracked category volume", date: latestDate(topDaily), updatedAt: fileUpdatedAt(freshness, "daily_top_categories.csv"), meta: "Can be within 15 minutes locally after near-live refresh"},
    {label: "Tracked category fees", date: latestDate(topDailyFees), updatedAt: fileUpdatedAt(freshness, "daily_top_categories_fees.csv"), meta: "Trade-date fee allocation; daily refresh"}
  ],
  note: "Today may be partial while the local raw API collector is still running. Public GitHub Pages only updates after synced CSVs are pushed."
}));
display(askPageLink({
  question: "Explain the latest Kalshi volume trend, including trade count, sports share, and any recent category mix changes.",
  context: "Kalshi Volume page using daily_overall.csv, daily_sports_vs_nonsports.csv, daily_top_categories.csv, and daily_top_categories_fees.csv."
}));
```

```js
// All-time KPIs (not filtered by date range)
const totalContracts = d3.sum(daily, d => d.contracts_total);
const peakDay = daily.reduce((best, d) => d.contracts_total > best.contracts_total ? d : best, daily[0]);
```

<div class="kpi-grid">
  <div class="kpi-card" data-accent="kalshi">
    <div class="kpi-label">All-time volume</div>
    <div class="kpi-value" title="${(totalContracts ?? 0).toLocaleString()} contracts">${fmtCount(totalContracts)}</div>
    <div class="kpi-meta">contracts</div>
  </div>
  <div class="kpi-card" data-accent="warning">
    <div class="kpi-label">Peak single day</div>
    <div class="kpi-value" title="${(peakDay?.contracts_total ?? 0).toLocaleString()} contracts">${fmtCount(peakDay?.contracts_total)}</div>
    <div class="kpi-meta">${fmtDate(peakDay?.date)} · contracts</div>
  </div>
</div>

<details class="surface-card compact-details">
  <summary>How this is calculated</summary>
  <p>Volume and trade count are summed straight from Kalshi's trade records. The sports/non-sports/parlay split and the category views map each market to a bucket, with unmapped markets kept in "Other" so nothing gets double-counted. Trend lines are trailing 7-day averages.</p>
</details>

```js
// Reusable mini-brush factory. Returns an SVG node whose .value = [startDate, endDate].
// Each chart calls view(makeDateBrush(...)) independently.
// `rows` defaults to `daily` because three of the four callers brush the daily-volume
// table. The fourth is open interest, which lives in kalshi_oi_daily.csv -- it passed an
// accessor for total_oi_contracts while the body read `daily`, a table with no such
// column, so every y was undefined, yMax fell back to 1 and the sparkline path was all
// NaN: an empty grey box over an x-domain years wider than open interest has data for.
function makeDateBrush(yAcc = d => d.contracts_total, color = "var(--accent-kalshi)", rows = daily) {
  const h = 60, mt = 4, mb = 20, ml = 8, mr = 8;
  const w = width;
  const x = d3.scaleUtc().domain(d3.extent(rows, d => d.date)).range([ml, w - mr]);
  const yMax = d3.max(rows, yAcc) || 1;
  const y = d3.scaleLinear().domain([0, yMax]).range([h - mb, mt]);

  const svg = d3.create("svg")
    .attr("width", w).attr("height", h)
    .style("display", "block")
    .style("background", "var(--theme-background-alt)")
    .style("border", "1px solid var(--card-border)")
    .style("border-radius", "4px")
    .style("margin-bottom", "1.5rem");

  svg.append("path")
    .datum(rows)
    .attr("fill", color).attr("fill-opacity", 0.2)
    .attr("d", d3.area()
      .x(d => x(d.date)).y0(h - mb).y1(d => y(yAcc(d)))
      .curve(d3.curveBasis));

  svg.append("g")
    .attr("transform", `translate(0,${h - mb})`)
    .call(d3.axisBottom(x).ticks(d3.timeYear.every(1)).tickFormat(d3.timeFormat("%Y")).tickSizeOuter(0))
    .call(g => g.select(".domain").attr("stroke", "#ccc"))
    .call(g => g.selectAll("text").style("font-size", "10px").attr("fill", "#888"));

  const brush = d3.brushX()
    .extent([[ml, mt], [w - mr, h - mb]])
    .on("brush end", event => {
      if (!event.sourceEvent) return;
      if (!event.selection) {
        // Clearing the brush (a bare click) now means "show everything": reset to
        // the full domain and redraw the selection so the visuals match the filter.
        svg.property("value", x.domain());
        brushG.call(brush.move, x.domain().map(x));   // programmatic move — guarded above, no re-fire
        svg.dispatch("input");
        return;
      }
      svg.property("value", event.selection.map(x.invert)); svg.dispatch("input");
    });

  const brushG = svg.append("g").attr("class", "brush");
  brushG.call(brush);
  svg.selectAll(".handle").style("fill", color).style("fill-opacity", 0.8);
  // Opens on the newest 365 days of `rows` (defaultWindow), or on the URL's window.
  return dateBrushFromUrl(svg.node(), {x, brush, brushG});
}
```

```js
function rollingMean7By(rows, valueAcc) {
  const sorted = [...rows].sort((a, b) => a.date - b.date);
  return sorted.map((d, i) => ({
    date: d.date,
    ma: d3.mean(sorted.slice(Math.max(0, i - 6), i + 1), valueAcc)
  })).filter((_, i) => i >= 6);
}
```

```js
const VOLUME_EVENTS = [
  {date: new Date("2024-11-05"), label: "Election Day '24", tier: 0},
  {date: new Date("2025-01-23"), label: "Sports launch", tier: 1},
  {date: new Date("2025-03-20"), label: "March Madness '25", tier: 2},
  {date: new Date("2025-09-07"), label: "NFL season '25", tier: 1},
  {date: new Date("2025-09-27"), label: "Parlays launch", tier: 2},
  {date: new Date("2026-02-08"), label: "Super Bowl LX", tier: 1},
  {date: new Date("2026-03-19"), label: "March Madness '26", tier: 2},
  // Dates below are approximate / pending Daniel's confirmation.
  // NBA Finals Game 1 date is NOT officially fixed yet (~2026-06-04 estimate).
  {date: new Date("2026-06-04"), label: "NBA Finals '26", tier: 1},
  {date: new Date("2026-06-11"), label: "World Cup '26", tier: 0}
];

```

```js
// Shared wide-category mapping (no date dependency)
const volWideMap = {
  KXNFLGAME: "Football", KXNFLSPREAD: "Football", KXNFLTOTAL: "Football",
  KXNCAAFGAME: "Football", KXNCAAFSPREAD: "Football", KXNCAAFTOTAL: "Football",
  KXSB: "Football",
  KXNBAGAME: "Basketball", KXNBASPREAD: "Basketball", KXNBATOTAL: "Basketball", KXNBA: "Basketball",
  KXNCAAMBGAME: "Basketball", KXNCAAMBSPREAD: "Basketball", KXNCAAMBTOTAL: "Basketball",
  KXMARMAD: "Basketball", KXNCAAWBGAME: "Basketball",
  KXMLBGAME: "Baseball", KXMLBSPREAD: "Baseball",
  KXNHLGAME: "Other sports",
  KXPGATOUR: "Golf",
  KXATPMATCH: "Tennis", KXATPCHALLENGERMATCH: "Tennis", KXWTAMATCH: "Tennis", KXWTACHALLENGERMATCH: "Tennis",
  KXEPLGAME: "Soccer", KXUCLGAME: "Soccer", KXLALIGAGAME: "Soccer",
  KXBTCD: "Crypto", KXBTC15M: "Crypto",
  PRES: "Politics", KXFEDCHAIRNOM: "Politics", KXTRUMPMENTION: "Politics",
  KXFEDDECISION: "Finance", KXINXU: "Finance", ECMOV: "Finance",
  KXFIRSTSUPERBOWLSONG: "Entertainment", KXSUPERBOWLAD: "Entertainment",
  KXPERFORMSUPERBOWLB: "Entertainment", KXSBGUESTS: "Entertainment",
  KXSBADS: "Entertainment", KXHALFTIMESHOW: "Entertainment",
  KXSBPERFORM: "Entertainment", KXSUPERBOWLHEADLINE: "Entertainment",
  KXSBADAPPEARANCES: "Entertainment", KXSBVIEWER: "Entertainment",
  KXSBMENTION: "Entertainment", KXSBSETLISTS: "Entertainment",
  KXHIGHNY: "Weather", KXHIGHLAX: "Weather", KXHIGHMIA: "Weather",
  KXHIGHCHI: "Weather", KXHIGHAUS: "Weather",
  KXMVECROSSCATEGORY: "_skip", KXMVESPORTSMULTIGAMEEXTENDED: "_skip"
};

// Per-report_ticker wide-category classification (same source of truth as
// categories.md's classByReportTicker/wide_cat) -- preferred over the hand-listed
// volWideMap above, which only ever covered 3 soccer series (EPL/UCL/LaLiga game);
// every other league (Bundesliga, Serie A, Ligue 1, MLS, World Cup, ...) silently
// fell into the "Other sports" residual below. volWideMap stays as a fallback for
// any report_ticker not yet in the leaderboard CSV.
const NORMALIZE_WIDE_CAT = {"NFL": "Football", "College Football": "Football", "NBA": "Basketball", "College Basketball": "Basketball"};
const wideCatByReportTicker = new Map(
  catLeaderboard
    .filter(d => d.report_ticker && (d.wide_cat || d.cat))
    .map(d => [d.report_ticker, d.wide_cat || NORMALIZE_WIDE_CAT[d.cat] || d.cat])
);

// A day's groups, and [column, group] for every ticker column of a file that lands in one,
// worked out once per file. volWideDaily and feeWideDaily used to look up the group of every
// cell of every day (Object.entries per row) plus run a sports.find() per day: ~4.0 s of main
// thread for the pair (CPU profile, 2026-10-01). The columns keep the rows' own key order, so
// each group adds its values in the same order as before and the totals are bit-identical.
const newVolGroups = () => ({Football:0, Basketball:0, Baseball:0, Golf:0, Tennis:0, Soccer:0,
                             Crypto:0, Politics:0, Finance:0, Economics:0, Entertainment:0, Weather:0});
function volColumnGroups(rows) {
  return Object.keys(rows[0] ?? {})
    .filter(cat => cat !== "date")
    .map(cat => [cat, wideCatByReportTicker.get(cat) || splitFinanceCategory(cat, volWideMap[cat])])
    .filter(([, wg]) => wg && wg !== "_skip" && newVolGroups()[wg] !== undefined);
}
// The FIRST sports row per day, which is what sports.find() returned; a NaN date never matched.
const sportsByDate = new Map();
for (const s of sports) if (!Number.isNaN(+s.date) && !sportsByDate.has(+s.date)) sportsByDate.set(+s.date, s);

const loadVolWide = onceOnly(async () => {
const topDaily = await loadTopDaily();
const volColumns = volColumnGroups(topDaily);
return topDaily.map(row => {
  const sp = sportsByDate.get(+row.date) || {};
  const groups = newVolGroups();
  for (const [cat, wg] of volColumns) groups[wg] += +row[cat] || 0;
  const parlay       = +sp.contracts_parlay              || 0;
  const totSports    = +sp.contracts_sports_nonparlay    || 0;
  const totNonSports = +sp.contracts_nonsports           || 0;
  // No regime detection any more. contracts_sports_nonparlay is disjoint from
  // contracts_parlay by construction (the producers build it with `& !is_parlay`),
  // and that holds on all 1,880 rows of the current file, so nothing has to be
  // subtracted here. The old `shareSum > 1.01` test existed only because the
  // unsuffixed contracts_sports did not say whether parlay was inside it.
  const knownSports    = groups.Football + groups.Basketball + groups.Baseball + groups.Golf + groups.Tennis + groups.Soccer;
  const knownNonSports = groups.Crypto + groups.Politics + groups.Finance + groups.Economics + groups.Entertainment + groups.Weather;
  return {
    date: row.date, ...groups, Parlay: parlay,
    "Other sports":     Math.max(0, totSports - knownSports),
    "Other non-sports": Math.max(0, totNonSports - knownNonSports)
  };
});
});

// daily_sports_vs_nonsports.csv builds fees_sports/fees_nonsports with parlay tickets
// excluded and carries no fees_parlay, so parlay fees are the residual against
// daily_overall.fees_total. Define the helper in this upstream cell: feeWideDaily needs it,
// and defining it later beside tidySports creates an Observable dependency cycle
// (feeWideDaily -> parlayFeesFor -> feeWideDaily).
const feesTotalByDate = new Map((daily ?? []).map(d => [+d.date, +d.fees_total || 0]));
const parlayFeesFor = sp =>
  Math.max(0, (feesTotalByDate.get(+sp?.date) ?? 0) - (+sp?.fees_sports_nonparlay || 0) - (+sp?.fees_nonsports || 0));

// Fee-side twin of volWideDaily. The old chart allocated each day's broad sports and
// non-sports fee totals pro rata by contracts, forcing every category to have the same
// fee per contract. These are the fees actually reported for each ticker; residual bands
// preserve reconciliation with the broad daily split and the parlay residual below.
const loadFeeWide = onceOnly(async () => {
const topDailyFees = await loadTopDailyFees();
const feeColumns = volColumnGroups(topDailyFees);
// Keep complete dates before the per-market fee file's local update date. Also include the
// newest partial daily-total row when the per-market file has reached that date, so the Fees view
// includes today's fee revenue so far without pretending it is a full day.
const feeFileDay = fileUpdatedDay(freshness, "daily_top_categories_fees.csv") ?? latestDate(topDailyFees);
const newestPartialFeeRow = daily.filter(isPartial).reduce(
  (latest, row) => !latest || row.date > latest.date ? row : latest,
  null
);
const feeChartDays = new Set(daily.filter(d =>
  (!isPartial(d) && d.date < feeFileDay) ||
  (d === newestPartialFeeRow && d.date <= feeFileDay)
).map(d => +d.date));
const rows = topDailyFees.filter(row => feeChartDays.has(+row.date)).map(row => {
  const sp = sportsByDate.get(+row.date) || {};
  const groups = newVolGroups();
  for (const [cat, wg] of feeColumns) groups[wg] += +row[cat] || 0;
  const knownSports = groups.Football + groups.Basketball + groups.Baseball + groups.Golf + groups.Tennis + groups.Soccer;
  const knownNonSports = groups.Crypto + groups.Politics + groups.Finance + groups.Economics + groups.Entertainment + groups.Weather;
  return {
    date: row.date, ...groups, Parlay: parlayFeesFor(sp),
    "Other sports": Math.max(0, (+sp.fees_sports_nonparlay || 0) - knownSports),
    "Other non-sports": Math.max(0, (+sp.fees_nonsports || 0) - knownNonSports)
  };
});
return {rows, feeChartDays};
});
```

<h2 id="daily-volume" tabindex="-1">Kalshi: daily volume (contracts)</h2>

<p class="section-intro">Kalshi's daily trading volume, with a 7-day trend line. Flip on event markers to line the spikes up with the days that caused them.</p>

```js
const dr1 = view(makeDateBrush());
```

<div class="instruction-line"><strong>Useful trick:</strong> widen the brush to the early years and switch to <em>Log</em> scale — it makes Kalshi's pre-2025 growth readable without burying the recent spike.</div>

```js
const [s1, e1] = dr1;
const fd1 = daily.filter(d => d.date >= s1 && d.date <= e1);

const maxContracts = d3.max(fd1, d => d.contracts_total) || 1;
const milestones = positionedVolumeEvents(VOLUME_EVENTS, s1, e1, maxContracts);
```

<div class="plot-shell">

```js
Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: 380,
  marginLeft: 70,
  x: {type: "utc", label: null},
  y: {type: yScaleType === "Log" ? "log" : "linear", label: "Volume (contracts)", grid: true, tickFormat: d => fmtAxisNum(d)},
  marks: [
    Plot.rectY(fd1, {
      x1: d => d.date,
      x2: d => new Date(d.date.getTime() + 864e5),
      y: d => d.contracts_total || 0,
      fill: d => isPartial(d) ? "#7ed8cf" : "var(--accent-kalshi)",
      fillOpacity: d => isPartial(d) ? 0.55 : 0.95
    }),
    Plot.lineY(fd1.filter(d => d.ma7_contracts != null && !isPartial(d)), {
      x: "date", y: "ma7_contracts",
      stroke: "#e15759", strokeWidth: 2, curve: "monotone-x"
    }),
    ...((() => {
      const lastComplete = fd1.filter(d => !isPartial(d) && d.ma7_contracts != null).at(-1);
      const todayRow = fd1.find(d => isPartial(d));
      if (!lastComplete || !todayRow || todayRow.ma7_contracts == null) return [];
      return [
        Plot.lineY([lastComplete, todayRow], {
          x: "date", y: "ma7_contracts",
          stroke: "#e15759", strokeWidth: 2, strokeDasharray: "5,3", curve: "monotone-x"
        }),
        Plot.dot([todayRow], {
          x: "date", y: d => d.contracts_total,
          fill: "#ff8c00", r: 4, stroke: "var(--theme-background)", strokeWidth: 1.5
        })
      ];
    })()),
    Plot.ruleX(fd1, Plot.pointerX({x: "date", stroke: "currentColor", strokeOpacity: 0.2})),
    Plot.tip(fd1, Plot.pointerX({
      x: "date",
      title: d => [
        fmtDate(d.date),
        isPartial(d) ? "Partial day — updating live" : null,
        `Daily: ${fmtCount(d.contracts_total||0)} contracts (${(d.contracts_total||0).toLocaleString()})`,
        `Fees: ${fmtUSD(d.fees_total||0)}`,
        d.ma7_contracts != null ? `7-day avg: ${fmtCount(Math.round(d.ma7_contracts))} contracts` : null
      ].filter(Boolean).join("\n")
    })),
    ...(volumeEventMode === "On" ? volumeEventMarks(Plot, milestones) : []),
    ...(yScaleType === "Log" ? [] : [Plot.ruleY([0])])
  ]
})
```

</div>

<div class="control-strip">

```js
const yScaleType = view(Inputs.radio(["Linear", "Log"], {value: "Linear", label: "Scale"}));
```

</div>

<div class="inline-legend">
  <span class="legend-chip is-active"><span style="display:inline-block;width:10px;height:10px;border-radius:999px;background:var(--accent-kalshi)"></span>Daily bars</span>
  <span class="legend-chip is-active"><span style="display:inline-block;width:16px;height:0;border-top:2px solid #e15759"></span>7-day average</span>
  <span class="legend-chip is-active"><span style="display:inline-block;width:10px;height:10px;border-radius:999px;background:#ff8c00"></span>Today (partial)</span>
  <span class="legend-chip is-active annotation-key">Event overlay</span>
</div>

<h2 id="daily-trade-count" tabindex="-1">Kalshi: daily trade count</h2>

<p class="section-intro">How many individual trades it took — a read on whether the action is coming from a crowd or a few big players.</p>

<div class="instruction-line"><strong>Useful trick:</strong> compare the same date here and on the volume chart — if the dollars jumped more than the trades, that day was a few big tickets, not a crowd.</div>

```js
const drTrades = view(makeDateBrush(d => d.trades || 0, "#f28e2b"));
```

```js
const [sTrades, eTrades] = drTrades;
const tradeDaily = daily.filter(d => d.date >= sTrades && d.date <= eTrades);
const tradeMA = rollingMean7By(tradeDaily, d => d.trades || 0);
const maxTrades = d3.max(tradeDaily, d => d.trades || 0) || 1;
const tradeMilestones = positionedVolumeEvents(VOLUME_EVENTS, sTrades, eTrades, maxTrades);
```

<div class="plot-shell">

```js
Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: 340,
  marginLeft: 70,
  x: {type: "utc", label: null},
  y: {label: "Trades", grid: true, tickFormat: d => fmtCount(d)},
  marks: [
    Plot.rectY(tradeDaily, {
      x1: d => d.date,
      x2: d => new Date(d.date.getTime() + 864e5),
      y: d => d.trades || 0,
      fill: "#f28e2b", fillOpacity: 0.65
    }),
    Plot.lineY(tradeMA, {
      x: "date", y: "ma",
      stroke: "#8c564b", strokeWidth: 2, curve: "monotone-x"
    }),
    Plot.ruleX(tradeDaily, Plot.pointerX({x: "date", stroke: "currentColor", strokeOpacity: 0.2})),
    Plot.tip(tradeDaily, Plot.pointerX({
      x: "date",
      title: d => [
        fmtDate(d.date),
        `Trades: ${(d.trades || 0).toLocaleString()}`,
        `Volume: ${fmtCount(d.contracts_total || 0)} contracts`,
        `Contracts per trade: ${((d.contracts_total || 0) / Math.max(1, d.trades || 0)).toFixed(1)}`
      ].join("\n")
    })),
    ...(volumeEventMode === "On" ? volumeEventMarks(Plot, tradeMilestones) : []),
    Plot.ruleY([0])
  ]
})
```

</div>

<div class="inline-legend">
  <span class="legend-chip is-active"><span style="display:inline-block;width:10px;height:10px;border-radius:999px;background:#f28e2b"></span>Daily trades</span>
  <span class="legend-chip is-active"><span style="display:inline-block;width:16px;height:0;border-top:2px solid #8c564b"></span>7-day average</span>
  <span class="legend-chip is-active annotation-key">Event overlay</span>
</div>

<div class="control-strip">

```js
const volumeEventMode = view(Inputs.radio(["On", "Off"], {
  label: "Show event markers on time-series charts",
  value: "On"
}));
```

</div>

<h2 id="sports-vs-non-sports-volume" tabindex="-1">Kalshi: sports vs non-sports volume</h2>

<p class="section-intro">In Fees mode, the newest partial trade date is shown as today's running total when both fee inputs contain it.</p>

<p class="section-intro">What's driving the volume — sports, non-sports, and parlays. Switch to a sports-only or non-sports-only view to see the categories inside each.</p>

<div class="instruction-line"><strong>Useful trick:</strong> flip the metric to <em>Fees</em> after you spot a shift — sports and non-sports earn Kalshi very different amounts per contract.</div>

```js
const dr2 = view(makeDateBrush());
```

```js
const [s2, e2] = dr2;
const fd2 = daily.filter(d => d.date >= s2 && d.date <= e2);
const fs2 = sports.filter(d => d.date >= s2 && d.date <= e2);

const sportsOrder    = ["Other sports", "Soccer", "Golf", "Tennis", "Baseball", "Basketball", "Football", "Parlay"];
const nonSportsOrder = ["Other non-sports", "Weather", "Entertainment", "Economics", "Finance", "Politics", "Crypto"];

const tidySports = await (async () => {
  // The default stacked view reads daily + sports only. The wide tables (and the ~21 MB behind them)
  // are built only for the two category views.
  const wideNeeded = sportsView === "Sports only" || sportsView === "Non-sports only";
  const volWideDaily = wideNeeded ? await loadVolWide() : [];
  const feeWide = wideNeeded && sportsMetric === "Fees" ? await loadFeeWide() : null;
  const feeWideDaily = feeWide?.rows ?? [];
  // Fees by category stop where feeWideDaily does; on a later day every category but Parlay would read 0.
  const fd2Cat = feeWide ? fd2.filter(d => feeWide.feeChartDays.has(+d.date)) : fd2;
  return sportsView === "Sports only"
    ? fd2Cat.flatMap(d => {
        const w  = volWideDaily.find(r => +r.date === +d.date) || {};
        const fw = feeWideDaily.find(r => +r.date === +d.date) || {};
        const sp = fs2.find(r => +r.date === +d.date) || {};
        const parlayFees2 = parlayFeesFor(sp);
        return sportsOrder.map(g => ({
          date: d.date, category: g,
          value: sportsMetric !== "Fees" ? (w[g] || 0)
            : g === "Parlay" ? parlayFees2
            : (fw[g] || 0)
        }));
      })
  : sportsView === "Non-sports only"
    ? fd2Cat.flatMap(d => {
        const w  = volWideDaily.find(r => +r.date === +d.date) || {};
        const fw = feeWideDaily.find(r => +r.date === +d.date) || {};
        return nonSportsOrder.map(g => ({
          date: d.date, category: g,
          value: sportsMetric === "Fees" ? (fw[g] || 0) : (w[g] || 0)
        }));
      })
  : fs2.flatMap(d => {
      // The three bands are disjoint by construction, so they reconcile to
      // daily_overall.contracts_total with no adjustment. The old share-sum regime
      // test is gone: it only existed because the unsuffixed contracts_sports did
      // not say whether parlay was counted inside it.
      return [
        {date: d.date, category: "Non-sports", value: sportsMetric === "Fees" ? (+d.fees_nonsports || 0) : (+d.contracts_nonsports || 0)},
        {date: d.date, category: "Sports (excl. parlays)", value: sportsMetric === "Fees" ? (+d.fees_sports_nonparlay || 0) : (+d.contracts_sports_nonparlay || 0)},
        {date: d.date, category: "Parlay",     value: sportsMetric === "Fees" ? parlayFeesFor(d) : (+d.contracts_parlay || 0)}
      ];
    });
})();

const subOrder =
  sportsView === "Sports only"    ? sportsOrder
  : sportsView === "Non-sports only" ? nonSportsOrder
  : ["Non-sports", "Sports (excl. parlays)", "Parlay"];

const useTableau = sportsView !== "Both (stacked)";

function rollingMean7(rows, valueKey) {
  const sorted = [...rows].sort((a, b) => a.date - b.date);
  const byDate = d3.rollup(sorted, v => d3.sum(v, d => d[valueKey]), d => +d.date);
  const dates  = [...byDate.keys()].sort((a,b) => a-b);
  return dates.map((t, i) => {
    const slice = dates.slice(Math.max(0, i-6), i+1).map(k => byDate.get(k));
    return {date: new Date(t), ma: d3.mean(slice)};
  }).filter((_, i) => i >= 6);
}
const sportsMA = useTableau ? rollingMean7(tidySports, "value") : [];

// Wide-format tip data: one row per date carrying every stacked category's
// value. Plot.tip + Plot.pointerX on a stacked area needs this shape because
// the bare `title:` channel inside areaY renders one SVG <title> per area
// path and produces no usable tooltip on a stacked layout.
const sportsTipData = (() => {
  const m = new Map();
  for (const r of tidySports) {
    const k = +r.date;
    if (!m.has(k)) m.set(k, {date: r.date});
    m.get(k)[r.category] = r.value;
  }
  return [...m.values()].sort((a, b) => +a.date - +b.date);
})();
```

```js
Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: 280,
  marginLeft: 70,
  x: {type: "utc", label: null},
  y: {label: sportsMetric === "Fees" ? "Fees ($)" : "Volume (contracts)", grid: true, tickFormat: d => fmtAxisNum(d)},
  color: useTableau
    ? {legend: true, columns: 4, domain: subOrder, range: subOrder.map((category, i) => category === "Finance" ? FINANCE_COLOR : category === "Economics" ? ECONOMICS_COLOR : d3.schemeTableau10[i % 10])}
    : {legend: true, domain: ["Non-sports", "Sports (excl. parlays)", "Parlay"], range: ["#5b8def", "#1a9641", "#74c476"]},  // Non-sports = distinct blue; sports + Parlay = one green family (parlays are sports-dominated)
  marks: [
    Plot.areaY(tidySports, {
      x: "date", y: "value", fill: "category",
      order: subOrder, curve: "monotone-x", fillOpacity: 0.85
    }),
    Plot.ruleX(sportsTipData, Plot.pointerX({x: "date", stroke: "currentColor", strokeOpacity: 0.2})),
    Plot.tip(sportsTipData, Plot.pointerX({
      x: "date",
      title: d => [fmtDate(d.date), ...subOrder.map(c => (d[c] || 0) > 0 ? `${c}: ${sportsMetric === "Fees" ? fmtUSD(d[c]) : fmtCount(d[c]) + " contracts (" + Math.round(d[c]).toLocaleString() + ")"}` : null).filter(Boolean)].join("\n")
    })),
    ...(useTableau ? [Plot.lineY(sportsMA, {
      x: "date", y: "ma",
      stroke: "var(--theme-foreground)", strokeWidth: 1.8, strokeDasharray: "4,2",
      curve: "monotone-x",
      tip: true,
      title: d => `7-day avg: ${sportsMetric === "Fees"
        ? fmtUSDWhole(d.ma||0)
        : fmtCount(Math.round(d.ma||0)) + " contracts"}`
    })] : []),
    Plot.ruleY([0])
  ]
})
```

<div class="control-strip">

```js
const sportsView = view(Inputs.radio(["Both (stacked)", "Sports only", "Non-sports only"], {
  value: "Both (stacked)",
  label: "View"
}));
const sportsMetric = view(Inputs.radio(["Volume", "Fees"], {value: "Volume", label: "Metric"}));
```

</div>

<h2 id="trading-activity-today" tabindex="-1">Kalshi: trading activity today, by hour</h2>

<p class="section-intro">Contracts by hour (Eastern Time) on the latest day in the feed, split into sports, parlays, and non-sports. The faded bar is still counting.</p>

```js
const isPartialHour = d => d.is_partial === true || d.is_partial === "TRUE";
const hourlyToday = (() => {
  const latest = d3.max(hourly, d => d.date);
  return hourly.filter(d => +d.date === +latest).sort((a, b) => a.hour_et - b.hour_et);
})();
const hourlyLong = hourlyToday.flatMap(d => [
  {hour_et: d.hour_et, group: "Non-sports", contracts: d.contracts_nonsports, partial: isPartialHour(d)},
  {hour_et: d.hour_et, group: "Sports (excl. parlays)", contracts: d.contracts_sports_nonparlay, partial: isPartialHour(d)},
  {hour_et: d.hour_et, group: "Parlay", contracts: d.contracts_parlay, partial: isPartialHour(d)}
]);
const fmtHour12 = h => h === 0 ? "12 AM" : h < 12 ? `${h} AM` : h === 12 ? "12 PM" : `${h - 12} PM`;
const groupColors = {"Non-sports": "#5b8def", ["Sports (excl. parlays)"]: "#1a9641", Parlay: "#74c476"};
```

<div class="plot-shell">

```js
if (!hourlyToday.length) {
  display(html`<p class="section-intro">No trades recorded yet today.</p>`);
} else {
  display(Plot.plot({
    style: {fontFamily: "var(--font-sans)"},
    width,
    height: 320,
    marginLeft: 60,
    marginRight: 16,
    x: {type: "band", domain: d3.range(24), tickFormat: fmtHour12, label: "Hour (Eastern Time)"},
    y: {grid: true, label: "Contracts", tickFormat: fmtCount},
    color: {legend: true, domain: Object.keys(groupColors), range: Object.values(groupColors)},
    marks: [
      Plot.barY(hourlyLong, {x: "hour_et", y: "contracts", fill: "group", fillOpacity: d => d.partial ? 0.45 : 1, rx: 2}),
      Plot.text(hourlyToday.filter(isPartialHour), {
        x: "hour_et", y: d => d.contracts_sports_nonparlay + d.contracts_nonsports + d.contracts_parlay,
        dy: -10, text: () => "still counting", fontSize: 11, fill: "currentColor"
      }),
      Plot.tip(hourlyToday, Plot.pointerX({
        x: "hour_et", y: d => d.contracts_sports_nonparlay + d.contracts_nonsports + d.contracts_parlay,
        title: d => [
          fmtHour12(d.hour_et),
          `Sports excl. parlays: ${d.trades_sports_nonparlay.toLocaleString()} trades · ${d.contracts_sports_nonparlay.toLocaleString()} contracts · $${d.taker_side_notional_sports_nonparlay.toLocaleString()} taker-side`,
          `Parlay: ${d.trades_parlay.toLocaleString()} trades · ${d.contracts_parlay.toLocaleString()} contracts · $${d.taker_side_notional_parlay.toLocaleString()} taker-side`,
          `Non-sports: ${d.trades_nonsports.toLocaleString()} trades · ${d.contracts_nonsports.toLocaleString()} contracts · $${d.taker_side_notional_nonsports.toLocaleString()} taker-side`,
          isPartialHour(d) ? "Hour still in progress" : null
        ].filter(Boolean).join("\n")
      })),
      Plot.ruleY([0])
    ]
  }));
}
```

</div>

<h2 id="typical-trading-week" tabindex="-1">Kalshi: typical trading week, by hour</h2>

<p class="section-intro">The average hour of the week across the selected window. Change both the metric and the segment; the current weekday also shows today's actual pace.</p>

```js
const DOW_LABELS = ["Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"];
function weeklyMetricValue(d, metric, segment) {
  const key = metric === "Trades" ? "trades" : metric === "Contracts" ? "contracts" : "taker_side_notional";
  const sportsValue = d[`${key}_sports_nonparlay`] || 0;
  const nonsportsValue = d[`${key}_nonsports`] || 0;
  const parlayValue = d[`${key}_parlay`] || 0;
  if (segment === "Sports (excl. parlays)") return sportsValue;
  if (segment === "Parlay") return parlayValue;
  if (segment === "Non-sports") return nonsportsValue;
  return sportsValue + nonsportsValue + parlayValue;
}
const weeklyLatest = d3.max(hourly, d => d.date);
const weeklyWindowDays = {"Last 90 days": 90, "Last 180 days": 180, "Last 365 days": 365, "All time": Infinity};
```

<div class="control-strip">

```js
const weeklyMetric = view(Inputs.radio(["Trades", "Contracts", "Taker-side $"], {label: "Metric", value: "Contracts"}));
```

```js
const weeklySegment = view(Inputs.radio(["Combined", "Sports (excl. parlays)", "Parlay", "Non-sports"], {label: "Segment", value: "Combined"}));
```

```js
const weeklyWindow = view(Inputs.radio(Object.keys(weeklyWindowDays), {label: "Window", value: "Last 180 days"}));
```

</div>

```js
const weeklyRows = hourly.filter(d => {
  if (isPartialHour(d)) return false;
  const days = weeklyWindowDays[weeklyWindow];
  return days === Infinity || d.date >= d3.utcDay.offset(weeklyLatest, -days);
});
const weeklyAgg = d3.rollup(
  weeklyRows,
  rows => ({value: d3.sum(rows, d => weeklyMetricValue(d, weeklyMetric, weeklySegment)), n: rows.length}),
  d => d.date.getUTCDay(),
  d => d.hour_et
);
const weeklyCells = [];
for (let dow = 0; dow < 7; dow++) {
  for (let hour = 0; hour < 24; hour++) {
    const cell = weeklyAgg.get(dow)?.get(hour);
    weeklyCells.push({dow_label: DOW_LABELS[dow], hour_et: hour, avg: cell ? cell.value / cell.n : 0, n: cell?.n || 0});
  }
}
const weeklyFmtValue = value => weeklyMetric === "Taker-side $" ? fmtUSD(value) : fmtCount(value);
const busiestCell = weeklyCells.reduce((best, d) => d.avg > best.avg ? d : best, weeklyCells[0]);
const weeklyDaysCovered = new Set(weeklyRows.map(d => +d.date)).size;
const todayDowLabel = DOW_LABELS[weeklyLatest.getUTCDay()];
const todayOverlayPoints = hourlyToday.map(d => ({
  hour_et: d.hour_et,
  dow_label: todayDowLabel,
  value: weeklyMetricValue(d, weeklyMetric, weeklySegment),
  partial: isPartialHour(d)
}));
```

<div class="chart-note">${weeklyDaysCovered.toLocaleString()} days in this window. Busiest slot: <strong>${busiestCell.dow_label} ${fmtHour12(busiestCell.hour_et)} ET</strong>, averaging ${weeklyFmtValue(busiestCell.avg)} ${weeklyMetric === "Taker-side $" ? "" : weeklyMetric.toLowerCase()}/hour.</div>

<div class="plot-shell">

```js
const weeklyBarColor = weeklySegment === "Combined" ? "#00786a" : groupColors[weeklySegment];
const TODAY_ACCENT = "#d97706";
const TODAY_BAR_BLEND = {Combined: "#41784c", "Non-sports": "#8186a9", Sports: "#538d2f", Parlay: "#92ad54"};
const todayBarColor = TODAY_BAR_BLEND[weeklySegment];
display(Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: 600,
  marginLeft: 54,
  marginRight: 56,
  facet: {data: weeklyCells, y: "dow_label"},
  fy: {domain: DOW_LABELS, label: null, tickFormat: d => d === todayDowLabel ? `${d} · Today` : d},
  x: {type: "band", domain: d3.range(24), tickFormat: fmtHour12, ticks: [0, 6, 12, 18], label: "Hour (Eastern Time)"},
  y: {grid: true, ticks: 3, label: weeklyMetric === "Taker-side $" ? "Avg $/hour" : `Avg ${weeklyMetric.toLowerCase()}/hour`, tickFormat: weeklyFmtValue},
  marks: [
    Plot.barY(weeklyCells, {
      x: "hour_et", y: "avg", rx: 2,
      fill: d => d.dow_label === todayDowLabel ? todayBarColor : weeklyBarColor,
      stroke: TODAY_ACCENT, strokeWidth: 1.5,
      strokeOpacity: d => d.dow_label === todayDowLabel ? 1 : 0
    }),
    Plot.line(todayOverlayPoints, {x: "hour_et", y: "value", fy: "dow_label", stroke: TODAY_ACCENT, strokeWidth: 2, curve: "monotone-x"}),
    Plot.dot(todayOverlayPoints, {x: "hour_et", y: "value", fy: "dow_label", fill: TODAY_ACCENT, fillOpacity: d => d.partial ? 0.55 : 1, stroke: "var(--theme-background)", strokeWidth: 1, r: 3.5}),
    Plot.tip(weeklyCells, Plot.pointerX({
      x: "hour_et", y: "avg",
      title: d => {
        const lines = [`${d.dow_label} ${fmtHour12(d.hour_et)}`, `Average: ${weeklyFmtValue(d.avg)}`, `${weeklySegment} · ${d.n} observations`];
        const todayPoint = d.dow_label === todayDowLabel && todayOverlayPoints.find(t => t.hour_et === d.hour_et);
        if (todayPoint) lines.push(`Today: ${weeklyFmtValue(todayPoint.value)}${todayPoint.partial ? " (still counting)" : ""}`);
        return lines.join("\n");
      }
    })),
    Plot.ruleY([0])
  ]
}));
```

</div>

<details class="surface-card compact-details">
  <summary>What the weekly average means</summary>
  <p>Each bar averages one day-of-week × hour combination across the selected window. In-progress hours are excluded. Parlays remain their own segment, and the connected dots on today's row show the latest day's actual values.</p>
</details>

<h2 id="open-interest" tabindex="-1">Kalshi: open interest (contracts)</h2>

_Total contracts still open across Kalshi at the end of each day — bets placed but not yet settled. Volume is how much changes hands; open interest is how much money is currently riding on the exchange._

```js
const oiRaw = await DataAttachment("data/kalshi_oi_daily.csv").csv({typed: true});
const oi = oiRaw
  .map(d => ({
    date: d.date,
    total_oi_contracts: +d.total_oi_contracts,
    n_markets: +d.n_markets,
    n_with_oi: +d.n_with_oi
  }))
  .filter(d => d.date && d.total_oi_contracts > 0)
  .sort((a, b) => a.date - b.date);
// Guard against an empty/missing OI CSV (the OI snapshot producer can stall) — without
// this, the inline stats + prose below dereference undefined and throw on the page.
const oiPeak = oi.length ? oi.reduce((a, b) => (b.total_oi_contracts > a.total_oi_contracts ? b : a), oi[0]) : null;
const oiLast = oi.length ? oi[oi.length - 1] : null;
```

```js
const drOI = oi.length ? view(makeDateBrush(d => d.total_oi_contracts, "#7048e8", oi)) : [null, null];
```

```js
const oiShown = oi.length ? oi.filter(d => d.date >= drOI[0] && d.date <= drOI[1]) : [];
```

```js
Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width, height: 300, marginLeft: 75,
  x: {type: "utc", label: null},
  y: {label: "Contracts of open interest", grid: true, tickFormat: d => fmtAxisNum(d)},
  marks: [
    Plot.areaY(oiShown, {x: "date", y: "total_oi_contracts", fill: "#7048e8", fillOpacity: 0.18, curve: "monotone-x"}),
    Plot.lineY(oiShown, {x: "date", y: "total_oi_contracts", stroke: "#7048e8", strokeWidth: 2, curve: "monotone-x"}),
    Plot.ruleY([0]),
    Plot.ruleX(oiShown, Plot.pointerX({x: "date", stroke: "currentColor", strokeOpacity: 0.2})),
    Plot.tip(oiShown, Plot.pointerX({x: "date", y: "total_oi_contracts",
      title: d => `${fmtDate(d.date)}\nOpen interest: ${fmtCount(d.total_oi_contracts)} contracts (${(d.total_oi_contracts||0).toLocaleString()})\n${fmtCount(d.n_with_oi)} markets with open positions`}))
  ]
})
```

```js
display(oiPeak && oiLast
  ? html`<div style="display:flex;gap:24px;flex-wrap:wrap;margin:8px 0 18px 0;font-size:13px;color:var(--theme-foreground-muted);">
      <div title="${(oiPeak.total_oi_contracts ?? 0).toLocaleString()} contracts"><strong>Peak:</strong> ${fmtCount(oiPeak.total_oi_contracts)} contracts on ${fmtDate(oiPeak.date)}</div>
      <div title="${(oiLast.total_oi_contracts ?? 0).toLocaleString()} contracts"><strong>Latest:</strong> ${fmtCount(oiLast.total_oi_contracts)} contracts on ${fmtDate(oiLast.date)}</div>
      <div title="${(oiLast.n_with_oi ?? 0).toLocaleString()} markets"><strong>Markets with open positions (latest):</strong> ${fmtCount(oiLast.n_with_oi)}</div>
    </div>`
  : html`<p class="chart-note">Open-interest data is not currently available.</p>`);
```

<details class="surface-card compact-details">
<summary>What this measures</summary>
<p>Open interest is the number of contracts currently held — bought but not yet sold or settled — added up across every Kalshi market at day's end. Note: this snapshot updates on a periodic schedule rather than live, so the chart ends ${oiLast ? fmtDate(oiLast.date) : "—"} and may lag the other charts by a day or two.</p>
</details>
