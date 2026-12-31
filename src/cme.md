---
title: CME (FanDuel + DraftKings)
---

<div class="page-hero" data-accent="cme">
  <div class="page-eyebrow">CME · FanDuel + DraftKings</div>
  <h1>CME Event Contracts</h1>
  <p class="page-lead">FanDuel and DraftKings clear some of their contracts through CME. The Daily Bulletins are collected by hand inside a 24-hour window, so the series is sparse and starts in early 2026.</p>
</div>

```js
import {createRemoteDataAttachment} from "./components/remote-data.js";
const DataAttachment = createRemoteDataAttachment(d3);
display(DataAttachment.marker);
// No await: each file is its own promise, which Framework awaits in every cell that reads it.
const cme = DataAttachment("data/cme_daily.csv").csv({typed: true});
const freshness = DataAttachment("data/freshness_manifest.json").json();
import {askPageLink, fileUpdatedAt, freshnessPanel, latestDate} from "./components/freshness.js";
import {staleNote} from "./components/stale-note.js";
import {dateBrush, inDateRange} from "./components/date-brush.js";
import {ESTABLISHED_VOLUME_EVENTS, positionedVolumeEvents, volumeEventMarks} from "./components/volume-events.js";
```

```js
display(freshnessPanel({
  items: [
    {label: "Daily volume", date: latestDate(cme), updatedAt: fileUpdatedAt(freshness, "cme_daily.csv"), meta: "CME Daily Bulletin (manual collection)", tone: "competitor"}
  ],
  note: "CME event-contract volume is collected by hand from daily bulletins within a 24-hour availability window, so days are missing. Figures are the FanDuel and DraftKings contracts cleared through CME, combined; they are not trade-level prints."
}));
display(askPageLink({
  question: "Summarize FanDuel + DraftKings (CME) event-contract volume and how it compares to Kalshi.",
  context: "CME page using cme_daily.csv (daily call/put/total contract volume, FanDuel+DraftKings combined, sparse manual collection)."
}));
```

```js
const fmtCount = n => { const a = Math.abs(n ?? 0), s = n < 0 ? "-" : ""; return s + (a >= 1e9 ? (a/1e9).toFixed(2)+"B" : a >= 1e6 ? (a/1e6).toFixed(1)+"M" : a >= 1e3 ? (a/1e3).toFixed(0)+"k" : String(Math.round(a))); };
const fmtDate = d => (d instanceof Date ? d : new Date(d))?.toLocaleDateString("en-US", {month: "short", day: "numeric", year: "numeric", timeZone: "UTC"}) ?? "";
const CME_COLORS = {Calls: "var(--accent-cme)", Puts: "#D9B36A"};
```

```js
const rows = cme.filter(d => d.date && d.cme_total_vol > 0)
  .map(d => ({date: d.date instanceof Date ? d.date : new Date(d.date),
              calls: +d.cme_call_vol, puts: +d.cme_put_vol, total: +d.cme_total_vol}))
  .sort((a, b) => a.date - b.date);
const peakDay = rows.reduce((b, d) => d.total > b.total ? d : b, rows[0]);
const totalAll = d3.sum(rows, d => d.total);
```

<div class="kpi-grid">
  <div class="kpi-card" data-accent="cme">
    <div class="kpi-label">Days collected</div>
    <div class="kpi-value">${rows.length}</div>
    <div class="kpi-meta">${fmtDate(rows[0]?.date)} – ${fmtDate(rows[rows.length-1]?.date)}</div>
  </div>
  <div class="kpi-card" data-accent="cme">
    <div class="kpi-label">Most recent day</div>
    <div class="kpi-value">${fmtCount(rows[rows.length-1]?.total)}</div>
    <div class="kpi-meta">${fmtDate(rows[rows.length-1]?.date)} · contracts</div>
  </div>
  <div class="kpi-card" data-accent="warning">
    <div class="kpi-label">Peak collected day</div>
    <div class="kpi-value">${fmtCount(peakDay?.total)}</div>
    <div class="kpi-meta">${fmtDate(peakDay?.date)}</div>
  </div>
</div>

<h2 id="daily-volume-calls-and-puts" tabindex="-1">CME: daily volume, calls and puts</h2>

<p class="section-intro">Each bar is one CME Daily Bulletin, shown exactly as CME publishes it. <strong>Mondays look huge because they include the weekend.</strong> Gaps are days we couldn't collect, not zero-volume days.</p>

```js
const cmeStale = staleNote(latestDate(cme), {maxAgeDays: 14, subject: "This series", reason: "no later bulletin has been collected"});
if (cmeStale) display(cmeStale);
```

```js
// An empty/header-only cme_daily.csv draws no brush (and admits everything); say so instead.
const cmeDateSel = view(dateBrush({data: rows, valueAccessor: d => d.total, color: CME_COLORS.Calls, width}));
if (!rows.length) display(html`<p>No CME data available.</p>`);
```

```js
const inRange = rows.filter(inDateRange(cmeDateSel));
const tidy = inRange.flatMap(d => [
  {date: d.date, side: "Calls", vol: d.calls, total: d.total},
  {date: d.date, side: "Puts", vol: d.puts, total: d.total}
]);
const volumeEvents = inRange.length ? positionedVolumeEvents(ESTABLISHED_VOLUME_EVENTS, cmeDateSel[0], cmeDateSel[1], d3.max(inRange, d => d.total) || 1) : [];
display(Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width, height: 300, marginLeft: 64,
  x: {type: "utc", label: null},
  y: {label: "Contracts / day", grid: true, tickFormat: d => fmtCount(d)},
  color: {legend: true, domain: ["Calls", "Puts"], range: [CME_COLORS.Calls, CME_COLORS.Puts]},
  marks: [
    Plot.rectY(tidy, {x: "date", interval: d3.utcDay, y: "vol", fill: "side", order: ["Calls", "Puts"]}),
    ...volumeEventMarks(Plot, volumeEvents),
    Plot.ruleY([0]),
    Plot.tip(inRange, Plot.pointerX({x: "date", y: "total",
      title: d => `${fmtDate(d.date)}\nTotal: ${fmtCount(d.total)} contracts\nCalls: ${fmtCount(d.calls)}\nPuts: ${fmtCount(d.puts)}`}))
  ]
}))
```

<details class="surface-card compact-details">
  <summary>About this data</summary>
  <p>CME publishes a "Event Contracts – Swap-based" section in its Daily Bulletin showing total call and put volume (and open interest). FanDuel and DraftKings each clear <strong>some</strong> of their contracts as CME swaps, so these figures are those two streams combined — they can't be split apart from the public bulletin alone, and they are not either sportsbook's whole prediction-market book.</p>
  <p>Each bulletin is only available for about 24 hours, so collection is manual and days are missing — especially before April. We show every day we have rather than interpolating. Volume is contract count for the CME regular-trading-hours session; it is not a trade-level feed, so use it for scale and trend, not microstructure.</p>
</details>
