# rulespec-tw Agent Notes

> Single source of truth for agent instructions. `CLAUDE.md` points here.

Taiwan RuleSpec encodings for a bounded pilot: the Statute for Industrial
Innovation Article 10-1 investment credit (pcode J0040051) and its MOEA + MOF
implementing regulation (pcode J0040062).

## Do

- Treat this as a pilot. Never write completeness, certification, or
  fitness-for-use language.
- Encode from the **Chinese** text captured in axiom-corpus (law.moj.gov.tw).
  The English translation on law.moj.gov.tw/ENG is unofficial and is never the
  authority.
- Produce every module through the encoder. Fix a defect with a findings file
  and another encoder round, not by editing the YAML. Hand work is limited to
  test fixtures (such as the hand-calculated firm) and docs.
- Keep proof excerpts verbatim substrings of the captured provision.
- Keep administrative eligibility facts as inputs: no serious environmental,
  labour or food-safety violation in three years, plan approved by the
  competent authority, item category qualifies, own use, brand new.
- Record every assumption and open question in `docs/ENCODING-GAPS.md`.

## Do Not

- Do not make the repository public or push to `main` without Pavel's explicit go-ahead.
- Do not add `.axiom/toolchain.toml` until a signed `tw` corpus release exists.
- Do not take a rule from KPMG, EY, Deloitte or other secondary summaries.
  They are comparison references only.
