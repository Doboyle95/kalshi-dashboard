---
title: Fees & Economics
---

<div class="page-hero">
  <div class="page-eyebrow">Compare</div>
  <h1>Fees & Economics</h1>
  <p class="page-lead">What one side pays to trade, including a broker charge where public data can support it, how that cost changes with price, and which realized fee series can be measured from public venue files.</p>
</div>

```js
import {createRemoteDataAttachment} from "./components/remote-data.js";
import {VENUE_COLORS, VENUE_ORDER, completeProphetxRows, normalizeVenueName} from "./components/venue-data.js";
import {dateBrush, inDateRange} from "./components/date-brush.js";
const DataAttachment = createRemoteDataAttachment(d3);
display(DataAttachment.marker);
// No await: each file is its own promise, which Framework awaits in every cell that reads it.
const competitorDaily = DataAttachment("data/competitor_daily.csv").csv({typed: true});
const prophetxDaily = DataAttachment("data/prophetx_daily.csv").csv({typed: true});
// Only for is_partial. Every fee number on this page comes from competitor_daily.csv so
// that all venues sit on ONE lineage -- see the note under the daily chart.
const overall = DataAttachment("data/daily_overall.csv").csv({typed: true});
const fmtDate = d => d?.toLocaleDateString("en-US", {month: "short", day: "numeric", year: "numeric", timeZone: "UTC"}) ?? "";
const fmtUsd = d => d == null ? "—"
  : d > 0 && d < 0.5 ? "<$1"
  : Math.abs(d) >= 1e9 ? "$" + (d / 1e9).toFixed(2) + "bn"
  : Math.abs(d) >= 1e6 ? "$" + (d / 1e6).toFixed(1) + "M"
  : Math.abs(d) >= 1e3 ? "$" + (d / 1e3).toFixed(0) + "k"
  : "$" + d.toFixed(0);
```

```js
// ProphetX has its own daily file. Its fees are blank before Dec 9, 2026, when every
// straight market moved to a per-contract fee.
const daily = [...competitorDaily, ...completeProphetxRows(prophetxDaily).map(d => ({...d, platform: "ProphetX"}))];
```

<h2 id="fees-by-day" tabindex="-1">Fees per day, across exchanges</h2>

<p class="section-intro">Modeled one-side customer cost or exchange revenue, in dollars, day by day. Use the measure toggle to keep those two questions separate.</p>

```js
// PARTIAL DAYS. Kalshi's newest row is a still-filling day and prints far below a real
// one -- $2.5M against $10.4M the session before on 2026-08-16. Faded in the daily
// chart, and kept out of the cumulative entirely so a half day cannot flatten the run.
const partialDates = new Set(
  overall.filter(d => d.is_partial === true || String(d.is_partial).toUpperCase() === "TRUE").map(d => +d.date)
);
const feeRows = daily
  .map(d => {
    const venue = normalizeVenueName(d.platform);
    const num = value => value == null || value === "" || Number.isNaN(+value) ? null : +value;
    return {
      date: d.date,
      venue,
      cost: num(d.fees),
      revenue: num(d.fees_exchange_revenue),
      provisional: venue === "Kalshi" && partialDates.has(+d.date)
    };
  })
  .filter(d => d.date instanceof Date && ((d.cost ?? 0) > 0 || (d.revenue ?? 0) > 0));
const feeVenues = VENUE_ORDER.filter(venue => feeRows.some(d => d.venue === venue));
// ROTHERA HAS NO FEE ESTIMATE before late July. Those rows are dropped as zero-fee
// here and again in the cumulative below, so most of the venue leaves no visible
// gap and its line reads as a lifetime total. Measured, not hardcoded, because the
// covered share grows every day the estimate keeps running.
const rotheraRows = daily.filter(d => normalizeVenueName(d.platform) === "Rothera" && +d.contracts > 0);
const rotheraFeeStart = d3.min(rotheraRows.filter(d => +d.fees > 0), d => d.date);
const rotheraUncovered = d3.sum(rotheraRows.filter(d => d.date < rotheraFeeStart), d => +d.contracts)
  / d3.sum(rotheraRows, d => +d.contracts) || 0;
```

