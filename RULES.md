# Rules — profit bridge

> Generated from the engine's rule file; not edited by hand. Rules are for the demo.
> Review 🟡 and 🔵 rows first.

## The bridge

Slice = customer × product. A = prior period, B = this period. Q quantity, P unit price in document currency,
R rate (TRY per unit of document currency; 1 on TRY invoices), c unit cost.

| Effect | Formula | Note |
|---|---|---|
| Quantity (volume + mix) | `(Q_B − Q_A) × (P_A·R_A − c_A)` | At A's unit margin. A new slice brings all of its B margin; a lost slice takes away all of its A margin. |
| Volume | `m_A × (S_B@A − S_A)` | m_A = A's gross margin; S_B@A = B's sales at A's prices and rates (a new slice at its B sales). |
| Mix | `miktar etkisi − hacim` | Per slice: ΔQ × P_A·R_A × (slice margin − A's average margin). Positive when profitable slices grow. |
| Price · list | `Q_B × R_A × (L_B − L_A) × (1 − a_A − e_A)` | L = average PR00 price (the contract price, A005, if there is one, else the list price, A004), a = agreed discount (K007), e = rate outside the agreement. |
| Price · agreed discount | `Q_B × R_A × L_B × (a_A − a_B)` | — |
| Price · increase not passed on | `Q_B × R_A × L_B × (ez_A − ez_B)` | ez = the part of e that comes from an old price: lines whose net price equals a lower list price of the last 12 months (agreement deducted) to the kuruş. Not searched on contract-priced lines. |
| Price · discount outside the agreement | `Q_B × R_A × L_B × ((e_A − ez_A) − (e_B − ez_B))` | e = 1 − net price / PR00 − a. The four parts add up to Q_B × (P_B − P_A) × R_A. |
| FX · sales | `Q_B × P_B × (R_B − R_A)` | R = TRY ÷ document currency (1 on TRY invoices). A line whose FX price stays and TRY value rises is FX, not price. |
| FX · cost | `−Q_B × f_B × (r_B − r_A)` | f = imported raw material per unit in foreign currency (CKIS), r = costing rate (previous month's average). |
| Cost | `−Q_B × [(c_B − c_A) − f_B × (r_B − r_A)]` | Split by component (imported, domestic, labour, overhead); each into usual (general increase) and unusual. |

The five effects add up to the gross-margin change slice by slice; there is no residual.

## Formats, sources and parameters

| Topic | Value | Status | Sources | Note |
|---|---|---|---|---|
| Price-volume-mix split | Sales variance = price + volume; volume = mix + quantity. Mix and quantity are valued at standard unit margin. | 🟡 secondary source | [opentuition.com](https://opentuition.com/acca/pm/notes/pm-14-more-variance-analysis/) · [opentuition.com](https://opentuition.com/glossary/sales-mix-variance/) · [opentuition.com](https://opentuition.com/glossary/sales-quantity-variance/) | The source is an ACCA tuition note (no official ACCA article found). Products have different units, so volume is measured as sales at prior-period prices, not units; mix is at slice (customer × product) level. |
| FX effect kept separate | On foreign-currency sales the TRY change splits into price (in FX) and FX; the same on imported raw material. | 🔵 assumption | [learning.sap.com](https://learning.sap.com/learning-journeys/evaluating-profitability-accounting-for-discrete-industries-in-sap-s-4hana/exploring-sap-analytic-cloud-reports_acf495d2-2310-486f-b2ef-bf123c332aee) | A method choice: price is valued at A's rate, FX at B's foreign-currency amount. A different order shifts the shares slightly. |
| Billing tables | VBRK: VBELN, FKART, FKDAT, WAERK, KURRF, NETWR, KUNRG, BELNR, GJAHR, VTWEG · VBRP: POSNR, MATNR, FKIMG, VRKME, NETWR, WAVWR, PRSDT, MATKL, KURSK | 🟡 secondary source | [leanx.eu](https://leanx.eu/en/sap/table/vbrk.html) · [leanx.eu](https://leanx.eu/en/sap/table/vbrp.html) | Third-party data dictionary. KURRF = 'exchange rate for FI postings'; WAVWR = 'cost in document currency'. |
| List price and customer discount | PR00 list price: A004 (VKORG, VTWEG, MATNR, DATAB, DATBI) + KONP (KBETR, KONWA, KPEIN, KMEIN) · K007 customer discount (percent): A007 (VKORG, VTWEG, SPART, KUNNR) | 🟡 secondary source | [leanx.eu](https://leanx.eu/en/sap/table/a004.html) · [leanx.eu](https://leanx.eu/en/sap/table/konp.html) · [leanx.eu](https://leanx.eu/en/sap/table/a007.html) · [help.sap.com](https://help.sap.com/saphelp_46c/helpdata/en/dd/56171f545a11d1a7020000e829fd11/content.htm) | SAP Library (4.6C) names K007 as the customer discount. Its access to A007 could not be verified; A007's fields (division/customer) fit. |
| Customer-specific price (contract) | PR00 customer/material: A005 (VKORG, VTWEG, KUNNR, MATNR, DATAB, DATBI) + KONP. The access sequence goes from specific to general; with Exclusive set the search stops at the first valid record: if A005 exists, A004 is not read. | 🟡 secondary source | [help.sap.com](https://help.sap.com/saphelp_470/helpdata/en/dd/5616b2545a11d1a7020000e829fd11/content.htm) · [help.sap.com](https://help.sap.com/saphelp_470/helpdata/en/7a/4c3a194a0111d1894c0000e829fbbd/content.htm) · [leanx.eu](https://leanx.eu/en/sap/table/a005.html) | SAP Library states that table 005 is the customer/material condition table in Sales, keyed by sales organisation, distribution channel, customer and material; also that access sequences become more general and that Exclusive stops at the first valid record. That A005 comes before A004 in the standard PR00 access sequence could not be verified on an official page (community source only); the demo reads them in this order. |
| Price increase not passed on | A line invoiced after an increase whose net price equals a lower list price of the material from the last 12 months (agreement deducted), to the kuruş, counts as "increase not passed on"; not searched on contract-priced lines. | 🔵 assumption | — | A method choice. In practice the cause can be the order's pricing date, a manually entered price or a customer price nobody updated; the engine only sees the invoiced price and reports the fact, not the cause. |
| Cost estimate | KEKO: KALNR, MATNR, WERKS, KADKY, BWDAT, FREIG · CKIS: POSNR, TYPPS, KSTAR, MATNR, MENGE, MEEHT, GPREIS, PEINH, WERTN, FWAER, TPREIS, WRTFW_POS | 🟡 secondary source | [leanx.eu](https://leanx.eu/en/sap/table/keko.html) · [leanx.eu](https://leanx.eu/en/sap/table/ckis.html) | PEINH = price unit (how many units the price is for). The source does not state WERTN = MENGE × GPREIS ÷ PEINH; the demo computes it that way. |
| COGS split by cost component | In S/4HANA the goods issue can post cost of goods sold to separate lines by cost component (COGS split); margin analysis lives in ACDOCA. | ✅ verified | [learning.sap.com](https://learning.sap.com/courses/detailing-profitability-accounting-for-discrete-industries/valuating-deliveries-with-cost-component-split_af4be247-b1bc-4e07-8ee8-3a01e3a092fe) · [learning.sap.com](https://learning.sap.com/learning-journeys/evaluating-profitability-accounting-for-discrete-industries-in-sap-s-4hana/exploring-sap-analytic-cloud-reports_acf495d2-2310-486f-b2ef-bf123c332aee) | The demo uses 4 components: imported material, domestic material, labour, overhead. |
| Product and quantity in ACDOCA | An ACDOCA line carries the product (MATNR), the quantity (MSL, in base unit) and the customer (KUNNR) | 🟡 secondary source | [userapps.support.sap.com](https://userapps.support.sap.com/sap/support/knowledge/en/3404941) · [learning.sap.com](https://learning.sap.com/learning-journeys/evaluating-profitability-accounting-for-discrete-industries-in-sap-s-4hana/exploring-sap-analytic-cloud-reports_acf495d2-2310-486f-b2ef-bf123c332aee) | Field names could not be verified in a data dictionary (no ACDOCA page on LeanX); the SAP KBA says quantities are kept in base units. Check in SE11. |
| Turkish chart of accounts | 600 Domestic sales · 601 Export sales · 620 Cost of goods sold (own products) · 152 Finished goods · 710 Direct material · 720 Direct labour · 730 Production overhead | ✅ verified | [alomaliye.com](https://www.alomaliye.com/2000/12/26/hesap-plani/) · [muhasebenews.com](https://www.muhasebenews.com/152-mamuller-hesabina-ait-muhasebe-kayit-ornekleri/) | Selling own products: debit 620 / credit 152. |
| Exchange rates | CBRT daily indicative rates (buying); invoice rates from the shared ledger, costing rate = previous month's average | ✅ verified | [tcmb.gov.tr](https://www.tcmb.gov.tr/kurlar/kurlar_tr.html) | Daily rates from 25 July 2024 to 20 November 2026 in the shared data. |
| Price list pattern | The domestic list rises 2% on the 1st of every month; the export lists (USD, EUR) rise 3.66% every 1 January; one export list per channel (VTWEG 20 USD, 30 EUR) | 🔵 assumption | — | Invoice amounts in the shared ledger also grow 2% (domestic) and 0.3% (export) a month; the list follows them. |
| Cost pattern | Domestic material, fastener set, machine hour +2% a month · imported material FX price +3% every January · labour hour +30% Jan 2025, +27% Jan 2026 · costing rate = previous month's average | 🔵 assumption | — | Wage increases match the shared ledger. |
| Billing items | Each shared sales invoice gets 1–5 products (most get 1–3) + hose sold by the metre; the items add up to the shared revenue line to the kuruş (TRY and document currency) | 🔵 assumption | — | Product prices are list × (1 − discount); the hose quantity (3 decimals) absorbs the kuruş difference. |

## Engine thresholds

| Parameter | Value |
|---|---|
| Materiality for the cause list | TRY 100,000 |
| Discount outside the agreement | at least 1 point above the agreement and at least TRY 10,000 |
| Price increase not passed on | old list price from the last 12 months, one-kuruş tolerance; at least TRY 10,000 lost per customer per month |
| Suspected data error | a cost item moves ×5 or ÷5 in one month |
| Unusual cost change | the item's change differs from the item's general change by at least 3 points |
| Mix shift | against the customer's last 3 months' basket: the source product's share falls by at least 10 points and below 60% of usual; the target's share rises by at least 6 points; margin gap at least 10 points; effect at least TRY 50,000; customer's monthly sales at least TRY 500,000 |
| Unusual cost change: smallest effect | TRY 50,000 |
| Bridge residual limit | TRY 0.000001 |

## Labels and what they promise

| Label | Stated accuracy |
|---|---|
| Discount outside the agreement | 96% |
| Suspected data error | 91% |
| Unusual cost change | 88% |
| Price increase not passed on | 95% |

## Product catalogue (fictitious, reference month November 2026)

| Code | Product | Group | Unit | List price TRY | Margin at list | Imported material in |
|---|---|---|---|---|---|---|
| HS-050 | Hydraulic cylinder Ø50 | Hydraulics | ST | 6,850 | 36% | USD |
| HS-080 | Hydraulic cylinder Ø80 | Hydraulics | ST | 14,600 | 34% | USD |
| HV-010 | Hydraulic valve block | Hydraulics | ST | 9,250 | 38% | EUR |
| HU-015 | Hydraulic power unit 15 kW | Hydraulics | ST | 96,500 | 29% | EUR |
| RD-040 | Helical gear reducer 4 kW | Power transmission | ST | 21,600 | 31% | EUR |
| RD-110 | Helical gear reducer 11 kW | Power transmission | ST | 48,200 | 28% | EUR |
| KP-020 | Flexible coupling | Power transmission | ST | 1,460 | 43% | EUR |
| KR-089 | Conveyor roller Ø89 | Conveyors | ST | 625 | 26% | EUR |
| KB-120 | Conveyor belt module 1.2 m | Conveyors | ST | 18,700 | 23% | EUR |
| KT-300 | Drive pulley | Conveyors | ST | 27,300 | 27% | EUR |
| PS-025 | Centrifugal pump 2.5 kW | Pumps | ST | 16,900 | 32% | USD |
| PS-075 | Centrifugal pump 7.5 kW | Pumps | ST | 39,800 | 30% | USD |
| YC-001 | Seal kit | Spare parts | ST | 385 | 50% | USD |
| YF-002 | Filter cartridge | Spare parts | ST | 545 | 48% | USD |
| YR-003 | Bearing kit | Spare parts | ST | 1,160 | 44% | USD |
| HT-012 | Industrial hose DN12 (metre) | Spare parts | M | 215 | 42% | USD |

## Hidden causes in the blind test and the expected answer

| # | Cause | Expected answer | Trap | In SAP |
|---|---|---|---|---|
| N1 | Discount outside the agreement | Price · discount outside the agreement · customer, product, start date, amount | A newly signed discount agreement (agreed) · the monthly list price increase · a fixed contract price (A005) | VK13 (K007, PR00) · VF03 |
| N2 | Cost increase | Cost · unusual · product, cost item, amount | January wage rise, monthly inflation (usual) · imported cost driven by FX (FX) | CK13N |
| N3 | Mix shift | Mix · customer, from which product to which, amount | The customer's basket, which varies every month | KE30 |
| N4 | Data error (price unit) | STOP · suspected data error · product, cost item, factor; not a real cause | A real but large cost increase (the large N2s) · the January wage rise | CK13N · CK11N |
| N5 | Price increase not passed on | Price · increase not passed on · customer, month of the old price, amount lost | A fixed contract price (A005: the price stays at the list price when the contract began) · a new discount agreement | VK13 (PR00: A005, A004) · VF03 |

## Assumptions about the demo

- Örnek Makine A.Ş., its customers, products, prices and costs are fictitious (demo data).
- The shared ledger of Parts 1–3 has customers, sales invoices and real CBRT rates but no products, quantities or costs. This project adds them in its own schema; each invoice's items add up to the shared revenue line to the kuruş.
- The shared ledger has no cost of goods sold. This project adds the goods-issue postings (620 / 152) at standard cost, split by cost component; it does not add production postings.
- Because the shared invoices are fixed, no volume event can be planted: volume changes are the shared ledger's own fluctuation. Planted discounts and mix shifts change prices and baskets, not invoice totals.
