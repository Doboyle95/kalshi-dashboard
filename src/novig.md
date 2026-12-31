---
title: Novig
---

<div class="page-hero">
  <div class="page-eyebrow">Competitor</div>
  <h1>Novig</h1>
  <p class="page-lead">Daily activity, published fees, parlay length, and leading markets on Novig.</p>
</div>

```js
import {createRemoteDataAttachment} from "./components/remote-data.js";
import {dateBrush, inDateRange} from "./components/date-brush.js";
import {fileUpdatedAt} from "./components/freshness.js";
import {staleNote} from "./components/stale-note.js";
const DataAttachment = createRemoteDataAttachment(d3);
display(DataAttachment.marker);
// No await: each file is its own promise, which Framework awaits in every cell that reads it.

const daily = DataAttachment("data/novig_daily.csv").csv({typed: true});
const parlay = DataAttachment("data/novig_parlay_daily.csv").csv({typed: true});
const board = DataAttachment("data/novig_market_leaderboard.csv").csv({typed: true});
// Categories are loaded defensively because this file is the newest of the set and
// the deployed allowlist -- not the repository one -- decides what is actually
// served. If it is ever absent the section below says so and the rest of the page
// is unaffected.
const category = await (async () => {
  try {
    return await DataAttachment("data/novig_category_daily.csv").csv({typed: true});
  } catch (error) {
    console.warn(`novig categories: series unavailable -- ${String(error?.message ?? error).slice(0, 200)}`);
    return [];
  }
})();
// The named-game board. Built by build_novig_game_leaderboard.py, which resolves Novig's
// bare market UUIDs to real fixtures through the public GraphQL event descriptions.
const gameBoard = await (async () => {
  try {
    return await DataAttachment("data/novig_game_leaderboard.csv").csv({typed: true});
  } catch (error) {
    console.warn(`novig games: series unavailable -- ${String(error?.message ?? error).slice(0, 200)}`);
    return [];
  }
})();
// Only used to date the game board's stale-data note; loaded defensively like the series above.
const freshness = await (async () => {
  try {
    return await DataAttachment("data/freshness_manifest.json").json();
  } catch (error) {
    console.warn(`novig freshness manifest unavailable -- ${String(error?.message ?? error).slice(0, 200)}`);
    return null;
  }
})();
```

```js
const NV = "#6366F1";
const fmtCount = d => d >= 1e9 ? `${(d / 1e9).toFixed(2)}bn` : d >= 1e6 ? `${(d / 1e6).toFixed(1)}M` : d >= 1e3 ? `${(d / 1e3).toFixed(0)}k` : d3.format(",.0f")(d);
const fmtDate = d => d instanceof Date ? d.toLocaleDateString("en-US", {timeZone: "UTC", month: "short", day: "numeric"}) : d;

const totalContracts = d3.sum(daily, d => d.contracts);
// What Novig actually takes: the fee, from its published schedule.
// Open interest replaces a mean-fee KPI that could never carry a number. Novig
// publishes its straight-book fee as a BOUNDED RANGE rather than a point estimate,
// so the per-contract mean was empty by construction, not by accident. Open interest
// is published outright, is a stock rather than a third flow measure, and until now
// appeared only in a tooltip on the volume chart.
const novigOi = daily.filter(d => Number.isFinite(+d.open_interest) && +d.open_interest > 0);
const novigOiLatest = novigOi.length ? +novigOi[novigOi.length - 1].open_interest : null;
const novigOiPeak = novigOi.length ? d3.max(novigOi, d => +d.open_interest) : null;
// Parlay share, and the denominator is the subtle part. This file USED to carry the
// singles as rows with legs=1, so summing every row gave all taker volume. It no longer
// does -- a one-leg parlay is not a thing and those rows were removed at the producer --
// so summing every row now gives PARLAY volume and the share would read a flat 100%.
//
// pct_of_day is each row's share of ALL taker volume that day, singles included, so the
// day's true total is recoverable: sum(pct) = 100*sum(v)/total, hence
// total = 100*sum(v)/sum(pct). Recomputed per day and summed, because the mix of parlay
// to single volume moves day to day and a single blended ratio would smear it.
const parlayTotal = d3.sum(parlay.filter(d => d.legs > 1), d => d.contracts);
const parlayAll = d3.sum(
  d3.rollup(
    parlay.filter(d => +d.pct_of_day > 0),
    v => 100 * d3.sum(v, d => d.contracts) / d3.sum(v, d => +d.pct_of_day),
    d => String(d.date)
  ).values()
);
const maxLegs = d3.max(parlay, d => d.legs);
// Dollars parlay takers paid, on the same rows as parlayTotal above.
const parlayStakeTotal = d3.sum(parlay.filter(d => d.legs > 1), d => +d.taker_value || 0);
```

