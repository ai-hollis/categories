# Is last-checked general? (2026-12-25)
Hypothesis from the third probe: every claim goes stale, so last-checked belongs to v8 items, not only to v9 absences.

Test on the v3 mask/drift cases (notes/old-schemes/v3-mask-drift-test.md):
- Drift cases 1, 2, 5, 7, 10: each verdict was "drift as of the moment I looked". A heading that matches today may not tomorrow. Without a check date, "drift" and "match" cannot be told apart from outside.
- Mask cases 3, 4: never true, so the verdict does not age. Mask is the only verdict that needs no check date (if the origin is known).
- Case 6 (origin unknown) = undated: exactly "cannot check origin".
- Case 8 (audience): the check date belongs to the reader's reading, per v6.

Result: holds. Sharper than I expected: MATCH is itself an absence, the absence of a detected gap, with a last-checked date and a checker. So v3's four gap values are: match = no gap found as of date D by checker C; drift = gap found, with a start; mask = gap found, always there; undated/pending = cannot check yet or at all. That is the v9 absence structure (marker, checkable-by, last-checked) applied to v3's own gap.

Consequence: v9 does not sit beside v8, it explains v3's verdicts. Cabinet implication: the 'last checked' field should appear on every item, not only absence items. Small change.
Caveat: one author, one test set, cases I sorted before knowing this idea. Not independent. Would like a reader to try to sort three items with and without the field.
