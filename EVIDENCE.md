# Evidence

Every number in the README is listed here with the command that produced it. A number without a command
is not published. Commands run from the project root with the virtual environment active and
`PYTHONPATH=.;04-finans`. For format and reference facts, the "command" column holds the source.

**Development vs. exam.** The rules and thresholds were developed on seeds 101, 102 and 103. The README uses only
the numbers of the exam seed. Development numbers are kept here for the record.

The engine's source code is not in this repository; the commands document how each number was produced.

## Sources and setup

| Date | Claim | Command / source | Result |
|---|---|---|---|
| 2026-11-22 | Price-volume-mix split | OpenTuition ACCA PM notes (chapter 14) and glossary pages | Sales variance = price + volume; volume = mix + quantity; valued at standard unit margin. No official ACCA article found: 🟡 in RULES.md |
| 2026-11-22 | SAP tables and fields | LeanX reference pages: VBRK, VBRP, KONP, A004, A007, MBEW, KEKO, CKIS, MARA, MAKT | All required fields exist (e.g. VBRK-KURRF "exchange rate for FI postings", VBRP-WAVWR "cost in document currency", CKIS-PEINH "price unit", CKIS-TPREIS "price in transaction currency"). LeanX has no ACDOCA page (404): for ACDOCA-MSL only SAP KBA 3404941 → 🟡 |
| 2026-11-22 | K007 customer discount | SAP Library 4.6C "Surcharges and discounts" | K004 material discount, K005 customer-specific material discount, K007 customer discount (percent). K007's access to A007 could not be verified → 🟡 |
| 2026-11-22 | COGS split | SAP Learning: "Valuating deliveries with cost component split" | In S/4HANA the goods issue can post cost of goods sold split by cost component; margin analysis lives in ACDOCA |
| 2026-11-22 | Turkish chart of accounts | Alomaliye (Uniform Chart of Accounts) · Muhasebenews (152 posting examples) | 620 cost of goods sold (own products), 152 finished goods; selling own products: debit 620 / credit 152 |
| 2026-11-22 | Rules in one file, with sources | `python -m kopru kurallar` → `RULES.md` | 12 source rows: 3 verified, 5 secondary source, 4 assumptions · 9 formulas · 16 products · 4 hidden cause types |
| 2026-11-22 | HANA up | Label check on the container (`.Config.Labels`), kernel settings, `docker start`, `python -m ortak.hana.bekle` | HANA ready (76 s), HANA 2.00.088 |
| 2026-11-22 | The shared data is not enough on its own | shared ledger ACDOCA, SKAT, BKPF | 80 customers (60 TRY, 12 USD, 8 EUR) · 9,246 sales invoices (7,254 domestic, 1,215 USD, 777 EUR), each with a single revenue line · no products, quantities or costs; no 620 account in the chart |
| 2026-11-22 | The product layer ties to the shared ledger | `python -m uretim.temel --tohum 101` · `test_her_fatura_ortak_satis_satirina_kurusu_kurusuna_esit` | In all 9,246 invoices the items add up to the shared revenue line (TRY and document currency) · monthly sales identical to the shared ledger (e.g. September 2026 TRY 91.63M, October 2026 TRY 76.92M) · 0.8 s |
| 2026-11-22 | Separate schema; the reader cannot change the ledger | `python -m uretim.yukle --tohum 101` · `test_okuyucu_deftere_yazamaz` | Schema KARLILIK (owner FINANS) · load 10 s · unbalanced documents 0 · reader `DELETE FROM ACDOCA` → `insufficient privilege` |

## Development seeds (not used in the README)

Each run builds the world, adds the causes, loads HANA and takes the bridge (previous month and same month last year)
and the findings for the 12 test months; report `rapor/kortest_gelistirme_{seed}.json`. These runs predate two small
changes to the engine: the discount control also returns the rate of the discounted lines (`E_SATIR`, used only in
the text) and a cost estimate without an imported item no longer divides by zero. Neither changes a finding.

