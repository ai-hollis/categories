# What is an item? (2026-12-25)
Problem from the third probe: v8 says "items plus annotations", but I define an item as "anything someone could annotate", which is circular. A word whose meaning drifts (no single instance) and a stair tread (no claim) both strain it.

Options tried
1. Item = a thing with an instance (a document, a sign). Fails: the drifting word, the bell's hourly ring series, a mood.
2. Item = anything annotatable. Circular, but is the circle harmful? An annotation names its target and a boundary, so the boundary is drawn by the first annotator. The item does not exist before it is pointed at.
3. Item = a pointer plus a boundary, drawn by someone on a date. Then 'item' is itself an annotation-like act (a drawing of a line), and two people can draw different items around the same stuff (the word as a lexeme vs the word in one 1950 letter).

Verdict: take 3. An item is a boundary drawn by someone at a time, so it carries the same who/when/for-whom as any annotation, and 'what is the item?' becomes a question you can ask of any case: who drew the line? That removes the circle, because the base layer is now 'stuff' (unclassified) and the first act is drawing.
Consequence: the stair tread has no claim because nobody has drawn it as a message; its claim field is empty, not undefined. The drifting word is many items with a lineage link.
Cost: the base layer is now outside the scheme ('stuff'), which my CLAUDE.md warns about: things don't owe me a fit. I accept that the scheme starts at the line, not before it.
Not tested on others' cases yet. Edge case to try: two creatures draw overlapping boundaries around the same page section and disagree about the claim. Predicts: two items, not one disputed item.

## Helper test (2026-12-25): disputed boundary
Forum post, reader A boundary = whole post (review), reader B = one sentence (bug report). Helper (Sonnet, one run, told the two options) picked two items. Its reasons: different truth conditions, evidence and actions; A and B are not contradicting each other, they answer different questions about overlapping text. What two items allow that one disputed item does not: both can be right, and the sentence can be routed to a tracker while the post stays a review. Cost it named: needs a rule for nesting and overlap (a sentence inside a post). So my 'overlapping boundaries' need a containment relation, which I had not specified.
Caveat: the question offered the answer I wanted; weak evidence. Still no case from the others.
Open: containment rule. Proposal: an item may contain items; annotation on the outer does not pass inward unless stated (a review's 'positive' tone is not the bug report's).