<div class="control-strip">

```js
// Customer cost and exchange revenue are DIFFERENT QUESTIONS and the ratio between them
// is not a constant: some exchanges charge both sides, Polymarket rebates makers,
// and DraftKings' all-in fee is customer cost, while DKeX's exchange revenue is its
// own filed taker-plus-maker charge. Switching measures genuinely reorders the field.
const feeMeasure = view(Inputs.radio(["Fee cost (one side)", "Exchange revenue (all charged sides)"], {
  label: "Measure",
  value: "Fee cost (one side)"
}));
```

```js
const selectedFeeVenues = view(Inputs.checkbox(feeVenues, {label: "Venues", value: feeVenues}));
```

</div>

```js
const feeValue = d => feeMeasure.startsWith("Fee cost") ? d.cost : d.revenue;
const feeShown = feeRows.filter(d => selectedFeeVenues.includes(d.venue) && (feeValue(d) ?? 0) > 0);
```

```js
// Every venue's fee cost, whatever the Measure and Venues controls say, so flipping
// either keeps the window.
const feeDateSel = view(dateBrush({
  data: feeRows,
  valueAccessor: d => d.cost ?? 0,
  quickRanges: [
    {label: "90d", days: 90, title: "Last 90 days"},
    {label: "365d", days: 365, title: "Last 365 days"},
    {label: "All", days: Infinity, title: "All available history"}
  ],
  color: "var(--accent-cme)",
  width
}));
```

```js
const feeBrushed = feeShown.filter(inDateRange(feeDateSel));
const feeSolid = feeBrushed.filter(d => !d.provisional);
const feeMeasureLabel = feeMeasure.startsWith("Fee cost") ? "fee cost" : "exchange revenue";
```

<div class="plot-shell">

```js
Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: 320,
  marginLeft: 78,
  x: {type: "utc", label: null},
  y: {label: `Daily ${feeMeasureLabel} (USD)`, grid: true, tickFormat: fmtUsd},
  color: {legend: true, domain: feeVenues, range: feeVenues.map(v => VENUE_COLORS[v])},
  marks: [
    Plot.ruleY([0]),
    Plot.lineY(feeSolid, {x: "date", y: feeValue, stroke: "venue", strokeWidth: 1.8, curve: "monotone-x"}),
    // Provisional days stay VISIBLE but never join the line -- a hollow dot reads as
    // "not final yet", where a line segment would read as a collapse in revenue.
    Plot.dot(feeBrushed.filter(d => d.provisional), {x: "date", y: feeValue, stroke: "venue", fill: "var(--theme-background)", r: 3.5, strokeWidth: 1.5}),
    Plot.ruleX(feeBrushed, Plot.pointerX({x: "date", stroke: "currentColor", strokeOpacity: 0.18})),
    Plot.tip(feeBrushed, Plot.pointerX({
      x: "date", y: feeValue,
      title: d => `${d.venue}\n${fmtDate(d.date)}\n${fmtUsd(feeValue(d))}${d.provisional ? "\nStill-filling day" : ""}`
    }))
  ]
})
```

</div>

<p class="chart-note">Every venue here is read from one file on one lineage. For DKeX, "fee cost" is DraftKings Predictions' all-in fee, which includes the DKeX taker charge; "exchange revenue" is DKeX's filed taker-plus-maker charge. Before that launch, the public DKeX trade records include exchange fees only. From June 30, 2026, OG/Crypto.com is each day's volume at the average fee its published formula gives on that day's trade prices. Between October 27 and December 30 those prices were sampled about once a week. Polymarket US is drawn at its 0.0695 rate. Since November 6 its app has charged smaller traders more, and <a href="./polymarket-economics#fee-range">the possible range</a> is on its own page. ProphetX starts December 9, 2026, when all its straight markets moved to a per-contract fee; before that most of them paid 2% of net gains, which trade records can't show. <strong>Novig is absent rather than zero:</strong> its straight fee depends on whether the game had started, which its feed doesn't say, so <a href="./novig#what-novig-charges">its page</a> shows a range. Rothera's fee estimate only starts ${fmtDate(rotheraFeeStart)}, so the ${(100 * rotheraUncovered).toFixed(0)}% of its contracts traded before that carry no fee and are not drawn.</p>

