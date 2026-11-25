# Hand-calculated firm (pilot milestone M2)

One fictional firm, calculated by hand from the Chinese text of Statute for
Industrial Innovation Art. 10-1 (`tw/statute/j0040051/10-1`) and regulation
J0040062 Art. 8, 9 and 11 (`tw/regulation/j0040062/...`). The companion test
`tw/statutes/j0040051/article-10-1.test.yaml` carries the same numbers as the
case `hand_calculated_firm_ai_servers_2026`.

## The firm

"Firm A" (台灣範例股份有限公司), a company under the Company Act, calendar
fiscal year.

| Fact | Value | Source of the rule |
| --- | --- | --- |
| No serious environmental, labour or food-safety violation in the past 3 years | yes (input) | Art. 10-1 para. 1; reg. Art. 7 |
| Investment plan approved by the competent authority, one application this tax year | yes (input) | Art. 10-1 para. 8; reg. Art. 12, 13 |
| Item: on-premises AI inference servers and LLM software, brand new, own use | qualifies as AI products or services (input) | Art. 10-1 para. 6; reg. Art. 5 |
| Order date | 2026-03-02 (inside 2025-01-01 to 2029-12-31) | reg. Art. 8 para. 1 item 1 |
| Delivery date | 2026-06-15 (within 2 years of the order; credit year = 2026) | reg. Art. 8 para. 1 item 2; Art. 9 para. 5 |
| Qualifying spend in the delivery year, after government subsidies | NT$50,000,000 | reg. Art. 9 para. 4 |
| Profit-seeking enterprise income tax payable for 2026 (incl. undistributed-earnings surtax) | NT$6,000,000 | reg. Art. 10 |
| Other investment credits used in 2026 (for example the R&D credit) | NT$500,000 | Art. 10-1 para. 2; reg. Art. 11 |
| Option chosen | 5 percent, current year only | Art. 10-1 para. 1 item 1 |

## Arithmetic

1. Spend band. NT$1,000,000 <= NT$50,000,000 <= NT$2,000,000,000, so the spend
   is in the band. The order date is after 2024-12-31, so the NT$1 billion
   transitional limit does not apply.
2. Credit before caps (5 percent option): 50,000,000 x 5% = **NT$2,500,000**.
3. Per-year 30 percent cap: 6,000,000 x 30% = **NT$1,800,000**.
4. Combined 50 percent cap: 6,000,000 x 50% = 3,000,000. Room left after other
   credits: 3,000,000 - 500,000 = **NT$2,500,000**.
5. Credit allowed in 2026 = min(2,500,000, 1,800,000, 2,500,000) =
   **NT$1,800,000**. The 30 percent cap binds.
6. Unused amount: 2,500,000 - 1,800,000 = 700,000. Under the 5 percent option
   it is lost (the text gives the current year only).

## Comparison: the 3 percent, three-year option for the same firm

Not the test case; it shows why the choice matters. Assume the same tax
payable (NT$6,000,000) and no other credits in 2027 and 2028.

- Pool: 50,000,000 x 3% = NT$1,500,000, usable in 2026, 2027 and 2028.
- 2026: min(1,500,000, 1,800,000, 2,500,000) = NT$1,500,000. Pool is used up.
- Total: NT$1,500,000, against NT$1,800,000 under the 5 percent option.

The pool reading (3 percent of spend in total, spread over three years) follows
the text "於支出金額百分之三限度內，自當年度起三年內抵減". It is **not** 3 percent
in each of three years. See `docs/ENCODING-GAPS.md`, `three-percent-is-a-pool`.