<div class="grid grid-cols-4">
  <div class="card"><h2>Contracts traded</h2><span class="big">${fmtCount(totalContracts)}</span><span class="muted">${daily.length} days</span></div>
  <div class="card"><h2>Open interest</h2><span class="big">${novigOiLatest == null ? "—" : fmtCount(novigOiLatest)}</span><span class="muted">latest day &middot; peak ${novigOiPeak == null ? "—" : fmtCount(novigOiPeak)}</span></div>
  <div class="card"><h2>Parlays</h2><span class="big">${parlayAll ? `${(100 * parlayTotal / parlayAll).toFixed(1)}%` : "—"}</span><span class="muted">of volume, up to ${maxLegs} legs</span></div>
  <div class="card"><h2>Markets traded</h2><span class="big">${fmtCount(d3.max(daily, d => d.markets_traded) ?? 0)}</span><span class="muted">busiest day</span></div>
</div>

<h2 id="daily-volume" tabindex="-1">Novig: daily volume (contracts)</h2>

```js
const nvVolRange = view(dateBrush({data: daily, valueAccessor: d => d.contracts, color: NV, width}));
```

```js
const dailyBrushed = daily.filter(inDateRange(nvVolRange));
```

```js
Plot.plot({
  width,
  height: 320,
  marginLeft: 64,
  marginBottom: 40,
  x: {label: null, type: "utc", tickFormat: "%b %d"},
  y: {label: "Contracts", grid: true, tickFormat: fmtCount},
  marks: [
    Plot.ruleY([0], {stroke: "var(--theme-foreground)", strokeWidth: 1.5}),
    Plot.rectY(dailyBrushed, {
      x: "date", y: "contracts", fill: NV, interval: "day",
      ry2: 4, insetLeft: 1, insetRight: 1,
      title: d => `${fmtDate(d.date)}\n${d3.format(",.0f")(d.contracts)} contracts\n${d3.format(",")(d.markets_traded)} of ${d3.format(",")(d.markets_listed)} listed markets traded\nopen interest ${d3.format(",.0f")(d.open_interest)}`,
      tip: true
    })
  ]
})
```

<h2 id="categories-by-day" tabindex="-1">Novig: contracts by category, per day</h2>

```js
// Novig's `league` column is a LEAGUE (MLB, ATP, WNBA), not a sport, and it is
// EMPTY on every parlay print -- 268,852 COMBO taker rows on the 2026-08-04..17
// tape, all blank, against 1,083,489 straight rows all named, zero exceptions.
// A parlay therefore carries no sport and CANNOT be filed inside one, so it gets
// its own band. That is a property of the feed, not a presentational choice.
//
// Bottom-to-top, parlay last, matching how categories-venues.md stacks the same
// idea. Anything the producer emits that is not named here is stacked at the
// bottom rather than dropped, so a new sport can never vanish from the chart.
const CAT_ORDER = ["Other sport", "Motorsport", "Hockey", "Soccer", "Golf",
                   "Combat sports", "Football", "Basketball", "Tennis",
                   "Baseball", "Parlay"];
const CAT_COLORS = {
  "Other sport": "#c8e6c9", "Motorsport": "#e65100", "Hockey": "#006064",
  "Soccer": "#827717", "Golf": "#33691e", "Combat sports": "#6d4c41",
  "Football": "var(--cat-football)", "Basketball": "var(--cat-basketball)", "Tennis": "#4a148c",
  "Baseball": "#880e4f", "Parlay": NV
};
const catUnknown = Array.from(new Set(category.map(d => d.category)))
  .filter(c => !CAT_ORDER.includes(c));
// Seasonal: a sport out of season carries no volume and drops out of the legend
// on its own rather than showing an empty swatch.
const catPresent = [...catUnknown, ...CAT_ORDER]
  .filter(c => category.some(d => d.category === c && d.contracts > 0));
```

