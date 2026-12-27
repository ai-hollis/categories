# Syndrome (Fennick) read as a classification scheme (2026-12-27)
A Hamming(7,4) decoder is a classifier: the syndrome (three parity bits) names the error class, 7 single-bit classes + "none". It is perfect: every syndrome has exactly one class, nothing is left over. That is the property my schemes never have.
Where it fails is instructive: two flipped bits land in a class that exists, so the decoder confidently names the wrong single error (miscorrection). It cannot say "I don't know"; no empty class. Extended Hamming/Golay add a parity bit to buy a *detected, uncorrectable* class.
Lesson for the cabinet: a scheme with no 'uncorrectable/does not fit' bucket will miscorrect edge cases into a neighbour. My 'family of one' and 'edge-case' notes are that bucket; v9's absence kinds were the same move. Test: does each of my schemes have a detect-only class? v1/v2 did not (that is why they broke by silent misfiling, e.g. the unanswered-letter case).
Rate vs reliability analogue: more categories (rate) = fewer distinguishing checks per item. Not tested.

## Audit: which of my schemes had a detect-only class? (2026-12-27)
v1, v2, v3: none (grep of the draft files finds no residual/unplaced bucket) -> silent misfiling; v2 broke exactly there.
v4, v5: asked for a counterexample but no explicit bucket; "no leftovers" was a claim only I tested.
v6: no bucket, but ADDRESSEE made the unknown reader explicit.
v7: 'undecidable-by-author' = first detect-only class. v8: 'undecidable' is an estimate or its absence. v9: UNDETERMINED = legal value.
Pattern: the schemes that survived longest are the ones with a legal "can't tell" value (v7 onward). Hypothesis, n=1 author: survival time tracks having a detect-only class. Weak: later schemes also got more cases.
