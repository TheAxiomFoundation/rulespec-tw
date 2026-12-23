# M3: comparison against outside sources (2026-11-25)

Milestone M3 compares the encoded credit (`tw/statutes/j0040051/10-1.yaml`,
`tw/regulations/j0040062/9.yaml`) with sources outside this repository. The
statute and regulation text in the corpus stay the authority; the sources
below are checks, not law.

## Result

| Check | Source | Result |
| --- | --- | --- |
| Firm A, 5% option, 30% cap binds | hand calculation 1 (`docs/hand-calculated-firm.md`) | engine = hand: NT$1,800,000 |
| Firm B, 3% pool, pre-2025 order, subsidy, 50% cap binds | hand calculation 2, independent of Firm A | engine = hand: 2025 NT$25,000,000; 2026 NT$17,000,000 |
| EY case 1 (tax 15M/5M/5M) | EY Taiwan deck, 2025-06-10, slide 6 | engine = EY: option 1 NT$4,500,000; option 2 NT$3,000,000 |
| EY case 2 (tax 4M/5M/5M) | same, slide 6 | engine = EY: option 1 NT$1,200,000; option 2 1,200,000 + 1,500,000 + 300,000 |
| EY case 3 (tax 10M/5M/5M) | same, slide 7 | engine = EY: both options NT$3,000,000 |
| MOF business income tax e-filing software | Trade-Van / MOF `營利事業所得稅電子結(決)算申報繳稅系統` | **not run** (Windows only; see below) |

The EY cases are fixtures `ey_case_*` in `tw/statutes/j0040051/10-1.test.yaml`.
EY's case 2 shows that the 3 percent option is one pool used over three years
(1.2M + 1.5M + 0.3M = 3.0M), which is how the module encodes it. Run on the
local bootstrap toolchain: 2 files, 23 cases pass.

## Points the sources settle

| Point | Encoding | Evidence | Status |
| --- | --- | --- | --- |
| Band NT$1M to NT$2B, after subsidies | yes | statute; reg. Art. 9; EY slide 5 | confirmed |
| Pre-2025 orders limited to NT$1B inside the total | yes | reg. Art. 9 para. 2; KPMG e-Tax Alert 208 (snippet only, PDF 404) | confirmed by the text |
| 5% option: delivery year only, excess lost | yes | EY cases 1-2; Taipei NTA on the same structure for Art. 10 (經濟日報 2026-05-13) | confirmed |
| 3% option: one pool over three years | yes | statute; EY case 2 | confirmed |
| 30% of tax payable per year | yes | statute; EY | confirmed |
| 50% combined with other credits | yes | statute para. 2; reg. Art. 11; EY | confirmed |

## Points still open

- **Spend above NT$2 billion.** The text says the spend must be in the range
  ("...以上、二十億元以下之範圍"), which supports "ineligible" (the encoding).
  Advisers and the press call NT$2 billion a ceiling ("上限"). No source
  answers it. Ask MOEA 產業發展署 or a Taiwan tax adviser.
- **Order of credits under the 50 percent cap.** The encoding uses other
  credits first. No source states an order; the MOF software appears to let
  the filer enter the amount used per credit.
- None of the outside examples tests the 50 percent cap, the NT$2 billion
  bound or the NT$1 billion pre-2025 limit. Firm B is the only check of the
  first and third.

## Comparison engine: MOF e-filing software

- Download: tax.nat.gov.tw > 營利事業所得稅 > 營所稅結(決)算申報 > 軟體下載與報稅,
  installer `PIAInstall.EXE` (Windows only). Manual:
  https://download.tax.nat.gov.tw/pia/PIA-HELP.pdf.
- Screens: `產業創新條例第10條之1投資抵減稅額明細表` (manual p. 33) and the
  multi-credit schedule `各年度適用各項投資抵減稅額計算明細表` (page A3). KPMG
  names the credit schedule page A14 and the notification form page A10-1 for
  the 2025 (民國 114) return.
- The manual says the program computes the gross credit (`可抵減稅額`) and the
  balance left (`尚未抵減留抵稅額`). It does not say that it applies the 30% or
  50% caps or the band test. So it can check the rate and the pool balance,
  not the caps.
- To run: a Windows VM, manual entry of Firm A, Firm B and the EY cases, and a
  comparison of the computed gross credit and balance. Not done yet.

## Sources

- EY Taiwan, 營所稅申報大小事, 2025-06-10:
  https://www.ey.com/content/dam/ey-unified-site/ey-com/zh-tw/technical/taiwan-tax-alerts/documents/ey-gcr-tax-alert-20250610.pdf
- 經濟日報 quoting the Taipei National Taxation Bureau (Art. 10 R&D credit), 2026-05-13:
  https://money.udn.com/money/story/6710/9498438
- MOF e-Tax Q&A 2506 (Art. 10 is 15% / 10%, not 10% / 7%):
  https://www.etax.nat.gov.tw/etwmain/tax-info/understanding/tax-q-and-a/national/profit-seeking-enterprise-income-tax/reward-and-tax-credit/xx3nLmo
- KPMG Taiwan tax news update 2026-04-14 (return pages):
  https://kpmg.com/tw/zh/insights/tax/tax-news-update/202604.html
- KPMG Taiwan e-Tax Alert 208, 2025-12 (PDF returned 404 on 2026-11-25):
  https://kpmg.com/tw/zh/home/insights/2025/12/e-tax-alert-208.html
- MOF e-filing manual: https://download.tax.nat.gov.tw/pia/PIA-HELP.pdf