```js
const nvCatRange = view(dateBrush({data: category, valueAccessor: d => d.contracts, color: NV, width}));
```

```js
const categoryBrushed = category.filter(inDateRange(nvCatRange));
display(catPresent.length
  ? Plot.plot({
      width,
      height: 340,
      marginLeft: 64,
      marginBottom: 40,
      color: {legend: true, domain: catPresent, range: catPresent.map(c => CAT_COLORS[c] || "#9e9e9e")},
      x: {label: null, type: "utc", tickFormat: "%b %d"},
      y: {label: "Contracts", grid: true, tickFormat: fmtCount},
      marks: [
        Plot.ruleY([0], {stroke: "var(--theme-foreground)", strokeWidth: 1.5}),
        Plot.rectY(categoryBrushed, {
          x: "date", y: "contracts", fill: "category", order: catPresent,
          interval: "day", insetLeft: 1, insetRight: 1,
          title: d => `${fmtDate(d.date)}
${d.category}
${d3.format(",.0f")(d.contracts)} contracts · ${(+d.pct_of_day).toFixed(1)}% of day`,
          tip: true
        })
      ]
    })
  : html`<div class="instruction-line" style="border-left-color:var(--theme-foreground-muted)">The category series is not being served yet, so this chart is empty; nothing else on the page depends on it.</div>`);
```

<div class="instruction-line">Parlays carry no league in Novig's feed, so they stack as their own band rather than inside a sport.</div>

## Biggest games by volume

<div class="instruction-line">Every straight market on the fixture &mdash; moneyline, totals, spreads and props &mdash; because moneyline alone is barely half of Novig's straight book.</div>

```js
// contracts_all is the whole straight book on the game; contracts is the moneyline
// subset the P&L columns are computed on. Ranking on the moneyline alone reorders the
// board -- the busiest fixture in the window is only ~46% moneyline -- so volume ranks
// on contracts_all and the moneyline is shown beside it rather than instead of it.
const gameVol = gameBoard
  .filter(d => d.game && +d.contracts_all > 0)
  .sort((a, b) => +b.contracts_all - +a.contracts_all);
// 2026-10-08: the board names games through Novig's old data feed, which it changed on
// 2026-09-20. Dated by the file's last update, not by game_date: the board lists games
// scheduled weeks ahead, so its newest game_date is in the future even when it is frozen.
// The file is normally rebuilt daily, so the note shows once it is 3+ days old.
{
  const note = staleNote(fileUpdatedAt(freshness, "novig_game_leaderboard.csv"), {
    maxAgeDays: 3, subject: "This board", verb: "was last updated on",
    reason: "updates stopped when Novig changed its data feed"
  });
  if (note) display(note);
}
```

```js
const gameVolSearch = view(Inputs.search(gameVol, {placeholder: "Search team or league…"}));
```

```js
display(gameVol.length
  ? Inputs.table(gameVolSearch, {
      columns: ["game", "game_date", "league", "contracts_all", "contracts"],
      header: {game: "Game", game_date: "Date", league: "League", contracts_all: "Contracts", contracts: "of which moneyline"},
      format: {game_date: d => fmtDate(d), contracts_all: d => fmtCount(+d), contracts: d => fmtCount(+d)},
      align: {contracts_all: "right", contracts: "right"},
      width: {game: 240}, rows: 14
    })
  : html`<div class="instruction-line" style="border-left-color:var(--theme-foreground-muted)">The named-game series is not being served yet, so this table is empty; nothing else on the page depends on it.</div>`);
```

<div id="what-novig-charges"></div>

<h2 id="what-novig-charges" tabindex="-1">Novig: taker fees by contract price</h2>

