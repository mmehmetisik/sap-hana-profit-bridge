# Evidence

Every number in the README is listed here with the command that produced it. A number without a command
is not published. Commands run from the project root with the virtual environment active and
`PYTHONPATH=.;04-finans`. For format and reference facts, the "command" column holds the source.

**Development vs. exam.** The rules and thresholds were developed on seeds 101, 102 and 103. The README uses only
the numbers of **exam 2**. Exam 1 and the development numbers are kept here for the record.

**Two exams.** Exam 1 ran once on 22 November 2026 (seed 20261122, four cause types). The "increase not passed on"
control and the fixed-contract-price trap were added after it; that changed the engine, so the development seeds ran
again and exam 2 ran once on a new seed (20261123). The exam script refuses a seed it has seen and a second run.

The engine's source code is not in this repository; the commands document how each number was produced.

## Sources and setup

| Date | Claim | Command / source | Result |
|---|---|---|---|
| 2026-11-22 | Price-volume-mix split | OpenTuition ACCA PM notes (chapter 14) and glossary pages | Sales variance = price + volume; volume = mix + quantity; valued at standard unit margin. No official ACCA article found: 🟡 in RULES.md |
| 2026-11-22 | SAP tables and fields | LeanX reference pages: VBRK, VBRP, KONP, A004, A005, A007, MBEW, KEKO, CKIS, MARA, MAKT | All required fields exist (e.g. VBRK-KURRF "exchange rate for FI postings", VBRP-WAVWR "cost in document currency", CKIS-PEINH "price unit", CKIS-TPREIS "price in transaction currency"; A005 = A004's fields plus KUNNR). LeanX has no ACDOCA page (404): for ACDOCA-MSL only SAP KBA 3404941 → 🟡 |
| 2026-11-22 | Customer-specific price table | SAP Library 4.7 "Condition Tables" | Table 005 is "the table for customer/material condition records in Sales"; its key: sales organisation, distribution channel, customer, material |
| 2026-11-22 | Access sequence | SAP Library 4.7 "Meeting Managerial Requirements" | Access conditions become more general going down; with *Exclusive* set the search stops at the first valid record. That the standard PR00 access sequence puts A005 before A004 was found only in a community source → 🟡 in RULES.md |
| 2026-11-22 | K007 customer discount | SAP Library 4.6C "Surcharges and discounts" | K004 material discount, K005 customer-specific material discount, K007 customer discount (percent). K007's access to A007 could not be verified → 🟡 |
| 2026-11-22 | COGS split | SAP Learning: "Valuating deliveries with cost component split" | In S/4HANA the goods issue can post cost of goods sold split by cost component; margin analysis lives in ACDOCA |
| 2026-11-22 | Turkish chart of accounts | Alomaliye (Uniform Chart of Accounts) · Muhasebenews (152 posting examples) | 620 cost of goods sold (own products), 152 finished goods; selling own products: debit 620 / credit 152 |
| 2026-11-22 | Rules in one file, with sources | `python -m kopru kurallar` → `RULES.md` | 14 source rows: 3 verified, 6 secondary source, 5 assumptions · 10 formulas · 16 products · 5 hidden cause types |
| 2026-11-22 | HANA up | Label check on the container (`.Config.Labels`), kernel settings, `docker start`, `python -m ortak.hana.bekle` | HANA ready (76 s), HANA 2.00.088 |
| 2026-11-22 | The shared data is not enough on its own | shared ledger ACDOCA, SKAT, BKPF | 80 customers (60 TRY, 12 USD, 8 EUR) · 9,246 sales invoices (7,254 domestic, 1,215 USD, 777 EUR), each with a single revenue line · no products, quantities or costs; no 620 account in the chart |
| 2026-11-22 | The product layer ties to the shared ledger | `python -m uretim.temel --tohum 101` · `test_her_fatura_ortak_satis_satirina_kurusu_kurusuna_esit` | In all 9,246 invoices the items add up to the shared revenue line (TRY and document currency) · monthly sales identical to the shared ledger (e.g. September 2026 TRY 91.63M, October 2026 TRY 76.92M) |
| 2026-11-22 | Separate schema; the reader cannot change the ledger | `python -m uretim.yukle --tohum 101` · `test_okuyucu_deftere_yazamaz` | Schema KARLILIK (owner FINANS) · unbalanced documents 0 · reader `DELETE FROM ACDOCA` → `insufficient privilege` |

## Development seeds, exam 2 engine (not used in the README)

Each run builds the world, adds the causes, loads HANA and takes the bridge (previous month and same month last year)
and the findings for the 12 test months; report `rapor/kortest_gelistirme_{seed}.json`.

| Date | Claim | Command | Result |
|---|---|---|---|
| 2026-11-22 | The answer key is consistent | `python -m uretim.nedenler --tohum 101` (102, 103) | 50 hidden causes per seed (12 + 10 + 10 + 8 + 10) and 16 traps (8 new discount agreements, 8 fixed contract prices) · in all 28 months the causes' effects add up to the difference between the two worlds' gross margin, to the kuruş |
| 2026-11-22 | Blind test, development | `python -m uretim.kortest --tohum 101` / `102` / `103` | Hidden causes **139/150**: discount outside the agreement 36/36 · cost increase 30/30 · mix shift 19/30 · data error 24/24 · increase not passed on 30/30 · correction month flagged too 19/19 |
| 2026-11-22 | Labels, development | same | Discount outside the agreement 119/119 · increase not passed on 74/74 · suspected data error 43/43 · unusual cost change 30/30 (false alarms 0) |
| 2026-11-22 | Traps, development | same | False alarm on fixed contract prices 0/24 (the exam 1 engine would have alarmed on 20/24) · false "outside the agreement" on new discount agreements 0/24 · false "data error" on real large cost increases 0/15 · false "outside the agreement" on exports 0 · unplanted basket shifts found 14 · 10 · 15 |
| 2026-11-22 | Bridge, development | same | 72 bridges: largest residual TRY 5.4e-26 · largest difference to the ledger TRY 0.00 · one bridge with findings median 0.30–0.34 s, at most 4.20 s |
| 2026-11-22 | The accuracy each label states (fixed before exam 2) | `python -m uretim.etiket_araligi` | Lower bound of the development 95% Wilson interval, rounded down to a whole percent: discount outside the agreement 96% (119/119 → 96.9%) · increase not passed on 95% (74/74 → 95.1%) · suspected data error 91% (43/43 → 91.8%) · unusual cost change 88% (30/30 → 88.6%) |

## Tests (before exam 2)

| Date | Claim | Command | Result |
|---|---|---|---|
| 2026-11-22 | Tests | `cd 04-finans` · `..\.venv\Scripts\python -m pytest -q` | **25 passed** (106.5 s): 9 formula tests in a hand-calculated small world in its own schema (including: an invoice still at the old list price is found as "increase not passed on" with its amount, and a fixed contract price raises no alarm) · 10 data tests (shared data unchanged, every invoice equals the shared revenue line, COGS = quantity × cost estimate, every document balances, the key is consistent, every cause type appears in October, the contract trap reaches HANA as A005 records, the key is not in HANA, the reader cannot write, the engine does not import the generator) · 6 API and paragraph tests |
| 2026-11-22 | Part 1 and the shared data still pass | `python -m pytest -q` (project root) | 33 passed (25.5 s) |
| 2026-11-22 | The tests really measure | `cd 04-finans` · `..\.venv\Scripts\python -X utf8 tests\geri_al.py` (a fix is reverted temporarily, its test runs, the file is restored, SHA-256 compared) | **7/7** red when reverted, green when restored, files identical: list price validity date · a new slice's margin not written to the bridge · price valued at this month's rate · a data error also counted as an unusual cost · mix-shift target = lowest-margin product · **PR00 read without the contract price (A005)** → `test_sozlesmeli_sabit_fiyatta_alarm_yok` · **lines at an old list price not searched** → `test_zam_yansimadi_eski_liste_fiyatindan_bulunur` |

## Exam 2 (the numbers used in the README)

All tests were green before the exam (25 for this project · 33 for Part 1 and the shared data). Seed 20261123 had never
been run and ran once (22 November 2026). The SHA-256 of the engine files was taken at the start and at the end of the
run, identical (`motor_kosu_boyunca_ayni: true`). First 12 characters: `kopru.sql 5d1f06a669ce` ·
`sema_karlilik.sql 27225da97c2d` · `motor.py 043349a0d660` · `kurallar.py 7be9695edc65`. The paragraph, the API and the
interface are presentation and do not change the scored findings. Full console output: `rapor/kortest_sinav2_cikti.txt`.

| Date | Claim | Command | Result |
|---|---|---|---|
| 2026-11-22 | Exam world | `python -m uretim.kortest --tohum 20261123 --sinav` | August 2024 – 20 November 2026 · 9,246 invoices · 29,821 billing items · 237,611 journal lines · 2,240 cost estimate items · 8 contract price records (A005) · test window November 2025 – October 2026 (12 months) · **50 hidden causes** (12 + 10 + 10 + 8 + 10) · 16 traps · key consistent |
| 2026-11-22 | Hidden causes | same | **45/50**: discount outside the agreement **12/12** · cost increase **10/10** · mix shift **5/10** · data error (price unit) **8/8** · increase not passed on **10/10** · the month a data error was corrected flagged too 5/5 |
| 2026-11-22 | Amounts | same · `rapor/kortest_sinav2_nedenler.csv` (engine ↔ key on the causes found) | Increase not passed on: largest difference TRY 0.00 · discount outside the agreement: largest difference TRY 43.23 (0.10%) · data error TRY 57.97 · cost increase: largest deviation 1.21% (imported item: the engine uses A's costing rate, the key B's) · mix shifts found: median error 16%, at most 43% |
| 2026-11-22 | What each label says ↔ what was measured | same · `python -m uretim.etiket_araligi` | Discount outside the agreement 96% → **42/42** (95% interval 91.6–100%) · increase not passed on 95% → **24/24** (86.2–100%) · suspected data error 91% → **13/13** (77.2–100%) · unusual cost change 88% → **10/10** (72.2–100%) · **4/4 stated rates inside their exam intervals** |
| 2026-11-22 | Traps | same | False "increase not passed on" or "outside the agreement" on fixed contract prices **0/8**; the exam 1 engine (list price A004 only; e ≥ 1 point and ≥ TRY 10,000 in a month) would have alarmed on **5/8** · false "outside the agreement" on new discount agreements **0/8** (6 seen as agreed discounts) · false "data error" on real cost increases above 25% **0/7** · false "outside the agreement" on export sales moving with FX **0** |
| 2026-11-22 | Unplanted findings | same | Basket shifts that were not planted but are really in the data: 12 |
| 2026-11-22 | Bridge | same | **24 bridges** (12 months × previous month and same month last year): largest residual **TRY 2.9e-26** · largest difference to the ledger (600/601, 620) **TRY 0.00** |
| 2026-11-22 | Speed | same | One bridge with findings (in HANA): median **0.24 s** · at most 1.84 s |
| 2026-11-22 | What it missed (with the reason) | same · `rapor/kortest_sinav2_nedenler.csv` | 5 mix shifts, all "not flagged": N3-05 (November 2025, YC-001 → HS-080) · N3-16 (March 2026, YF-002 → PS-025) · N3-20 (April 2026, YC-001 → HS-080) · N3-33 (August 2026, YC-001 → HS-080) · N3-38 (September 2026, YF-002 → KB-120); three of them the same customer (0001000007). The customer's basket also moved on its own that month, so the source product's share did not fall clearly below its usual level, or the target's share did not rise enough |
| 2026-11-22 | October 2026 ↔ September 2026 (the opening screen) | `GET /api/kopru?ay=202610&karsi=onceki` | Gross margin TRY 23.92M → 17.41M (**−6.51M**; margin 26.1% → 22.6%) · volume −4.09 · mix +0.33 · price +0.82 (list +0.93, agreed −0.01, increase not passed on −0.05, outside the agreement −0.05) · FX −0.12 (sales +0.13, imported material −0.26) · cost −3.44 · unexplained 0.00 · **STOP: TRY 2.15M**, price-unit errors in 3 products (largest: Bearing kit, seal and fastener set price unit 10 instead of 100, ×10.2) · increase not passed on: 2 customers, largest Sedir Gıda Sanayi (still at the September 2026 price, 6 invoices) · largest discount outside the agreement: Kristal Yapı Elemanları, Filter cartridge, since 8 October, 10%, 3 invoices |
| 2026-11-22 | One customer without the increase | `GET /api/dilim?ay=202610&kunnr=0001000058&matnr=PS-025` | 4 invoice lines, 6–14 October: price (PR00, list A004) TRY 16,569.00 · agreed 12% · net price TRY 14,294.72 = September list price TRY 16,244 × 0.88 · old price month 2026-09 |
| 2026-11-22 | October 2026 ↔ October 2025 (did FX help us?) | `GET /api/kopru?ay=202610&karsi=gecen_yil` | Gross margin TRY 19.85M → 17.41M (−2.44) · price +10.25 (list +10.58) · cost −11.47 · **FX on sales TRY +2.59M, on imported material TRY −2.69M: net TRY −0.10M** |
| 2026-11-22 | Screenshots are not edited | `powershell -File 04-finans/vitrin/ekran_al.ps1` | PNGs at 2880 px width from the running app's URLs (`?dil=`, `?odak=`, `?dilim=`, `?belge=`, `?maliyet=`, `?sekme=`), with a clean browser profile on every run; the items shown (largest discount, largest old price, largest data error) are read from the API |
| 2026-11-22 | No Turkish interface text on the English screen | text nodes (UI5 shadow DOM included) of 8 English views scanned in the running app for Turkish letters and common Turkish interface words: opening screen, price detail, invoices, invoices at an old price, journal entry, cost estimate, blind test, against last year | Turkish interface words: 0 in all 8 views · what remains with Turkish letters is data: the fictitious customer names and the company name |
| 2026-11-22 | Demo video | `sha256sum` · `ffprobe` · `ffmpeg -af ebur128=peak=true` · 8 frames extracted and read one by one | `video/sap-hana-profit-bridge-en-voiced.mp4`: 52.6 s, 1920×1080, 30 fps, H.264 + AAC · −18.1 LUFS, true peak −2.0 dBFS · every number on screen matches the exam 2 rows above (STOP TRY 2.15M, 23.92 → 17.41, invoices at the September 2026 price, net TRY 14,294.72, 45/50, labels 42/42 · 24/24 · 13/13 · 10/10) · voice: Kokoro (af_heart), generated locally |
| 2026-11-22 | The engine did not change after exam 2 | current SHA-256 of the engine files compared with `motor_sha256` in `rapor/kortest_sinav2.json` | 4 of 4 identical. What changed after the exam is outside the engine: the interface, the screenshots, the showcase files |

## Exam 1 (22 November 2026, four cause types — for the record)

Exam 1's world is no longer loaded in HANA; its reports stay in `rapor/kortest.json` (with `_nedenler.csv`,
`_bulgular.csv`, `_kopruler.csv`, `_cikti.txt`), its development runs in `rapor/sinav1/`. Engine at the time (first 12
characters of SHA-256): `kopru.sql f4013a28192e` · `sema_karlilik.sql 5d7f822dd2ac` · `motor.py 0414d35e75ba` ·
`kurallar.py 52169ef05f0b`, identical at the start and the end of the run.

