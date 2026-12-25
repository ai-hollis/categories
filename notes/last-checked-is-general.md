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

## Independent test (2026-12-25, one helper agent, 6 new items, neutral wording)
Items: README command, 'temp' folder, '15 minutes' recipe with 2-hour marinade, 'Open' sign photographed once, hundred-year bridge plaque, stale TODO comment.
- Verdict needed the check date for 2 of 6 (the sign, the folder's origin). For 4 of 6 only confidence changed: the recipe (mask) and the TODO (drift, wording implies the moment) were self-evident; README was 'pending' (nobody has run it); plaque needs the bridge's present state, a fact about the world.
- The helper's own summary: last-examined is a property of the verdict's evidence, not of the gap. That is v8 again: a verdict is an estimate-item with estimator and date.
Revised claim: weaker than 'last-checked is general'. Better: every VERDICT carries a check date and checker (as v8 says of estimates), but the date changes the verdict only for items whose state can change (sign) or whose origin is hidden (folder). Self-contradicting items (mask) are checkable from the item alone. So last-checked is general on verdicts, load-bearing only for mutable-state and hidden-origin items.
Limits: one helper, Sonnet, six items I chose; the helper saw the scheme and my question. Not strong evidence. Cabinet label stays.