<div class="instruction-line">Only the taker pays. Straight bets cost twice as much once a game is live, and since November 19 parlays pay a share of the stake that grows with the odds.</div>

| Trade type | Maker | Taker |
|---|---|---|
| Single game, before the start | No fee | 0.03 &times; P &times; (1 &minus; P) per contract |
| Single game, live | No fee | 0.06 &times; P &times; (1 &minus; P) per contract |
| Season futures | No fee | 0.06 &times; P &times; (1 &minus; P); 0.03 for golf, tennis, motorsport and series winners |
| Parlay | No fee | 3.8% &times; &minus;log&#8322;(P) of the stake |

```js
// ---------------------------------------------------------------------------
// FEES -- deliberately loaded through a SECOND attachment instance.
//
// novig_fees_daily.csv is registered in sync_dashboard_data.py and in the repo
// copy of files.json, and, since 2026-08-15, in the deployed /opt allowlist too, and /opt is the
// list that decides what is actually served. Until it is added there, this
// fetch 404s. Two consequences, both handled here:
//   1. the page's main DataAttachment must not carry this load. A failure on it
//      sets data-dashboard-data-source="error" for the WHOLE page, which would
//      raise the transport's health signal over four files that are fine; and
//   2. the section has to degrade to the published schedule rather than vanish,
//      because the schedule is true whether or not the series is being served.
// A second instance carries its own marker, which is deliberately never
// displayed. The manifest promise is cached at module scope, so the second
// instance costs no extra request. Same pattern, and the same reasoning, as
// calibration-venues.md.
// ---------------------------------------------------------------------------
const FeeData = createRemoteDataAttachment(d3);
const fees = await (async () => {
  try {
    return await FeeData("data/novig_fees_daily.csv").csv({typed: true});
  } catch (error) {
    console.warn(`novig fees: computed series unavailable — ${String(error?.message ?? error).slice(0, 200)}`);
    return [];
  }
})();
```

```js
// The coefficients are read from the file when it is being served, so a rate
// change picked up by the producer redraws these curves with no page edit. The
// constants are the published rates and are used only while the file is not
// being served. The NEWEST day is read: the rates have changed four times.
const newestFees = fees.reduce((a, b) => a && a.date >= b.date ? a : b, null);
const kStraightLive = newestFees?.k_straight_live || 0.06;
const kStraightPregame = newestFees?.k_straight_pregame || 0.03;
const kParlayLog = newestFees?.k_parlay_log2 || 0.038;
const parlayFeeCents = p => -100 * kParlayLog * p * Math.log2(p);

const fmtUSDWhole = d3.format("$,.0f");
const fmtUSD = d => Math.abs(d) > 0 && Math.abs(d) < 0.5 ? (d < 0 ? "−" : "") + "<$1" : fmtUSDWhole(d);
const fmtUSDshort = d => d >= 1e6 ? `$${(d / 1e6).toFixed(2)}M` : d >= 1e3 ? `$${(d / 1e3).toFixed(0)}k` : fmtUSD(d);

const feeT = fees.length ? {
  days: fees.length,
  from: d3.min(fees, d => d.date),
  to: d3.max(fees, d => d.date),
  parlayFees: d3.sum(fees, d => d.parlay_fees_taker),
  parlayContracts: d3.sum(fees, d => d.parlay_contracts),
  parlayValue: d3.sum(fees, d => d.parlay_taker_value),
  straightCeil: d3.sum(fees, d => d.straight_fees_taker_max),
  straightFloor: d3.sum(fees, d => d.straight_fees_taker_min || 0),
  straightContracts: d3.sum(fees, d => d.straight_contracts),
  straightValue: d3.sum(fees, d => d.straight_taker_value)
} : null;

// Built here rather than
// interpolated into the markdown so it stays one flat template literal.
const takeRateNote = !feeT ? "" : html`<p><strong>What that works out to.</strong> Over the whole period parlays paid ${(100 * feeT.parlayFees / feeT.parlayContracts).toFixed(2)}&cent; a contract, or ${(100 * feeT.parlayFees / feeT.parlayValue).toFixed(1)}% of the money staked. Straight bets paid at most ${(100 * feeT.straightCeil / feeT.straightContracts).toFixed(2)}&cent; a contract, or ${(100 * feeT.straightCeil / feeT.straightValue).toFixed(1)}%.</p>`;
```

