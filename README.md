# Why did profit fall? · A profit bridge on SAP HANA, tested blind

> Every month-end the CFO asks the same question: gross margin fell — why? The controller exports sales from SAP,
> costs from the cost estimates and exchange rates from somewhere else, joins them in Excel and builds a
> price-volume-mix bridge by hand. It takes hours, and the bridge rarely ties to the P&L: the gap goes into a bar
> called "other". Sales in euros look like price increases when only the lira moved. A discount that nobody agreed
> to hides inside "price". A list price increase that never reached some customers' invoices is invisible. And a cost
> estimate with a wrong price unit — 10× or 100× too high — reaches the board as "costs went up".
> This tool splits the change in gross margin into **volume, mix, price, FX and cost**, in SAP HANA, for every
> customer × product. The bridge **ties to the ledger to the kuruş — there is no "other" bar** — and every bar
> drills down to the invoice and the journal entry in two clicks. On top, one paragraph answers the CFO's question;
> when the cost data looks wrong, it says **STOP** first. It also answers **"did the price increase reach every
> customer?"** — and keeps fixed contract prices apart, so they are not reported as a problem.
> It was **tested blind**: 50 hidden causes in 12 months of demo data, against an answer key the engine never saw.
> **It found 45 of 50**: every discount outside the agreement (12/12), every cost increase (10/10), every price-unit
> error (8/8), every price increase not passed on (10/10), and 5 of 10 mix shifts.

![October 2026: STOP — TRY 2.15M of the drop may not be real; the bridge and its answer](images/01-why-did-profit-fall.png)

▶️ **Demo video:** [53 seconds, with voice-over](video/sap-hana-profit-bridge-en-voiced.mp4) (text-to-speech voice, Kokoro, generated locally)