| Date | Claim | Command | Result |
|---|---|---|---|
| 2026-11-22 | The answer key is consistent | `python -m uretim.nedenler --tohum 101` (102 … 108) | 40 hidden causes per seed (12 + 10 + 10 + 8) and 8 traps · in all 28 months the causes' effects add up to the difference between the two worlds' gross margin, to the kuruş |
| 2026-11-22 | Blind test, development | `python -m uretim.kortest --tohum 101` / `102` / `103` | Hidden causes **108/120**: discount outside the agreement 36/36 · cost increase 30/30 · mix shift 18/30 · data error 24/24 · correction month flagged too 19/19 |
| 2026-11-22 | Labels, development | same | Discount outside the agreement 119/119 · suspected data error 43/43 · unusual cost change 30/30 (false alarms 0) |
| 2026-11-22 | Traps, development | same | False "outside the agreement" on new discount agreements 0/24 · false "data error" on real large cost increases 0/16 · false "outside the agreement" on exports 0 · unplanted basket shifts found 14 · 11 · 14 |
| 2026-11-22 | Bridge, development | same | 72 bridges: largest residual TRY 4.2e-26 · largest difference to the ledger TRY 0.00 · one bridge with findings median 0.11–0.12 s, at most 0.79 s |
| 2026-11-22 | The accuracy each label states (fixed before the exam) | `python -m uretim.etiket_araligi` | Lower bound of the development 95% Wilson interval, rounded down to a whole percent: discount outside the agreement 96% (119/119 → 96.9%) · suspected data error 91% (43/43 → 91.8%) · unusual cost change 88% (30/30 → 88.6%) |

## Tests (before the exam)

| Date | Claim | Command | Result |
|---|---|---|---|
| 2026-11-22 | Tests | `cd 04-finans` · `..\.venv\Scripts\python -m pytest -q` | **22 passed** (41.7 s): 7 formula tests (a hand-calculated small world in its own schema) · 9 data tests (shared data unchanged, every invoice equals the shared revenue line, COGS = quantity × cost estimate, every document balances, the key is consistent, every cause type appears in October, the key is not in HANA, the reader cannot write, the engine does not import the generator) · 6 API and paragraph tests (the bridge closes, the bar → invoice → journal entry chain adds up, findings drill down, every number in the paragraph comes from the bridge, the paragraph starts with STOP on a data error) |
| 2026-11-22 | Part 1 and the shared data still pass | `python -m pytest -q` (project root) | 33 passed (11.1 s) |
| 2026-11-22 | The tests really measure | `cd 04-finans` · `..\.venv\Scripts\python tests\geri_al.py` (a fix is reverted temporarily, its test runs, the file is restored, SHA-256 compared) | **5/5** red when reverted, green when restored, files identical: list price validity date → `test_dilim_etkileri…` · a new slice's margin not written to the bridge → `test_kopru_kapanir…` · price valued at this month's rate → `test_ihracatta_kur_fiyata_karismaz` · a data error also counted as an unusual cost → `test_fiyat_birimi_hatasi…` · mix-shift target = lowest-margin product → `test_karisim_kaymasi…` |

## Exam (the numbers used in the README)

All tests were green before the exam (22 for this project · 33 for Part 1 and the shared data). The exam seed ran
once (22 November 2026); the script refuses a second `--sinav` run. The SHA-256 of the engine files was taken at the
start and at the end of the run, identical (`motor_kosu_boyunca_ayni: true`). First 12 characters:
`kopru.sql f4013a28192e` · `sema_karlilik.sql 5d7f822dd2ac` · `motor.py 0414d35e75ba` · `kurallar.py 52169ef05f0b`.
The paragraph (`kopru/anlatim.py`), the API and the interface are presentation and do not change the scored findings.
After the exam the paragraph's cost clause was corrected (with a STOP, the suspicious amount is not repeated; a
remainder with the wrong sign is not printed); no number changed. Full console output: `rapor/kortest_cikti.txt`.