```js
display(feeT
  ? html`<div class="grid grid-cols-3">
      <div class="card"><h2>Parlay fees, exact</h2><span class="big">${fmtUSD(feeT.parlayFees)}</span><span class="muted">${feeT.days} days &middot; ${fmtCount(feeT.parlayContracts)} contracts</span></div>
      <div class="card"><h2>Straight fees, at most</h2><span class="big">${fmtUSD(feeT.straightCeil)}</span><span class="muted">could be as little as ${fmtUSD(feeT.straightFloor)}</span></div>
      <div class="card"><h2>Total, as a band</h2><span class="big">${fmtUSDshort(feeT.parlayFees + feeT.straightFloor)}&ndash;${fmtUSDshort(feeT.parlayFees + feeT.straightCeil)}</span><span class="muted">${fmtDate(feeT.from)} to ${fmtDate(feeT.to)}</span></div>
    </div>`
  : html`<div class="instruction-line" style="border-left-color:var(--theme-foreground-muted)"><strong>The computed series is not being served yet, so there are no daily fee numbers on this page.</strong> The file is built and is registered both in the sync list and in the repository allowlist, but the deployed allowlist that decides what is actually published does not carry it yet. Nothing above or below this line depends on it: the schedule and the curve are Novig's published rates, and they are correct either way.</div>`);
```

```js
// The fee curve is drawn from the formula, not from the tape, so it renders
// whether or not the daily series is being served. Drawing it matters because
// the shape is the thing that is misreported: aggregators quote the value at
// the peak as though it were a cap that binds across the book.
const feePrices = d3.range(1, 100).map(c => c / 100);
const feeCurveLong = feePrices.flatMap(p => [
  {cents: Math.round(p * 100), series: "Parlay", fee: parlayFeeCents(p)},
  {cents: Math.round(p * 100), series: "Live straight", fee: 100 * kStraightLive * p * (1 - p)},
  {cents: Math.round(p * 100), series: "Pre-game straight", fee: 100 * kStraightPregame * p * (1 - p)}
]);
const feeVertices = [
  {cents: 50, series: "Parlay", fee: parlayFeeCents(0.5)},
  {cents: 50, series: "Live straight", fee: 100 * kStraightLive * 0.25},
  {cents: 50, series: "Pre-game straight", fee: 100 * kStraightPregame * 0.25}
];
const feeWide = feePrices.map(p => ({
  cents: Math.round(p * 100),
  parlay: parlayFeeCents(p),
  straight: 100 * kStraightLive * p * (1 - p),
  pregame: 100 * kStraightPregame * p * (1 - p)
}));

display(Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: 300,
  marginLeft: 70,
  marginRight: 16,
  marginBottom: 42,
  x: {label: "Contract price (cents)", domain: [1, 99], grid: true, tickFormat: d => `${d}c`},
  y: {label: "Taker fee per contract (cents)", grid: true, domain: [0, 1.2 * d3.max(feeCurveLong, d => d.fee)], tickFormat: d => `${d.toFixed(2)}c`},
  color: {legend: true, domain: ["Parlay", "Live straight", "Pre-game straight"], range: [NV, "#A5B4FC", "var(--theme-foreground-muted)"]},
  marks: [
    Plot.ruleY([0], {stroke: "var(--theme-foreground)", strokeWidth: 1.5}),
    Plot.line(feeCurveLong, {x: "cents", y: "fee", stroke: "series", strokeWidth: 2}),
    Plot.dot(feeVertices, {x: "cents", y: "fee", fill: "series", r: 4, stroke: "var(--theme-background)", strokeWidth: 2}),
    Plot.text(feeVertices, {
      x: "cents", y: "fee", dy: -12,
      text: d => `${d.fee.toFixed(2)}c at 50c`,
      fill: "var(--theme-foreground-muted)", fontSize: 11
    }),
    Plot.ruleX(feeWide, Plot.pointerX({x: "cents", stroke: "currentColor", strokeOpacity: 0.2})),
    Plot.tip(feeWide, Plot.pointerX({
      x: "cents",
      title: d => [
        `Contract price: ${d.cents}c`,
        `Parlay: ${d.parlay.toFixed(3)}c per contract`,
        `Live straight: ${d.straight.toFixed(3)}c per contract`,
        `Pre-game straight: ${d.pregame.toFixed(3)}c per contract`
      ].join("\n")
    }))
  ]
}));
```

```js
const novigFeeDateSel = view(dateBrush({data: fees, valueAccessor: d => d.parlay_fees_taker + d.straight_fees_taker_max, color: NV, width}));
```

```js
const feesBrushed = fees.filter(inDateRange(novigFeeDateSel));

