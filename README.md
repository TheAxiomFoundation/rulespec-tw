# rulespec-tw

Taiwan (Republic of China) RuleSpec encodings — **bounded local pilot**.

> **This is a pilot, not coverage.** One firm-level credit: the Statute for
> Industrial Innovation (產業創新條例) Article 10-1 investment tax credit for
> smart machinery, 5G, cyber security, AI products or services and energy
> saving, with the computation rules of its implementing regulation. Nothing
> here is certified, complete, or fit for tax filing. `app_visibility` is
> `experimental`.

## Status

- Private GitHub repository (created 2026-11-25 on Pavel's go-ahead). Making it
  public, like the other pilots, waits for Max's go-ahead on the new jurisdiction.
- Source text: axiom-corpus draft PR #1015 (`tw/statute` and `tw/regulation`
  at version `2026-11-25-tw-industrial-innovation`). The scopes are not signed
  or released, so `.axiom/toolchain.toml` cannot exist yet and the current
  shared validator cannot run here.
- Modules come from `axiom-encode encode <citation> --backend codex` on a
  **local bootstrap build** of axiom-encode ref `55beb160` plus one fix for
  Chinese numerals (version `0.2.1197.101`), the same route the Israel pilot
  used before its corpus release existed. See `docs/ENCODING-GAPS.md`.

## Layout

```text
tw/statutes/j0040051/10-1.yaml              Art. 10-1 credit (encoder, run 85ce0562) + .test.yaml
tw/regulations/j0040062/9.yaml              reg. Art. 9 spend band + NT$1B transitional limit (run 275ef5bd) + .test.yaml
docs/ENCODING-GAPS.md                       what is provisional, assumed, open
docs/hand-calculated-firm.md                the M2 hand-curated firm, with arithmetic
```

The Chinese text in the corpus is the authority. English names and summaries
are working aids.

## Run the tests (local bootstrap toolchain)

```bash
cd ~/axiom-encode-bootstrap
uv run axiom-encode test --root ~/TheAxiomFoundation/rulespec-tw/tw \
  --axiom-rules-engine-path ~/axiom-rules-engine-bootstrap
```

Result on 2026-11-25: 2 files, 12 cases pass, including
`hand_calculated_firm_ai_servers_2026` (NT$1,800,000).
