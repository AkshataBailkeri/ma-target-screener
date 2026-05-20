[README.md](https://github.com/user-attachments/files/28065262/README.md)
# M&A Target Screener

A Claude skill that turns public SEC filings into a scored acquisition likelihood assessment. Give it a ticker, CIK, or company name and it returns a 0–100 composite score with a two-sentence investment thesis, key drivers, blockers, watch triggers, and an explicit data gaps section — formatted to drop directly into a memo or IC note.

---

## Why this exists

Buying ahead of an announced deal is one of the better risk-adjusted trades in public equities. Takeout premiums historically run 25–45%, and price tends to move before announcement as positioning accumulates. The bottleneck has always been screening cost: a rigorous single-company screen — pulling filings, computing EV, reading the proxy, mapping sector consolidation history — takes a few hours per name. That cost forces most investors to cover names reactively, after a deal is already rumored.

This skill runs the same screen in minutes. That makes it practical to build and maintain a genuine watch list rather than just reacting to news.

The underlying insight is behavioral. Markets tend to underprice acquisition optionality before a deal is announced — investors anchor to standalone valuation and treat transaction probability as too uncertain to matter, even when structural signals are visible. The tool introduces a consistent scoring framework that removes common distortions: narrative pull, recency bias, and prior beliefs about a company. It also targets incentive-driven patterns that are observable in public data. Companies with slowing growth, excess cash, and shareholder pressure behave differently from companies in expansion mode. Acquirers driven by capital deployment or competitive dynamics follow recognizable patterns too. The combination of behavioral discipline and structured signal extraction against fully public EDGAR data creates an opportunity to identify candidates that are visible but not fully priced.

---

## How it works

The skill resolves a company's SEC identifier, then pulls financial facts from the EDGAR XBRL API — revenue, cash, debt, shares outstanding — retrieves governance signals from the most recent proxy statement and any activist 13D filings, and cross-references the company's SIC code against embedded reference tables that map sector acquisitiveness and known active consolidators. It then scores eight dimensions, weights them into a composite, and formats the output as a one-page scorecard.

### Scoring dimensions

| Dimension | Weight | Signal |
|---|---|---|
| Growth Quality | 17% | Revenue CAGR 5–15% is the sweet spot — digestible for strategics, founders often open to exits. Above 25% CAGR the score drops; hyper-growth companies price in a future most acquirers can't justify. |
| Balance Sheet Strength | 17% | Net cash position and leverage. Acquirers can offset purchase price with target's cash. Strong cash + low growth is flagged explicitly as a classic acquisition setup. |
| Ownership & Control | 15% | Dual-class shares, founder stake, activist presence, institutional concentration. Management tenure is scored separately: long-tenured founders often want liquidity; entrenched professional managers often block deals. |
| Sector Acquisitiveness | 12% | Historical M&A activity by SIC code, sector fragmentation, and typical acquirer profiles. |
| Size & Digestibility | 12% | Enterprise value mapped to acquirer pool size. The sweet spot is $500M–$10B EV. Above $50B the pool collapses and the output flags the company as outside the investable range for this strategy. |
| Roll-up Momentum | 10% | Whether there is an active, well-capitalized consolidator already executing in the same SIC code. Being in the path of a mid-roll-up acquirer is categorically different from being in a sector with occasional deal activity. |
| Operational Leverage | 9% | Margin trajectory. Targets with improving but below-peer margins are prime candidates — the acquirer thesis often rests on margin expansion post-close. |
| Takeover Defense Score | 8% | Starts at 10 and deducts for structural impediments. A dual-class structure alone costs 4 points. A company with dual-class shares, a staggered board, and an active poison pill scores near zero and is flagged as structurally uninvestable on an M&A thesis regardless of other signals. |

**Score thresholds:**

| Score | Verdict |
|---|---|
| 75–100 | High likelihood — strong candidate, consider initiating position |
| 55–74 | Moderate — monitor; needs a catalyst |
| 35–54 | Low — structural barriers present |
| 0–34 | Unlikely — specific blockers flagged |

---

## Data sources

All financial and governance data is sourced from SEC EDGAR. Web search is used only for current stock price when computing live market cap.

| Source | Endpoint | Used for |
|---|---|---|
| Submissions | `data.sec.gov/submissions/CIK{padded}.json` | Filing history, SIC code, state of incorporation |
| Company Facts | `data.sec.gov/api/xbrl/companyfacts/CIK{padded}.json` | All XBRL-tagged financials |
| Company Concept | `data.sec.gov/api/xbrl/companyconcept/CIK{padded}/us-gaap/{Concept}.json` | Single-metric time series |
| Filing documents | `sec.gov/Archives/edgar/data/{CIK}/{accession}/` | 10-K text, proxy tables, 8-K events |
| EFTS full-text search | `efts.sec.gov/LATEST/search-index` | Strategic alternatives language, activist filings, roll-up deal count |

**XBRL coverage gap:** Roughly 15–20% of active EDGAR filers — particularly older industrial companies — do not fully tag their financials in XBRL. When XBRL tags return nothing, the skill falls back to fetching and parsing the 10-K HTML directly. If that also fails, the signal is recorded as `N/A` in the output's data gaps section rather than silently defaulted to zero, and excluded from the score denominator.

---

## Output

Each run produces a one-page scorecard containing:

- Composite score with verdict tier
- Key metrics strip: estimated EV, LTM revenue with CAGR, net cash or debt position, operating margin, estimated takeout premium range
- Scored breakdown across all eight dimensions with filled score bars
- Two-sentence IC-quality investment thesis
- Three key drivers, three blockers, four watch triggers
- Data gaps section flagging anything that needs manual verification

The scorecard is print-ready (Ctrl+P / Cmd+P): controls hide and the layout fits one page.

---

## Limitations

**EV estimation.** Enterprise value is derived from shares outstanding cross-referenced with an estimated or searched stock price, which can be stale by hours on a volatile name. The current version is better suited to building a watch list than executing on a specific entry point. Real-time price integration would be the first extension needed for intraday use.

**Proxy parsing.** Governance signals from the DEF 14A are extracted by keyword search rather than structured parsing. Dual-class structures and staggered board provisions occasionally get missed when described in non-standard language or embedded in exhibits. Any name that scores highly on the composite should have its governance flags verified manually against the actual proxy before acting on it.

**No options flow.** Unusual options activity — particularly elevated out-of-the-money call buying — is probably the most reliable leading indicator of near-term deal announcements and is absent from the current framework.

**Static reference files.** The roll-up acquirer and sector acquisitiveness tables were built at a point in time. Active consolidators change and sectors heat and cool; the tables need periodic refresh to stay accurate.

**Sector coverage.** The tool is most reliable for mid-cap companies in software, industrials, healthcare devices, and business services — sectors where EDGAR data is clean, XBRL coverage is good, and there is enough M&A history to calibrate the reference tables meaningfully. Outside that range, outputs are still useful but require more manual verification.

---

## Planned extensions

In priority order:

1. **Backtesting against a deal database** — scoring weights are currently calibrated by judgment against a qualitative read of historical deals. Running them against a systematic dataset would either confirm the framework or surface the dimensions that need recalibration. This is the highest-value extension.
2. **Live price integration** for real-time EV and intraday use
3. **Options flow dimension** as a leading indicator layer
4. **Batch / sector screen mode** that takes a SIC code and returns a full ranked candidate list
5. **Automatic reference file refresh** from recent 8-K filings

---

## Repo structure

```
ma-target-screener/
  SKILL.md                          # Main skill instructions and scoring rubrics
  references/
    sector_acquisitiveness.md       # SIC code → acquisitiveness mapping, deal history, acquirer profiles
    rollup_acquirers.md             # Known active consolidators by sector
```

---

## Usage

Install in Claude Code:

```bash
claude install github.com/{yourusername}/ma-target-screener
```

Or copy the skill folder into `~/.claude/skills/` and Claude will pick it up automatically.

Then run naturally:

```
Screen MTRN for acquisition likelihood
Deep-dive RMNI as an M&A target
Find small-cap software acquisition candidates with market cap $100M–$500M
```

---

*This tool is for informational purposes only and does not constitute investment advice.*
