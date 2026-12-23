# Encoding gaps, assumptions and open questions

Every item has an id. "Verified" means checked against the Chinese text on
law.moj.gov.tw as captured on 2026-11-25. "Assumed" means a reading the text
does not settle; it needs a Taiwan tax adviser or an official worked example.

## How the content was produced

### `bootstrap-encoder-ref` — local encoder build, not a released one
Current axiom-encode requires a signed corpus release for the jurisdiction
(`.axiom/toolchain.toml`). No `tw` release exists: the ingest (axiom-corpus
draft PR #1015) is not signed, locked or published. The Israel pilot met the
same block and used ref `55beb160`, which reads local corpus provisions. This
pilot does the same, plus one local fix:

| commit (local branch `tw-bootstrap-chinese-numerals` in `~/axiom-encode-bootstrap`) | subject |
| --- | --- |
| `1a2f6ad05` | Ground numbers Chinese statutes write in characters (0.2.1197.101) |

The fix reads 百分之五 as 5 and 0.05, numeral runs such as 二十億 (2e9), 一百萬
(1e6) and 一百十四 (114), and a 民國 year as its Gregorian year (114 -> 2025).
Without it, no rate or threshold in the Chinese text can be grounded. It must
be ported to axiom-encode main before a signed re-encode. The engine used is
`axiom-rules-engine` `de0efdc` (2026-07-10), built locally, plus local commit
`57a5d34` (branch `tw-bootstrap-twd-currency` in `~/axiom-rules-engine-bootstrap`)
that seeds the `TWD` currency unit. Engine main has no `TWD` either (it has
`ILS`, engine#169), so an upstream engine PR is needed before CI can run here.

Model: `gpt-5.5` (the bootstrap default) is not available on the account, so the
runs used `gpt-6-luna` (rounds 1-4) and `gpt-6-sol` (the passing rounds), the
current encoder's default and escalation models.

### `encoder-runs` — what produced each module
| module | run id | model | rounds | result |
| --- | --- | --- | --- | --- |
| `tw/statutes/j0040051/10-1.yaml` | `85ce0562` | gpt-6-sol | 5 (findings file grew each round) | compile, CI, 6/6 grounded, 4/4 reviewers, generalist 8.0 |
| `tw/regulations/j0040062/9.yaml` | `275ef5bd` | gpt-6-sol | 2 | compile, CI, 3/3 grounded, 4/4 reviewers, generalist 7.5 |

The findings files were passed with `--allow-context`; they live outside the
repo in `~/.axiom/workspace/tw/` (`findings-article-10-1.md`,
`findings-regulation-9.md`). The hand-calculated firm case at the end of
`10-1.test.yaml` is a hand-written fixture; everything else is encoder output.

### `escaped-cjk-excerpts` — cosmetic
Proof excerpts in `10-1.yaml` are written as `\uXXXX` escapes. They decode to
the verbatim Chinese text and proof validation passes. The Israel pilot's fix
`c08cb0c0` ("Stop an encoding from landing in escapes") is not in this bootstrap.

### `modules-not-composed`
`10-1.yaml` takes the spend and its own band check; `9.yaml` checks the band
after subsidies and the NT$1 billion transitional limit. No composition joins
them yet, so a caller must run both and require both eligibility judgments.

### `no-apply-manifests` — modules were not applied with a signed manifest
`encode --apply` needs an apply signing key. None was used. The modules were
copied from the encoder output directory; the run ids are in each section
below. A Path R re-encode at a pinned ref, after a `tw` release exists, is the
fix.

## Rule readings

### `spend-band-inclusive` — verified
Statute: "新臺幣一百萬元以上、二十億元以下". In Taiwan legal usage 以上 and 以下
include the bound. The band is NT$1,000,000 <= spend <= NT$2,000,000,000
(not "< NT$2 billion" as the pilot background note said).

### `spend-above-cap` — assumed
The text sets a band ("範圍"), not a cap. Two readings: (a) spend above
NT$2 billion makes the firm ineligible for the year; (b) only NT$2 billion of
the spend counts. Practitioner summaries of the earlier NT$1 billion version
read it as (b). **The encoded modules follow (a)**: spend above NT$2 billion
fails the band and the credit is 0. M3 found no source either way (`docs/m3-comparison.md`); still open.

### `three-percent-is-a-pool` — verified reading, differs from background note
Statute item 2: "於支出金額百分之三限度內，自當年度起三年內抵減各年度應納營利事業所得稅額".
Regulation Art. 9 item 2: "以支出金額百分之三自交貨當年度起三年內抵減".
The 3 percent is one pool spread over three years, each year still under the
30 percent cap. The pilot background note ("3% in each of three years") is not
what the text says. Same structure as the Art. 10 R&D credit (15% vs 10%, MOF e-Tax Q&A 2506).
EY Taiwan's 2025-06-10 case 2 confirms the pool reading (1.2M + 1.5M + 0.3M).

### `transitional-order-cap` — verified
Regulation Art. 9 para. 2: for items ordered up to 2024-12-31 under the
2022-07-04 regulation and delivered from 2025-01-01 (Art. 8 para. 2), the spend
limit is NT$1 billion. The order date decides the limit; the delivery year
decides the credit year (Art. 9 para. 5).

### `non-calendar-fiscal-year-proration` — not encoded
Regulation Art. 9 para. 3 prorates the 2024 (民國 113) limit between NT$1 billion
and NT$2 billion by months for non-calendar fiscal years, and Art. 13 para. 2
prorates the limit when the fiscal year changes. Out of scope for the pilot
firm (calendar year).

### `combined-cap-ordering` — assumed
Art. 10-1 para. 2 and regulation Art. 11 cap all investment credits together
at 50 percent of tax payable. The text does not order the credits. The pilot
takes other credits used in the year as an input and gives this credit the
room that is left. The "last credit year, no limit" exception (但書) is an
input flag.

### `tax-payable-definition` — input
Regulation Art. 10: tax payable = tax on assessed taxable income at the
Income Tax Act rate plus the surtax on the prior year's undistributed
earnings. The pilot takes the sum as one input.

### `administrative-eligibility-inputs` — by design
Inputs, not computed: no serious violation in 3 years (Art. 7), plan approved
(Art. 12), one application per tax year (Art. 13), item category and technical
elements qualify (Art. 2-6), own use and brand new, installation in Taiwan
(Art. 17), delivery within two years of order (Art. 8). Clawback on disposal
within 3 years (Art. 18) is not encoded.

## Source notes

- Statute J0040051 was last amended 2026-09-30 (民國 115 年 9 月 30 日) per the
  database header, later than the 2025-05-07 date in the pilot plan. The
  Art. 10-1 text captured on 2026-11-25 matches the plan's rule facts except
  for the two readings above. Check the article history before M3.
- Implementing regulation found: pcode **J0040062**, 公司或有限合夥事業投資智慧機械
  與第五代行動通訊系統與資通安全人工智慧產品或服務及節能減碳抵減辦法, last amended
  2025-11-27; in force 2025-01-01 to 2029-12-31 (Art. 21).