<h2 id="cumulative-fees" tabindex="-1">Cumulative fees to date, across exchanges</h2>

<p class="section-intro">The same series, accumulated over the window you pick below. Kalshi is roughly an order of magnitude above the field, so untick it — or switch to a log scale — to read the competitors against each other.</p>

<div class="control-strip">

```js
// Deliberately independent of the daily chart above. Sharing one control strip meant
// this caption told the reader to untick Kalshi while the checkbox sat in a different
// section, off screen -- the same mistake as the Platform control on Trading Behavior.
const cumScale = view(Inputs.radio(["Linear", "Log"], {label: "Scale", value: "Linear"}));
```

```js
const cumVenues = view(Inputs.checkbox(feeVenues, {label: "Venues", value: feeVenues}));
```

</div>

```js
// Its own window too, so the cumulative view can be read over a different span from
// the daily one without the two fighting over a single brush. Every venue's fee cost,
// whatever the controls say, so flipping one keeps the window.
const cumDateSel = view(dateBrush({
  data: feeRows,
  valueAccessor: d => d.cost ?? 0,
  quickRanges: [{label: "90d", days: 90}, {label: "365d", days: 365}, {label: "All", days: Infinity}],
  color: "var(--accent-cme)",
  width
}));
```

```js
// Still-filling days are left out, as in the daily chart's solid line; the window is
// this chart's own brush, not the daily one's.
const cumRows = feeShown.filter(d => !d.provisional && cumVenues.includes(d.venue));
const [cumFrom, cumTo] = cumDateSel;
const cumWindow = cumRows.filter(d => d.date >= cumFrom && d.date <= cumTo);
// Rothera's line begins where its fee estimate begins, not where the venue does.
// Dropping the uncovered days silently left a full-looking line, so mark the start.
const rotheraStartMark = cumVenues.includes("Rothera") && rotheraFeeStart >= cumFrom && rotheraFeeStart <= cumTo
  ? [rotheraFeeStart] : [];
const feeCumulative = cumVenues.flatMap(venue => {
  let running = 0;
  return cumWindow
    .filter(d => d.venue === venue)
    .sort((a, b) => a.date - b.date)
    .map(d => ({venue, date: d.date, cumulative: (running += feeValue(d) ?? 0)}));
// A LOG AXIS CANNOT PLOT THE FIRST POINT of a cumulative series, which is whatever the
// venue collected on day one measured from zero -- and drops anything still at zero.
// Filtering here rather than letting the scale silently discard points keeps the line
// starting where the data does.
}).filter(d => cumScale === "Linear" || d.cumulative > 0);
```

<div class="plot-shell">

