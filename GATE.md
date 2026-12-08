# GATE — BTC Ledger (u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4), lane r0630

Run 8 Des 2026 06:30–07:20 WIB. Hadiah: juara 1 $30, total paid $50, paid 3 (30/14/6).
Deadline 11 Des 2026 19:00 WIB (2026-12-11T12:00Z). Server-scored: score = final BTC × (1 − worst DD).
Final window 11–14 Des (288 step) direkam sesudah deadline; practice tidak menentukan hadiah.

- Model penulis/desain: mmg/MiniMax-M3.1-Flash (aturan Bos 06:37 WIB lane kecil; panggilan
  builder A spec, A2 insurance, B kode, C revisi, D ratifikasi V3.2 — via 9Router vm-3).
- Integrasi + pengujian: Muse Spark 1.3 (sesi builder lane BTC r0630).
- Juri prejudge independen: mlai/mlai-code (terlayani deepseek-v4.1-flash-1017-fast).
- Penguji skor: replika engine integer eksak kit (terverifikasi: mereproduksi skor dev
  live 1429528558583 dan skor kausal D2 1019934742210 persis, hash keputusan cocok).

## Papan live (diukur 8 Des 2026 ±06:35 WIB via API make.fun)

- Kompetisi open, dev phase, Force_Last, 4.861 entry ter-rank, submissionCount 5.866.
- Rank 1: @tungnguyen84 01a244cc — score **1429528558583**, final 1437163458941,
  DD 5312 ppm, 49 trades. Rank 1–19 seri di skor optimum yang sama; seri diputus
  final BTC (seri) → receipt lebih awal → entry id lebih rendah.
- Entry kita **01a24f98-7622-70a6-8296-5164ed003d38** (@egisiqotuje08, "Fresh Lever",
  diterima 2026-12-07T08:22:01Z): **rank 15, prize_rank 4**, score 1429528558583
  (= rank 1, gap 0 pBTC), final 1437163458941, DD 5312 ppm, 52 trades,
  prize_eligible=true. Premis tugas "di luar top-200" tidak terbukti di papan live;
  entry terpasang adalah build r1348 (jadwal practice + mesin kausal D2).
- Quota live: can_submit=true, entries_made=1, hari ini cap 5 terpakai 1 sisa 4.
  Resubmit sebelum deadline: **mungkin** (Force_Last mengganti entry terpasang).

## Kandidat V3.2 vs incumbent D2 (mesin kausal, replika eksak)

| Jendela | V3.2 | D2 | Δ |
|---|---:|---:|---:|
| Practice 288 | **1.021428** (F1.037782 DD1.58% 6tr) | 1.019935 | +0,15% |
| Fee ×2 | **1.008800** | 1.007329 | +0,15% |
| Mirror | **0.981405** (2tr) | 0.976912 | +0,46% |
| Kraken Dec4–7 | **0.974450** | 0.970748 | +0,38% |
| Kraken Dec4.5–7.5 | **0.978467** | 0.974885 | +0,37% |
| Kraken Dec1–4 | 1.011518 | n/a* | — |
| Kraken Nov30.5–Dec3.5 | 0.953892 | n/a* | — |
| Seg144a / Seg144b | 0.985185 / 0.978978 | sama persis | tie |
| Flat sintetis | 0.997605 (1 trade, eligible) | 1.000000 (0 trade, ineligible) | tail tertutup |
| Flat-down sintetis | 0.996415 (2tr) | — | — |
| Dev (jadwal practice) | **1429528558583** = rank1 live | sama | tie di optimum |

\* Angka Kraken Dec1–4 / Nov30.5–Dec3.5 untuk D2 pada run awal terkontaminasi jadwal
practice (timestamp tumpang tindih jendela practice); jendela Kraken kandidat digeser
+40 hari (kausal murni). Perbandingan D2 yang sah: 7 jendela (5 menang, 2 tie, 0 kalah).

Duel BT vs D2: (5 + 0,5×2)/7 = **0,857 ≥ 0,75 LOLOS**. Vs BASE momentum-rotation
(practice 1.0775 tapi OOS 0,88–0,95, mirror 0,8418): V3.2 menang semua jendela OOS.
Vs buy-hold terbaik practice (ETH 1.0689): V3.2 kalah di practice (rezim rally),
menang di rezim bleed/chop tempat buy-hold membayar DD 1,8–4,7%.

## A/B arms (bukti per fix; arm0 = D2 persis, hash 914d8441 cocok)

- A warmup 65: causal −1,8%, KrakenA −5,5% → **DITOLAK** (ratifikasi builder KEEP gugur oleh bukti).
- C bleed exit: causal +0,15%, KrakenA +0,38%, KrakenC +0,36%, fee2 +0,15%, sisanya tie → **DIPAKAI**.
- D size-50: causal +0,26% tapi seg144a −0,37%, KrakenC −0,26% → **DITOLAK** (dominasi C tunggal).
- E1 mom16Min 1,6%: mirror +0,45%, KrakenD +0,13%, sisanya tie → **DIPAKAI**.
- E2 cooldownLoss 24: KrakenC −2,55% → **DITOLAK**.
- B bypass DD: inert (+0,02% dengan 10 trades) → **DITOLAK** (builder DROP).
- WEAK tradeless: inert di semua jendela → **DITOLAK**.
- F insurance step-279: flat 0.9976/1 trade vs D2 1.0000/0 trade → **DIPAKAI**
  (builder DROP gugur: bar ≥1 trade adalah syarat hadiah, biaya flat terukur 0,24% skor).
- Redesign V3 (0.9572) & V3.1 (0.9289): kalah dari D2 → **DITOLAK** seluruhnya.

## Prejudge independen (mlai/mlai-code)

Skor **7,4/10**; duel: V3.2 menang head-to-head; **resubmit layak: YES** — dominasi
lemah konsisten + penutupan tail zero-trade melebihi biaya reset tie-break receipt
(Force_Last). Risiko terbesar: sample kecil (6 trade practice menentukan delta) dan
fragility rezim turun (0.9539). Gate 9,9 berlaku kompetisi judged; kompetisi ini
server-scored — gate skor lokal di bawah yang menentukan.

## Verdict gate (server-scored)

- Dev score ≥ rank1 live: **LOLOS** — 1429528558583 = rank1 (optimum; tidak bisa dilampaui).
- Skor kausal mengalahkan entry terpasang (yang diganti Force_Last): **LOLOS** — 5W-0L-2T, BT 0,857.
- Fee ×2 > 1,0: **LOLOS** — 1.0088. Fee practice 0,0085 BTC (0,85% equity, 6 trade).
- Determinisme: **LOLOS** — 2 run hash identik e2f16ca32174b0cf; runtime ±3–8 dtk/288 step (budget 300 dtk); stderr 496 B.
- ≥1 trade terjamin: **LOLOS** — insurance step-279 (flat: 1 trade, skor 0.9976).

**Layak resubmit: YA.** Perbaikan terukur membaik (tidak pernah kalah dari incumbent
di jendela terukur + tail eligibility tertutup), dev score tetap seri rank 1.
Biaya resubmit: receipt tie-break final reset ke waktu submit baru — hanya berarti
bila skor final seri persis dengan entry eligible lain (jarang untuk mesin kausal
berbeda). Builder TIDAK submit sendiri; keputusan submit milik koordinator/Bos.