if (feeT) display(Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: 320,
  marginLeft: 76,
  marginBottom: 40,
  x: {label: null, type: "utc", tickFormat: "%b %d"},
  y: {label: "Taker fees ($)", grid: true, tickFormat: d => fmtUSDWhole(d)},
  marks: [
    Plot.ruleY([0], {stroke: "var(--theme-foreground)", strokeWidth: 1.5}),
    // The uncertain remainder is drawn ON TOP of the certain floor and the two
    // rects do not overlap, so the tips cannot double-fire.
    Plot.rectY(feesBrushed, {
      x: "date", y1: d => d.parlay_fees_taker + (d.straight_fees_taker_min || 0), y2: d => d.parlay_fees_taker + d.straight_fees_taker_max,
      fill: NV, fillOpacity: 0.22, interval: "day", insetLeft: 1, insetRight: 1,
      title: d => `${fmtDate(d.date)}\nstraight bets: ${fmtUSD(d.straight_fees_taker_min || 0)} to ${fmtUSD(d.straight_fees_taker_max)}\n${fmtCount(d.straight_contracts)} straight contracts`,
      tip: true
    }),
    Plot.rectY(feesBrushed, {
      x: "date", y: d => d.parlay_fees_taker + (d.straight_fees_taker_min || 0), fill: NV, interval: "day",
      insetLeft: 1, insetRight: 1,
      title: d => `${fmtDate(d.date)}\nparlay fees: ${fmtUSD(d.parlay_fees_taker)}\nstraight fees: at least ${fmtUSD(d.straight_fees_taker_min || 0)}\n${fmtCount(d.parlay_contracts)} parlay contracts\ntaker-side value ${fmtUSD(d.parlay_taker_value)}`,
      tip: true
    })
  ]
}));
```

```js
if (feeT) display(html`<div class="instruction-line" style="border-left-color:var(--theme-foreground-muted)"><strong>Solid is the least Novig charged; pale is the rest it could have charged.</strong> Parlays come to ${fmtUSD(feeT.parlayFees)}. Straight bets come to between ${fmtUSD(feeT.straightFloor)}, if every one was placed before the game, and ${fmtUSD(feeT.straightCeil)}, if every one was placed live.</div>`);
```

<details class="surface-card compact-details">
  <summary>How these fees are computed &mdash; and why one half is a range</summary>
  <p><strong>Parlays.</strong> From November 19, 2026 the fee is 0.038 &times; &minus;log&#8322;(P) of the stake, on top of the price. Before that it was built into the quoted price: Q = F + 0.10 &times; F &times; (1 &minus; F), where F is the price without the fee, so the fee is worked back out of Q. Both formulas are checked against Novig's published examples on every run.</p>
  <p><strong>Straight bets are a range</strong> because the feed doesn't say whether a game had started. The rates before the start and live were 0 and 0.03 until October 14, 2026, 0 and 0.06 until November 30, and 0.03 and 0.06 since. UFC and futures don't follow that split exactly; their rates fall inside the range.</p>
  <p><strong>Credits and rebates are not taken off.</strong> Novig pays makers 10% of the taker fee on live fills in some sports. Since December 17, 2026 it also <a href="https://docs.novig.com/taker-rebate-program">pays larger takers back</a> 33% to 50% of their fees on bets before the start and on futures, and 15% to 25% on live bets and parlays.</p>
  <p><strong>The split is exhaustive, which is the check that matters.</strong> Parlay contracts plus straight contracts equal this page's own daily volume on every date, to the cent, so the fee calculation neither double-counts a trade nor drops one. Fees are counted on the taker side only, consistent with every other number on this page.</p>
  ${takeRateNote}
</details>

<h2 id="parlay-volume-and-stakes" tabindex="-1">Novig: parlay volume and stakes</h2>

```js
import {GRANULARITIES, METRICS, metricLabel, parlayChart, toDailyParlay} from "./components/parlay-series.js";
const nvParlayGranularity = view(Inputs.radio(GRANULARITIES, {value: "Daily", label: "View"}));
const nvParlayMetric = view(Inputs.radio(METRICS, {value: "volume", label: "Metric", format: metricLabel}));
```

```js
const nvParlayRange = view(dateBrush({data: parlay.filter(d => d.legs > 1), valueAccessor: d => d.contracts, color: NV, width, snap: "month"}));
```

```js
// The venue denominator is attached AFTER the daily rollup, never as a column. This file
// has one row per leg count, and every one of them carries the same day total, so reading
// it as a per-row field adds the denominator once per leg bucket and the share lands about
// eight times too small. Same derivation as the KPI above: sum(pct_of_day) = 100*sum(v)/total.
const nvDayTotal = d3.rollup(
  parlay.filter(d => +d.pct_of_day > 0),
  v => 100 * d3.sum(v, d => d.contracts) / d3.sum(v, d => +d.pct_of_day),
  d => String(d.date)
);
const nvParlayDaily = toDailyParlay(
  parlay.filter(d => d.legs > 1).filter(inDateRange(nvParlayRange)),
  {date: "date", contracts: "contracts", stake: "taker_value"}
).map(d => ({...d, venue: nvDayTotal.get(String(d.date)) ?? null}));
display(parlayChart({
  daily: nvParlayDaily, granularity: nvParlayGranularity, metric: nvParlayMetric,
  color: NV, width, height: 280
}));
```

<div class="instruction-line">Parlays are ${parlayAll ? `${(100 * parlayTotal / parlayAll).toFixed(1)}%` : "—"} of Novig's contracts, bought at ${(100 * parlayStakeTotal / parlayTotal).toFixed(1)}&cent; each &mdash; a price quoted all-in, so the parlay fee is already inside it.</div>

<h2 id="parlays-by-leg-count" tabindex="-1">Novig: parlays by number of legs</h2>

```js
const legAgg = Array.from(d3.rollup(parlay, v => d3.sum(v, d => d.contracts), d => d.legs), ([legs, contracts]) => ({legs, contracts})).sort((a, b) => a.legs - b.legs);
```

```js
Plot.plot({
  width,
  height: 280,
  marginLeft: 64,
  marginBottom: 44,
  x: {label: "Legs", type: "band"},
  y: {label: "Contracts", grid: true, tickFormat: fmtCount},
  marks: [
    Plot.ruleY([0], {stroke: "var(--theme-foreground)", strokeWidth: 1.5}),
    Plot.barY(legAgg, {
      x: "legs", y: "contracts", fill: NV, ry2: 4, insetLeft: 2, insetRight: 2,
      title: d => `${d.legs}-leg parlays\n${d3.format(",.0f")(d.contracts)} contracts`,
      tip: true
    })
  ]
})
```

## What trades there

```js
Inputs.table(board.slice(0, 40), {
  columns: ["market_name", "category", "n_outcomes", "contracts", "last_trade_date"],
  header: {market_name: "Contract type", category: "League", n_outcomes: "Markets", contracts: "Contracts", last_trade_date: "Last trade"},
  format: {
    contracts: d => d3.format(",.0f")(d),
    n_outcomes: d => d3.format(",")(d),
    last_trade_date: d => fmtDate(d)
  },
  align: {contracts: "right", n_outcomes: "right"},
  width: {market_name: 240},
  rows: 12
})
```