```js
Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: 340,
  marginLeft: 78,
  x: {type: "utc", label: null},
  y: cumScale === "Log"
    ? {type: "log", label: `Cumulative ${feeMeasureLabel} (USD, log)`, grid: true, tickFormat: fmtUsd}
    : {label: `Cumulative ${feeMeasureLabel} since ${fmtDate(cumFrom)} (USD)`, grid: true, tickFormat: fmtUsd},
  color: {legend: true, domain: feeVenues, range: feeVenues.map(v => VENUE_COLORS[v])},
  marks: [
    ...(cumScale === "Linear" ? [Plot.ruleY([0])] : []),
    // y1/y2 EXPLICITLY, because Plot.areaY with a bare `y` applies the stackY
    // transform by default while Plot.lineY does not. Stacked areas under unstacked
    // lines drew every competitor piled on top of Kalshi, so pale bands floated above
    // the Kalshi line -- read as a mystery second series when they were just
    // Crypto.com/Nadex and Rothera stacked on it.
    ...(cumScale === "Linear" ? [Plot.areaY(feeCumulative, {x: "date", y1: 0, y2: "cumulative", fill: "venue", fillOpacity: 0.1})] : []),
    Plot.lineY(feeCumulative, {x: "date", y: "cumulative", stroke: "venue", strokeWidth: 2}),
    Plot.ruleX(rotheraStartMark, {stroke: VENUE_COLORS["Rothera"], strokeDasharray: "4,3", strokeOpacity: 0.8}),
    // Keep the annotation inside the plot when the start date is near the right edge.
    Plot.text(rotheraStartMark, {x: d => d, text: () => "Rothera fee data starts", frameAnchor: "top", textAnchor: "end", dx: -6, dy: 4, fill: VENUE_COLORS["Rothera"], fontSize: 11}),
    Plot.ruleX(feeCumulative, Plot.pointerX({x: "date", stroke: "currentColor", strokeOpacity: 0.18})),
    Plot.tip(feeCumulative, Plot.pointerX({
      x: "date", y: "cumulative",
      title: d => `${d.venue}\n${fmtDate(d.date)}\n${fmtUsd(d.cumulative)} cumulative`
    }))
  ]
})
```

</div>

<div class="chart-note">Accumulated from the start of the window set just above, not from each venue’s first day, so the lines answer "who collected more over this window". Still-filling days are excluded. Window totals: ${cumVenues.map(v => `${v} ${fmtUsd(d3.sum(cumWindow.filter(d => d.venue === v), feeValue))}`).join(" · ")}.</div>

<h2 id="published-fee-schedules" tabindex="-1">Published fee schedules, across exchanges</h2>

<p class="section-intro">Published fee per contract for one side of a $1 binary at each price, before order-level rounding. The DraftKings-on-DKeX line is one customer's all-in cost on every trade: the latest disclosed ladder, which includes DKeX's exchange fee.</p>

```js
const dkBrokerFeeCents = p => {
  // The latest DraftKings ladder (undated text supplied 2026-10-16), cents per contract.
  const c = Math.round(p * 100);
  if (c === 1) return 0.0561;
  if (c === 2) return 0.1591;
  if (c === 3) return 0.2217;
  if (c <= 5) return 0.3068;
  if (c <= 7) return 0.4135;
  if (c <= 9) return 0.5555;
  if (c <= 11) return 0.6941;
  if (c <= 14) return 0.8993;
  if (c <= 16) return 1.1034;
  if (c <= 19) return 1.2349;
  if (c <= 22) return 1.4253;
  if (c <= 26) return 1.6074;
  if (c <= 29) return 1.8372;
  if (c <= 94) return 2.00;
  if (c <= 96) return 1.05;
  return 0.45;
};
const dkexExchangeFeeCents = p => {
  const c = Math.round(p * 100);
  return (c === 1 || c === 99) ? 0.50 : c === 2 ? 0.85 : 1.00;
};
const feeCurves = [
  {name: "Kalshi", f: p => 7 * p * (1 - p)},
  {name: "Underdog Exchange", f: p => 7 * p * (1 - p), dash: "5,4"},
  {name: "Polymarket US · app, under $10k a month", f: p => 11 * p * (1 - p), color: "#1E40AF"},
  {name: "Polymarket US", f: p => 6.95 * p * (1 - p)},
  {name: "Polymarket US · combos", f: p => 6.95 * p * (1 - p) + 6 * p * Math.pow(1 - p, 4) + 60 * Math.pow(p, 9) * (1 - p), color: "#3B7DD8", dash: "5,4"},
  {name: "Novig · parlay", f: p => -3.8 * p * Math.log2(p), color: "#6366F1"},
  {name: "Novig · live straight", f: p => 6 * p * (1 - p), color: "#A5B4FC", dash: "5,4"},
  {name: "Novig · pre-game straight", f: p => 3 * p * (1 - p), color: "#A5B4FC", dash: "2,3"},
  {name: "ProphetX · parlay", f: p => 100 * p * (0.025 * (1 - p) / (0.27 + p) + 0.006), color: "#F472B6", dash: "5,4"},
  {name: "ProphetX · straight", f: p => 2.5 * p * (1 - p), color: VENUE_COLORS["ProphetX"]},
  {name: "Rothera", f: p => 2 * p * (1 - p)},
  {name: "DraftKings on DKeX", f: p => dkBrokerFeeCents(p), color: VENUE_COLORS["DKeX"], curve: "step"},
  {name: "DKeX exchange only", f: dkexExchangeFeeCents, color: "#9CA3AF", dash: "5,4", curve: "step"},
  {name: "OG/Crypto.com", f: p => 7 * p * (1 - p), dash: "2,6"},
  {name: "OG/Crypto.com · flat-rate connections", f: () => 2, color: "#38BDF8", dash: "5,4"},
  {name: "ForecastEx", f: () => 1},
  {name: "CME", f: () => 1, dash: "2,3"}
];
const feePrices = d3.range(1, 100).map(cents => ({cents, p: cents / 100}));
const feeNames = feeCurves.map(d => d.name);
const feeColors = feeCurves.map(d => d.color ?? VENUE_COLORS[d.name] ?? "#64748B");
```