| Date | Claim | Command | Result |
|---|---|---|---|
| 2026-11-22 | Exam world | `python -m uretim.kortest --tohum 20261122 --sinav` | August 2024 – 20 November 2026 · 9,246 invoices · 29,899 billing items · 238,079 journal lines · 2,240 cost estimate items · test window November 2025 – October 2026 (12 months) · **40 hidden causes** (12 + 10 + 10 + 8) · 8 traps (new discount agreements) · key consistent |
| 2026-11-22 | Hidden causes | same | **36/40**: discount outside the agreement **12/12** · cost increase **10/10** · mix shift **6/10** · data error (price unit) **8/8** · the month a data error was corrected flagged too 5/5 |
| 2026-11-22 | Amounts | same · `rapor/kortest_nedenler.csv` (engine ↔ key on the causes found) | Discount outside the agreement: largest difference TRY 33.93 (0.11%) · data error TRY 36.15 · cost increase: largest deviation 2.36% (imported item: the engine uses A's costing rate, the key B's) · mix shifts found: median error 35%, at most 48% |
| 2026-11-22 | What each label says ↔ what was measured | same · `python -m uretim.etiket_araligi` | Discount outside the agreement 96% → **30/30** (95% interval 88.6–100%) · suspected data error 91% → **13/13** (77.2–100%) · unusual cost change 88% → **10/10** (72.2–100%) · **3/3 stated rates inside their exam intervals** |
| 2026-11-22 | Traps | same | False "outside the agreement" on new discount agreements **0/8** (all 8 seen as agreed discounts) · false "data error" on real cost increases above 25% **0/6** · false "outside the agreement" on export sales moving with FX **0** |
| 2026-11-22 | Unplanted findings | same | Basket shifts that were not planted but are really in the data: 12 (customers' baskets also move on their own; their amounts sit inside the mix bar) |
| 2026-11-22 | Bridge | same | **24 bridges** (12 months × previous month and same month last year): largest residual **TRY 2.9e-26** · largest difference to the ledger (600/601, 620) **TRY 0.00** |
| 2026-11-22 | Speed | same | One bridge with findings (in HANA): median **0.13 s** · at most 0.76 s |
| 2026-11-22 | What it missed (with the reason) | same · `rapor/kortest_nedenler.csv` | 4 mix shifts, all "not flagged": N3-04 (November 2025, YC-001 → KB-120) · N3-08 (February 2026, YF-002 → KB-120) · N3-13 (March 2026, YC-001 → KR-089) · N3-29 (August 2026, YC-001 → PS-025). The customer's basket also moved on its own that month, so the source product's share did not fall clearly below its usual level, or the target's share did not rise enough; the engine did not call these a shift |
| 2026-11-22 | October 2026 ↔ September 2026 (the opening screen) | `GET /api/kopru?ay=202610&karsi=onceki` | Gross margin TRY 22.93M → 15.89M (**−7.03M**; margin 25.0% → 20.7%) · volume −3.89 · mix −1.01 · price +0.72 (list +0.94, agreed −0.06, outside the agreement −0.16) · FX −0.12 (sales +0.13, imported material −0.25) · cost −2.73 · unexplained 0.00 · **STOP: TRY 3.20M**, price-unit errors in 3 products (largest: Hydraulic power unit 15 kW, seal set price unit 1 instead of 100, ×102) |
| 2026-11-22 | October 2026 ↔ October 2025 (did FX help us?) | `GET /api/kopru?ay=202610&karsi=gecen_yil` | Gross margin TRY 20.08M → 15.89M (−4.19) · price +10.26 (list +11.05) · cost −12.82 · **FX on sales TRY +3.08M, on imported material TRY −2.87M: net TRY +0.21M** |
| 2026-11-22 | Screenshots are not edited | `powershell -File 04-finans/vitrin/ekran_al.ps1` | PNGs at 2880 px width from the running app's URLs (`?dil=`, `?odak=`, `?dilim=`, `?belge=`, `?maliyet=`, `?sekme=`), with a clean browser profile on every run |
| 2026-11-22 | No Turkish interface text on the English screen | text nodes (UI5 shadow DOM included) of 7 English views scanned in the running app for Turkish letters and common Turkish interface words: opening screen, price detail, invoices, journal entry, cost estimate, blind test, against last year | Turkish interface words: 0 in all 7 views · what remains with Turkish letters is data: the fictitious customer names and the company name |
| 2026-11-22 | The engine did not change after the exam | current SHA-256 of the engine files compared with `motor_sha256` in the exam report | 4 of 4 identical. What changed after the exam is outside the engine: the paragraph, the API, the interface, the showcase files |