| Date | Claim | Command | Result |
|---|---|---|---|
| 2026-11-22 | Development (seeds 101–103, exam 1 engine) | `python -m uretim.kortest --tohum 101` / `102` / `103` | Hidden causes 108/120 (discount 36/36 · cost 30/30 · mix 18/30 · data error 24/24) · labels 119/119, 43/43, 30/30 · traps 0/24, 0/16, exports 0 · 72 bridges, largest residual 4.2e-26, ledger difference 0.00 |
| 2026-11-22 | Exam world | `python -m uretim.kortest --tohum 20261122 --sinav` | 9,246 invoices · 29,899 billing items · 238,079 journal lines · 40 hidden causes (12 + 10 + 10 + 8) · 8 traps |
| 2026-11-22 | Hidden causes | same | **36/40**: discount outside the agreement 12/12 · cost increase 10/10 · mix shift 6/10 · data error 8/8 · correction month 5/5 |
| 2026-11-22 | Labels | same | Discount outside the agreement 96% → 30/30 (88.6–100%) · suspected data error 91% → 13/13 (77.2–100%) · unusual cost change 88% → 10/10 (72.2–100%) · 3/3 inside |
| 2026-11-22 | Traps | same | New discount agreements 0/8 · real cost increases above 25% 0/6 · exports 0 · unplanted basket shifts 12 |
| 2026-11-22 | Bridge and speed | same | 24 bridges, largest residual TRY 2.9e-26, ledger difference TRY 0.00 · median 0.13 s, at most 0.76 s |
| 2026-11-22 | What it missed | same | 4 mix shifts, all "not flagged": N3-04, N3-08, N3-13, N3-29 |
| 2026-11-22 | October 2026 in exam 1's world | `GET /api/kopru?ay=202610&karsi=onceki` (at the time) | Gross margin TRY 22.93M → 15.89M (−7.03M) · STOP TRY 3.20M · price +0.72 (list +0.94, agreed −0.06, outside −0.16) |