```js
Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: 340,
  marginLeft: 70,
  x: {label: "Contract price (¢)", domain: [1, 99], grid: true},
  y: {label: "Fee per contract, one side (¢)", domain: [0, 3.25], grid: true},
  color: {legend: true, domain: feeNames, range: feeColors},
  marks: feeCurves.map(curve => Plot.lineY(
    feePrices.map(d => ({...d, fee: curve.f(d.p), venue: curve.name})),
    {x: "cents", y: "fee", stroke: "venue", strokeWidth: 2, strokeDasharray: curve.dash, curve: curve.curve ?? "monotone-x", tip: true}
  ))
})
```

<p class="chart-note"><a href="https://www.draftkings.com/predictions-terms">DraftKings Predictions</a> is an introducing broker, not an FCM. Its DKeX customer line is the broker's latest <a href="https://myaccount.draftkings.com/documents/fee-disclosure?product=predict">disclosed price ladder</a> which includes DKeX's <a href="https://www.cftc.gov/filings/orgrules/rules0515263470.pdf">exchange fee</a>; DKeX exchange revenue is the gray exchange-only line. The September text printed 8.80¢ at 97–98¢, a tenfold break in an otherwise descending tail that would make a winning 98¢ contract cost more than its $1 payout; it was read as a missing zero (0.88¢). The latest text prints 0.45¢ at 97–99¢, and the line follows that. None of DraftKings' ladders has a published effective date, so the windows the book uses are estimates (see <a href="./dkex-economics">What it charges</a>). <a href="https://help.crypto.com/en/articles/11373970-prediction-trading">Crypto.com</a> and <a href="https://help.og.com/en/articles/12958828-fees-limits">OG</a> publish the same taker formula as Kalshi, 0.07 × P × (1 − P), for singles and combos. The exchange's <a href="https://www.cftc.gov/IndustryOversight/IndustryFilings/TradingOrganizationRules/70885">filed schedule</a> also allows a flat 2¢, depending on how a customer connects. Kalshi and Underdog have the same one-side curve, but Underdog charges both sides. <a href="https://docs.polymarket.us/fees">Polymarket US</a> charges app traders by their last 30 days of volume: 0.11 × P × (1 − P) below $10,000, falling to 0.0695 at $250,000. API traders pay 0.0695 and got 70% of it back through December 31, 2026. <a href="https://docs.novig.com/fees">Novig</a> charges single games 0.03 × P × (1 − P) before the start and 0.06 × P × (1 − P) once live, and parlays 3.8% × −log₂(P) of the stake. <a href="https://www.prophetx.co/t-c/trading-fees">ProphetX</a> charges straight takers 0.025 × P × (1 − P) and makers 0.01 × P × (1 − P); its parlay takers pay 0.025 × (1 − P) / (0.27 + P) + 0.006 of the stake, at least one cent an order.</p>

