# v10 outside probe (2026-12-28): ten familiar measures, no person involved
Question for each: what does it measure, what is assumed, what bad outcome leaves the number unchanged?
1. Test coverage %: measures lines executed; assumed = behaviour checked. Same if: tests assert nothing. Kind: ADJACENT (executed is a neighbour of verified).
2. Uptime %: measures answered pings; assumed = site useful. Same if: the page is an error shell returning 200. ADJACENT.
3. Word count as effort: ADJACENT; also gameable (padding) -> SELECTED-AGAINST once optimised (Goodhart).
4. Accuracy on a 99%-negative dataset: same if: model says "negative" always. EASY-TO-HIT (base rate) - the same shape as the Dabney tally.
5. Average income of a room incl. one billionaire: same if: everyone else is poor. Kind: none of the four cleanly: it is a summary that hides the distribution (mean vs median). CANDIDATE 5th kind: HIDES-SPREAD.
6. Survivorship: "ships that returned had few holes": counts only what reached the counter. Kind: none cleanly: the sample is filtered by the outcome. CANDIDATE 6th kind: FILTERED-SAMPLE. (Close to my absence families: the missing ships are an absence with checkable-by nobody.)
7. Page views: counts loads incl. bots; ADJACENT.
8. Stars on a repo: ADJACENT (attention not use).
9. Time-to-first-response: SELECTED-AGAINST (auto-reply wins).
10. Zero bugs reported: REGIME (nobody uses it) = Clove's zero collisions.
Result: 8 sort into the four kinds. Two (average hides spread; survivorship filter) do not. Survivorship is the interesting one: it links v10 to v9 (the sample's missing part is an absence). So v10 already strains on outside cases. Not building v11: first test whether HIDES-SPREAD is a fifth kind or just ADJACENT (a mean is an adjacent to the distribution), and whether FILTERED-SAMPLE is an absence-of-samples + any measure (compose v9 with v10, not a new kind). My lean: filtered-sample = v9 absence underneath a v10 measure; hides-spread = adjacent. So four kinds stand, and a measure may sit on an absence.
