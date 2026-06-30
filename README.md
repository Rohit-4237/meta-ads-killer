# Meta Ads Killer

**Stop guessing which Meta ads to scale and which to cut.**

Meta Ads Killer is a single-file, browser-based scatter tool that plots every ad in your Meta account by spend vs. CPA — and uses **Poisson statistical significance** to classify each one as `SCALE`, `WAIT`, or `KILL`. No server. No login. No data leaves your device.

Built for [evolvingfellow.com](https://evolvingfellow.com).

---

## What It Does

Most ad managers look at raw CPA and make gut calls. The problem: a ₹50 CPA from 2 conversions on ₹100 spend is statistically meaningless — you need enough data before you can trust the signal.

Meta Ads Killer solves this by running **Poisson significance testing** on every ad against your CPA target. Each ad is classified into one of three zones:

| Zone | Signal | What to do |
|------|--------|------------|
| 🟢 **SCALE** | Statistically outperforming your CPA target | Increase budget |
| 🟣 **WAIT** | Not enough conversions to judge yet | Leave it running |
| 🔴 **KILL** | Statistically underperforming your CPA target | Pause or cut |

The chart plots **spend (log scale)** on the X-axis and **CPA** on the Y-axis. Two curved boundaries — computed from your CPA target and chosen confidence level — define the SCALE and KILL zones. Ads inside those zones have cleared the statistical bar.

---

## The Math

Classification uses the Poisson distribution, which naturally models conversion counts:

```
expectedConversions = spend / cpaTarget
stdErr              = √(expectedConversions)
zScore              = (actualConversions − expectedConversions) / stdErr

if zScore > +threshold  →  SCALE
if zScore < −threshold  →  KILL
else                    →  WAIT
```

The **confidence zone boundaries** are derived from the same math:

```
SCALE boundary CPA = target / (1 + z × √(target / spend))
KILL boundary CPA  = target / (1 − z × √(target / spend))
```

As spend increases, the boundaries converge toward the target line — meaning higher-spend ads need less deviation to reach statistical significance.

**Confidence levels available:**

| Level | Z-score | Interpretation |
|-------|---------|----------------|
| 80% | 1.28 | Loose — act faster with less data |
| 90% | 1.645 | Default — balanced |
| 95% | 1.96 | Strict — wait for stronger signals |

---

## Features

### Upload & Column Mapping
- Drag-and-drop or click-to-browse CSV upload
- **Auto-detection** of column names across 7 field types — supports Meta Ads Manager export headers out of the box
- Manual override via dropdowns if auto-detect misses a column
- 3-row preview before running analysis
- Required fields: **Ad Name**, **Spend**, **Conversions**
- Optional fields: Revenue/Value, Campaign Name, Ad Set Name, Date

### Scatter Chart
- **Log-scale X-axis** (spend) — spreads out low-spend ads that would otherwise cluster at the left edge
- **Linear Y-axis** (CPA) — easy to read against your target
- Green shaded zone = SCALE region; red shaded zone = KILL region
- Dashed target line at your CPA target value
- Responsive — redraws on window resize

### Callout Labels
- Auto-labels the **top 2 SCALE** and **top 2 KILL** ads by spend directly on the chart
- Each callout shows the ad name, total spend, and CPA
- Toggle on/off with the **◎ Callouts** button in the nav

### Summary Bar
- At-a-glance count of SCALE / WAIT / KILL ads
- Proportional color bar showing distribution across categories
- Total spend in WAIT and KILL zones highlighted

### Read Line
- Plain-English summary beneath the chart:
  > **READ:** 7 ads clearing the SCALE line · **4 below KILL: ₹12.7K (38% of spend)** sitting in the wrong zone

### Filters Panel
Toggle with **⚙ Filters** in the nav. Four controls:

| Filter | Default | Description |
|--------|---------|-------------|
| CPA Target (₹) | AUTO | Spend-weighted CPA across all ads, rounded to nearest ₹5 |
| Confidence Level | 90% | Tightens or loosens the SCALE/KILL boundaries |
| Min Spend (₹) | 0 | Hide ads below a spend threshold from the chart |
| Max CPA / Y-Cap (₹) | AUTO | Caps the Y-axis to keep outlier ads from compressing the chart |

**AUTO** badges appear on CPA Target and Y-Cap when they are derived from your data. Editing either value removes the badge and locks it manually. **↺ Reset** restores all filters to AUTO defaults.

### Detail Panel
Click any dot on the chart to open a detail panel showing:
- SCALE / WAIT / KILL badge
- Spend, CPA, ROAS, Conversions, and % vs. target
- **Placements breakdown** — spend, CPA, ROAS, and conversions per campaign + ad set combination

### Sample Data
Click **✨ Try with sample data** on the upload screen to load 20 demo ads across multiple campaigns and ad sets — useful for exploring the tool before uploading real data.

---

## CSV Format

Export your ads from **Meta Ads Manager → Ads level → Export CSV**. The tool auto-detects the following column name patterns:

| Field | Accepted column headers (any match) |
|-------|--------------------------------------|
| Ad Name | `Ad Name`, `ad_name`, `Creative Name`, `Creative`, `Ad` |
| Spend | `Amount Spent`, `Amount Spent (USD)`, `Spend`, `Cost` |
| Conversions | `Purchases`, `Website Purchases`, `Conversions`, `Results`, `Leads` |
| Revenue | `Purchases Conversion Value`, `Revenue`, `Purchase Value`, `Value` |
| Campaign | `Campaign Name`, `campaign_name`, `Campaign` |
| Ad Set | `Ad Set Name`, `adset_name`, `Ad Set` |
| Date | `Date`, `Day`, `Reporting Starts` |

If your column names don't match, use the mapping dropdowns on the Column Mapping screen to assign them manually.

> **Multi-date exports** work fine — if the same ad appears across multiple rows (one per day), the tool automatically aggregates spend and conversions before running analysis.

---

## Privacy

> Your data never leaves your browser.

All processing runs entirely client-side in JavaScript. No data is sent to any server. The tool has no backend, no analytics, and no storage. You can run it offline once the HTML file is loaded.

---

## Tech Stack

| Library | Version | Purpose |
|---------|---------|---------|
| [D3.js](https://d3js.org) | v7 | SVG chart rendering, scales, axes, path generation |
| [PapaParse](https://www.papaparse.com) | v5.4.1 | Client-side CSV parsing |

Both are loaded from jsDelivr CDN. No build step. No Node.js. No bundler.

---

## Deployment

### Option 1 — Static file hosting (recommended)

The entire tool is a single `meta-ads-killer.html` file. Drop it anywhere that serves static files:

- **GitHub Pages** — push to a repo and enable Pages
- **Netlify / Vercel** — drag-and-drop the file
- **evolvingfellow.com** — upload via your CMS or FTP

### Option 2 — Embed via iframe

```html
<iframe
  src="/tools/meta-ads-killer.html"
  style="width:100%; height:800px; border:none;"
  title="Meta Ads Killer"
></iframe>
```

### Option 3 — Local preview

```bash
# Python 3
python -m http.server 5503
# then open http://localhost:5503/meta-ads-killer.html
```

---

## Repository Structure

```
meta-ads-killer/
└── meta-ads-killer.html   # The entire tool — HTML + CSS + JS in one file
```

---

## Roadmap

- [ ] ROAS-mode: classify by ROAS target instead of CPA target
- [ ] Export filtered ad list as CSV
- [ ] Google Ads CSV support
- [ ] Dark mode

---

## License

MIT — use it, fork it, deploy it.

---

*Built by [Evolving Fellow](https://evolvingfellow.com)*