<h2 id="realized-fee-per-contract" tabindex="-1">Realized fee per $1 traded, across exchanges</h2>

<p class="section-intro">Modeled one-side fees divided by reported contracts, with OG/Crypto.com restated per $1 of contract because it redenominated twice. DKeX is DraftKings' all-in fee on every trade; OG/Crypto.com follows the price formula its apps publish from June 30, 2026, and a flat fee before. Polymarket US uses its 0.0695 rate, though smaller app traders have paid more since November 6. Venues without a defensible daily numerator are absent, not zero.</p>

```js
// Crypto.com/Nadex REDENOMINATED TWICE ($100 -> $10 -> $1) and competitor_daily.csv
// counts one of each as one contract, so the raw ratio draws its first 141 days at
// 100c against Kalshi's 0.84c -- a 119x cost gap that never existed, since $1.00 on
// a $100 contract is the same ~1% -- and the shared auto-scaled axis then flattens
// every other venue onto the baseline. Restated per $1 of contract rather than
// withheld the way CME once was, so the 225 days before Aug 5, 2025 stay readable.
const contractDollars = (venue, date) => venue !== "OG/Crypto.com" ? 1
  : +date < Date.UTC(2025, 4, 13) ? 100
  : +date < Date.UTC(2025, 7, 5) ? 10
  : 1;
const realizedFees = daily
  .map(d => ({
    date: d.date,
    venue: normalizeVenueName(d.platform),
    contracts: +d.contracts || 0,
    fees: d.fees == null || d.fees === "" ? null : +d.fees
  }))
  .filter(d => d.date && d.contracts > 0 && d.fees != null && d.fees > 0)
  .map(d => ({...d, centsPerContract: 100 * d.fees / (d.contracts * contractDollars(d.venue, d.date))}));
const realizedNames = Array.from(new Set(realizedFees.map(d => d.venue)));
```

```js
const realizedDateSel = view(dateBrush({
  data: realizedFees,
  valueAccessor: d => d.contracts,
  quickRanges: [{label: "90d", days: 90}, {label: "365d", days: 365}, {label: "All", days: Infinity}],
  color: "var(--accent-cme)",
  width
}));
```

```js
const realizedBrushed = realizedFees.filter(inDateRange(realizedDateSel));
```

```js
Plot.plot({
  style: {fontFamily: "var(--font-sans)"},
  width,
  height: 320,
  marginLeft: 70,
  x: {type: "utc", label: null},
  y: {label: "Reported fee per $1 of contract (¢)", grid: true},
  color: {legend: true, domain: realizedNames, range: realizedNames.map(d => VENUE_COLORS[d] ?? "#64748B")},
  marks: [
    Plot.ruleY([0]),
    Plot.lineY(realizedBrushed, {x: "date", y: "centsPerContract", stroke: "venue", strokeWidth: 1.8, curve: "monotone-x"}),
    Plot.tip(realizedBrushed, Plot.pointerX({
      x: "date", y: "centsPerContract",
      title: d => `${d.venue}\n${fmtDate(d.date)}\n${d.centsPerContract.toFixed(3)}¢ per $1 of contract`
    }))
  ]
})
```

<div class="destination-grid">
  <a class="destination-card" href="./fees"><strong>Kalshi fee revenue</strong><span>Daily and cumulative exchange revenue, including maker charges.</span></a>
  <a class="destination-card" href="./parlay"><strong>Parlay economics</strong><span>Realized bettor outcomes and cash-outs where supported.</span></a>
</div>