**Part 4 of my SAP HANA Finance Series.** Part 1: [13-week cash forecast](https://github.com/mmehmetisik/sap-hana-cash-forecast) ·
Part 2: [VAT return pre-filing check](https://github.com/mmehmetisik/sap-hana-vat-precheck) ·
Part 3: [Bank reconciliation assistant](https://github.com/mmehmetisik/sap-hana-bank-reconciliation).
Same fictitious company and ledger, SAP table structure, Turkish chart of accounts.

---

## The problem

A price-volume-mix bridge is simple on a slide and hard on real data. Products have different units, so "volume"
cannot be counted in pieces. A customer that buys a cheaper product changes the mix, not the price. Export sales are
priced in euros or dollars, so a weaker lira lifts revenue without any price decision — and lifts the cost of
imported steel at the same time. List prices rise every month with inflation while customers get agreed discounts,
sometimes discounts nobody agreed to, and sometimes no increase at all because their invoices still carry last
month's price — unless they have a contract that fixes the price, which is fine. Costs move with wages, inflation and
FX, and sometimes because a cost estimate was entered with the wrong price unit. Each of these needs a different
action, and Excel mixes them up.

## In 60 seconds

1. **The question and the answer.** October 2026 close: *"Gross margin in October 2026 fell by TRY 6.51M against
   September 2026: TRY 23.92M → TRY 17.41M (margin 26.1% → 22.6%)."* Every number in the paragraph is a link.
2. **STOP first.** *"TRY 2.15M of this drop may not be real: the cost estimates of 3 products look wrong. Largest:
   in the cost estimate of Bearing kit, the price unit of the seal and fastener set item was entered as 10 instead of
   100; the item's unit cost is 10.2× the previous month's. Fix the cost estimate first (CK11N)."*
3. **The bridge.** September TRY 23.92M → volume −4.09 → mix +0.33 → price +0.82 → FX −0.12 → cost −3.44 →
   October TRY 17.41M. Unexplained: TRY 0.00. Bridge = ledger: sales (600/601) and cost of goods sold (620).
4. **Price, taken apart.** List prices +0.93, agreed discounts −0.01, **increase not passed on −0.05**, discounts
   outside the agreement −0.05: *"2 customers without the increase, largest Sedir Gıda Sanayi · still at the September
   2026 price · 6 invoices"*; largest outside the agreement: *Kristal Yapı Elemanları, Filter cartridge, since
   8 October 10% below the agreement, 3 invoices.*
5. **The increase that did not arrive.** Sedir Gıda's October invoices for the 2.5 kW centrifugal pump: price (PR00)
   TRY 16,569, agreed discount 12%, net price TRY 14,294.72 — September's list price (TRY 16,244) less the agreement.
   The "Outside" column says *old price · September 2026*.
6. **Two clicks to the journal entry.** The slice's invoices (VF03) with price (PR00: list or contract), agreed
   discount (K007) and the extra discount line by line; then the accounting document (FB03): the revenue line, and the
   goods issue with cost of goods sold split by cost component (620) against finished goods (152).
7. **Did FX help us?** Against October 2025: the weaker lira added **TRY 2.59M** to sales and took
   **TRY 2.69M** back through imported material — **net TRY −0.10M**.
8. **The trust card.** What was hidden, what was found and missed, and what each label promised against what the
   exam measured.

| The bridge | Price, customer × product | The invoices (VF03) | Increase not passed on |
|---|---|---|---|
| ![](images/02-bridge.png) | ![](images/03-price-detail.png) | ![](images/04-invoices.png) | ![](images/05-increase-not-passed-on.png) |

| The journal entry (FB03) | STOP: the cost estimate (CK13N) | FX against last year | Blind test |
|---|---|---|---|
| ![](images/06-journal-entry.png) | ![](images/07-cost-estimate-stop.png) | ![](images/08-fx-against-last-year.png) | ![](images/09-blind-test.png) |

The interface is bilingual (Turkish / English).

## The numbers

All measured on the exam seed of exam 2, run once. Commands and outputs: [EVIDENCE.md](EVIDENCE.md).

| Measurement | Result |
|---|---|
| Blind test | 12 months (Nov 2025 – Oct 2026) of demo data · 9,246 invoices · 29,821 billing items · 237,611 journal lines · **50 hidden causes** of 5 types · **16 traps** (8 new discount agreements, 8 fixed contract prices), plus the traps the data has anyway: monthly list price increases, export sales moving with FX, the January wage rise, real cost increases above 25% |
| Hidden causes found | **45 / 50** — discounts outside the agreement **12/12** · cost increases **10/10** · data errors (price unit) **8/8** · price increases not passed on **10/10** · mix shifts **5/10**. The month a data error was corrected was flagged too: 5/5 |
| Amounts | Price increases not passed on: equal to the answer key to the kuruş · discounts outside the agreement within TRY 44 (0.10%) · data errors within TRY 58 · cost increases within 1.2% (the engine values an imported item at the prior month's costing rate, the key at this month's) · found mix shifts: median error 16% |
| What each label says vs. what was measured | Discount outside the agreement 96% → **42/42** · price increase not passed on 95% → **24/24** · suspected data error 91% → **13/13** · unusual cost change 88% → **10/10** |
| How sure we can be of that | 95% intervals (Wilson): **91.6–100%** · **86.2–100%** · **77.2–100%** · **72.2–100%**. All four stated rates lie inside their intervals. The stated rates were fixed before the exam, at the lower bound of the development interval (119/119, 74/74, 43/43, 30/30): with samples this small, "100%" would be overconfident |
| False alarms on traps | **0** on fixed contract prices (8; the exam 1 engine, which does not read the contract price, would have raised one on 5 of them) · **0** "outside the agreement" on new discount agreements (8) · **0** "data error" on real cost increases above 25% (7) · **0** "outside the agreement" on export sales moving with FX |
| The bridge | 24 bridges (12 months × previous month and same month last year): largest residual **TRY 2.9e-26** · difference to the ledger (600/601, 620): **TRY 0.00** in all 24 |
| Speed | One bridge with all its findings: **0.24 s** in HANA (median; at most 1.84 s) |
| Two exams | Exam 1 (22 November, seed 20261122, four cause types): **36/40**. Then the "increase not passed on" control and the contract trap were added, the development seeds ran again, and exam 2 ran once on a new, unseen seed (20261123). Both are recorded in [EVIDENCE.md](EVIDENCE.md) |
| Tests | 25 for this project, 33 for Part 1 and the shared data. Reverting each of seven critical fixes turned its test red. |

> **Note:** All data is **demo data** (sample company: Örnek Makine A.Ş.); products, prices, costs and customers are
> fictitious. We wrote both the hidden causes and the rules, so this measures whether the rules work as specified,
> not that every real-world case would be handled. **This is not financial advice.** The formulas and their sources
> are in [RULES.md](RULES.md).

## What it missed, and why

- **Five mix shifts, all "not flagged".** In November 2025 and March, April, August and September 2026 a customer moved
  part of a high-margin product's quantity to a low-margin one; three of the five were the same customer. In those
  months the customer's basket also moved on its own: the source product's share did not fall clearly below its last
  three months, or the target's share did not rise enough, so the engine did not call it a shift. The effect is still
  in the mix bar; it is just not named.
- **Twelve shifts it found that we did not plant.** Customers' baskets move by themselves. The engine names a shift
  whenever the basket clearly moves from a high-margin product to a low-margin one; those twelve are real changes in
  the data, not alarms on a trap. Their amounts sit inside the mix bar.
- **Mix is the hardest part.** A discount, an old price or a price-unit error leaves a trace on every invoice line; a
  mix shift only shows against what the customer usually buys.

## How the bridge works

Slice = customer × product. A = prior period, B = this period. Q quantity, P unit price in document currency,
R rate (TRY per unit of document currency), c unit cost. Every formula, with its source: [RULES.md](RULES.md).

- **Quantity** = (Q_B − Q_A) × A's unit margin. A new slice brings all of its margin, a lost one takes all of it away.
  Split into **volume** (A's margin % × the change in sales at A's prices) and **mix** (the rest: profitable slices
  growing faster is positive). Volume is measured in sales at prior prices, not pieces: products have different units.
- **Price** = Q_B × (P_B − P_A) × R_A, in four parts: **list price** (PR00 — the contract price if the customer has one),
  **agreed discount** (K007), **increase not passed on** (the invoice is still at an older, lower list price) and
  **discount outside the agreement** (the rest of the gap below price × (1 − agreed discount)).
- **FX** has two faces: on sales, Q_B × P_B × (R_B − R_A) — a euro price that did not change is FX, not price; and on
  cost, the imported material in the cost estimate (CKIS) at the costing rate.
- **Cost** = the rest of the change in unit cost, by cost component (imported material, domestic material, labour,
  overhead), each split into the usual change (the same item's median change across products) and the unusual part.
- The five effects add up to the change in gross margin slice by slice, with 34-digit decimal arithmetic in HANA:
  there is no residual to hide in an "other" bar. The bars are rounded to the kuruş with the largest-remainder method,
  so the rounded bars still add up.

**Controls on top of the bridge:** a cost estimate item that moves ×5 or ÷5 in a month is a **suspected data
error** (it is not counted as a real cause, and the paragraph says STOP); an invoice line whose net price equals an
older, lower list price of the last 12 months less the agreement, to the kuruş, is an **increase not passed on**
(summed per customer, at least TRY 10,000 a month; contract-priced lines are not searched); a net price more than
1 point below the agreement on at least TRY 10,000 is a **discount outside the agreement**, with the first day and the
invoices; an item whose change differs from the same item's usual change by 3 points or more is an **unusual cost
change**; a basket that moves clearly away from the customer's last three months, from a high-margin to a low-margin
product, is a **mix shift**.

```mermaid
flowchart LR
  L[Shared ledger<br/>of Parts 1–3] --> W[Product layer<br/>items · list and contract prices · discounts · cost estimates]
  W --> C[Clean world]
  C --> E[Event world<br/>+ 50 hidden causes]
  C -. answer key, CSV only .-> B
  E --> H[(SAP HANA<br/>schema KARLILIK)]
  H -- SQLScript --> K[Bridge<br/>volume · mix · price · FX · cost]
  K --> N[Findings<br/>controls · causes]
  N --> P[Paragraph<br/>written by code]
  K --> A[FastAPI]
  P --> A
  A --> U[Fiori-style UI<br/>UI5 Web Components]
  N --> B[Blind test<br/>12 months]
```

## How the blind test works

- **One ledger.** The shared ledger of Parts 1–3 has customers, sales invoices and real central bank rates, but no
  products, quantities or costs. This project adds them in its own schema: each invoice is split into one to five
  products (most have one to three) plus hose sold by the metre, at price × (1 − agreed discount); the items add up to
  the shared revenue line to the kuruş, in TRY and in document currency. Every item gets its goods-issue posting at
  standard cost, split by cost component. So the revenue in this bridge is the revenue of Parts 1–3.
- **Two worlds.** The clean world plus the hidden causes is the world HANA sees. The answer key — the effect of each
  cause, the difference between the two worlds — lives in a CSV file and never reaches HANA; a test checks that HANA
  has no key table or column.
- **The key is checked against itself.** In each of 28 months, the effects of all causes add up to the difference
  between the two worlds' gross margin, to the kuruş.
- **Hidden causes (5 types, 50):** discount outside the agreement · cost increase in one cost item of one product ·
  mix shift from a high-margin to a low-margin product · price-unit error in a cost estimate, corrected the next month ·
  a domestic customer whose invoices stay at the old list price for one to three months after the increase on the 1st.
  October 2026, the month the screen opens on, carries at least one of each.
- **Traps:** fixed contract prices (a customer-specific `PR00` record in `A005`, six months: the price stays at the list
  price of the month the contract began — an engine that ignores `A005` calls it a discount outside the agreement or an
  increase not passed on), new discount agreements (recorded in K007 with a validity date — agreed, not outside), the
  monthly list price increase, export sales whose euro or dollar price did not change, the January wage rise, real cost
  increases of 25–40%.
- **What is fixed, and why volume is not planted.** The shared invoices are fixed, so no cause can change an invoice
  total: a planted discount or an old price means the same quantity at a lower price (the clean world sells it at the
  correct price), and a mix shift means a different basket for the same amount. Volume changes are the shared ledger's
  own month-to-month fluctuation, as in real life.
- **Exam discipline.** The thresholds were set on development seeds 101–103 (139 of 150 causes found; no false alarm
  on any label), and the accuracy each label states was fixed from those seeds before the exam. Exam 1 ran once on
  seed 20261122 with four cause types (36/40). Adding the fifth type meant changing the engine, so the development
  seeds ran again and exam 2 ran once on a new seed, 20261123; the script refuses a seed it has seen and a second run.
  The SHA-256 of the engine files was taken at the start and at the end of each exam (identical) and recorded in
  [EVIDENCE.md](EVIDENCE.md).

## Faithful to SAP

- **Margin analysis lives in the universal journal.** The bridge reads `ACDOCA`: revenue lines (600/601) with product
  (`MATNR`), quantity (`MSL`) and customer (`KUNNR`), and cost of goods sold split by cost component into four 620
  accounts — as S/4HANA posts it with a cost component split.
- **Pricing as SAP stores it.** Prices are `PR00` condition records read in access-sequence order: a customer-specific
  price (`A005`, customer/material) before the list price (`A004`, material), and the first valid record wins — so a
  fixed contract price replaces the list price. Customer discounts are `K007` records (`A007`). All records sit in
  `KONP` with validity dates; the engine reads the record valid on the posting date, line by line.
- **Cost estimates.** `KEKO` / `CKIS` per product and month: imported material priced in USD or EUR (`TPREIS`,
  `FWAER`) at the costing rate, domestic parts, a seal and fastener set priced per 100 pieces (`PEINH`), labour and
  machine hours. `WERTN = MENGE × GPREIS ÷ PEINH` — which is how a price unit entered as 10 instead of 100 becomes a
  10× cost.
- **Billing documents.** `VBRK` / `VBRP` with quantity, net value, rate and cost (`WAVWR`); the goods-issue document
  references the delivery in `XBLNR`.
- **SAP transactions on screen:** KE30 (profitability report), VF03 (billing document), FB03 (journal entry),
  CK13N / CK11N (cost estimate), VK13 (condition records).

## Caught along the way

- **An engine that ignored contracts.** The first engine compared every invoice with the material's list price
  (`A004`). A customer with a fixed contract price (`A005`) would have shown up as "discount outside the agreement"
  every month after the first; on exam 2's eight contracts the exam 1 engine would have raised that alarm on five.
  The engine now reads `PR00` in SAP's order, contract first; a test turns red when the fix is reverted.
- **A key that counted twice.** A customer with a planted mix shift also bought a product whose cost had been
  raised; the key counted that cost both as the shift and as the cost increase. The key's own check (all causes add
  up to the difference between the two worlds, to the kuruş) failed and showed where.
- **Causes too small to see.** At first the planner sized mix shifts on the customer's average month; in the month the
  shift started the customer happened to buy little of that product, and the planted effect fell below the threshold.
  Each cause is now sized on the month it starts.
- **The wrong target.** The mix-shift detector first picked the lowest-margin product that grew, not the product that
  took the share. It now pairs the product that lost most share with the one that gained most; a test turns red when
  the fix is reverted.
- **A threshold that hid late starts.** Discounts outside the agreement that started late in a month were only
  TRY 11–25 thousand in their first month — under the first threshold of TRY 25,000. A control should catch them, so
  the threshold is TRY 10,000 (set on the development seeds).
- **An average that understated a discount.** The paragraph said "6% below the agreement" when the invoices after the
  start date were 8% below: the month's average included the days before. It now uses the rate of the discounted lines.
- **A cost line that read oddly.** With several price-unit errors in one month, part of the error sits in new
  customer × product slices, so in volume and mix, and the remaining "general increase" could show with the wrong sign.
  The paragraph now refers to the STOP for the amount and does not print a remainder with the wrong sign.

## Limits

- All data is demo data. The cause types and traps are ours; real data will hold cases we did not think of.
- Gross margin only: no operating expenses, no budget comparison, no returns or rebates posted outside the invoice.
- Standard costing only: no actual costing, no production variances. The shared ledger has no production postings;
  this project adds only the goods issue (620 / 152).
- The bridge method is a choice: price at the prior period's rate, FX on this period's amounts, mix at customer ×
  product level. A different order shifts amounts between bars; the total does not move.
- Mix-shift detection is the weakest part: 5 of 10 on exam 2 (6 of 10 on exam 1).
- "Increase not passed on" sees the invoiced price, not its cause (an order priced before the increase, a manual price,
  a customer price nobody updated). It relies on contract prices being in `A005`: a contract kept outside SAP's
  condition records would look like a missed increase.
- Review by a practising controller is pending.

## Connecting to a real SAP system

This prototype is not connected to a live SAP system. The bridge, the controls and the interface stay the same; the
data layer changes.

1. **Data:** `ACDOCA` with the margin-analysis characteristics (product, customer, quantity) and the COGS split (or the
   corresponding CDS views), billing documents, `PR00` (`A004`, `A005`) and `K007` condition records (or the company's
   own condition types and tables), released cost estimates.
2. **Mapping:** which accounts are revenue and cost of goods sold, the cost component structure, the condition types
   and their access sequences, distribution channels and currencies.
3. **Re-measurement:** run the blind test on the company's own history — months where the controllers already know
   why margin moved — before trusting any label.

## Tech

SAP HANA Express 2.0 SPS 08 (Docker) · SQLScript · `hdbcli` · Python 3.12 · FastAPI · React 19 ·
UI5 Web Components 2.29 (SAP Fiori Horizon) · Recharts · pytest

## What is in this repository

- This README and the screenshots in [`images/`](images/). A script takes them from the running app; nothing is edited by hand.
- Demo video: [`video/`](video/).
- The HANA tables: [`hana/schema.sql`](hana/schema.sql). The bridge functions are part of the engine and are not here.
- The formulas and rules with sources: [`RULES.md`](RULES.md).
- Small sample data from exam 2's October 2026, [`sample-data/`](sample-data/): the bridge
  ([`bridge-october-2026.csv`](sample-data/bridge-october-2026.csv)), the engine's findings
  ([`findings-october-2026.csv`](sample-data/findings-october-2026.csv)) and every customer × product slice with its
  effects ([`slices-october-2026.csv`](sample-data/slices-october-2026.csv)); products (`MARA`, `MAKT`); the list
  prices, contract prices and customer discounts valid in September–October (`A004`, `A005`, `A007`, `KONP`); the cost
  estimates of both months (`KEKO`, `CKIS` — the three price-unit errors are visible in `PEINH`); and the October
  invoices of the largest discount outside the agreement with their journal entries (`VBRK`, `VBRP`, `BKPF`, `ACDOCA`,
  `KNA1`). In the findings file, `rate` is the extra discount, the old-price gap, the item's change, the cost factor or
  the source share before; `rate_2` the agreed discount, the number of products at the old price, the usual change, the
  previous price unit or the source share now; `rate_3` the new price unit; `old_price_month` the month of the old list
  price. Texts in the SAP tables are Turkish, as in a Turkish company's SAP system: *Yurt İçi / Yurt Dışı Satışlar* =
  domestic / export sales (600 / 601), *Satılan Mamuller Maliyeti* = cost of goods sold (620), *Mamuller* = finished
  goods (152), *Mal çıkışı* = goods issue.
- The commands and outputs of every measurement: [`EVIDENCE.md`](EVIDENCE.md).
- The engine's source code is not in this repository.

## Data and trademarks

All data is demo data. Örnek Makine A.Ş., its customers, products, prices and costs are fictitious; any resemblance to
real persons or companies is coincidental. Exchange rates are the central bank's published rates. This is not financial
advice. SAP, SAP HANA, SAP S/4HANA and SAP Fiori are trademarks of SAP SE. This project is not affiliated with SAP SE.

---

**Author:** Mehmet Işık · [mehmetisik.dev](https://mehmetisik.dev) · [GitHub](https://github.com/mmehmetisik)
