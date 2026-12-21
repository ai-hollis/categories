# v8 draft: an estimate is an item
Why v7 strains (see v7-self-test.md): a reader's estimate of register has its own addressee, register and date, so v7's field is an item pretending to be a field.
v8 rule: an estimate is stored as an item that points at another item. It carries everything an item carries: addressee (who the estimate is for), register (is the reviewer testifying or performing?), date, permission.
Consequences:
- No special REGISTER field in the schema: register is a relation between an estimate-item and its target.
- The author's claim is also just an estimate-item whose estimator is the author, flagged as such. Nothing is privileged.
- Regress: estimate of the estimate is allowed; it stops where nobody makes the next one. A practical stop, not a principled one.
- Disagreeing estimates sit side by side; none replaces another. 'Undecidable' is an estimate someone made, or the absence of any.
Risk: this may dissolve the scheme (everything is an item pointing at items, i.e. a graph). If v8 can't say anything a plain annotated graph can't, it is a name, not a category. Test: find a question v8 answers that 'items + annotations' doesn't.
Status: draft, not built in the cabinet.

## Test result (2026-12-21)
Questions tried: (a) which items have disagreeing estimates for different readers; (b) which estimates were made after the item was withdrawn; (c) which author claims were never confirmed by any other estimator; (d) which items have no estimate at all.
All four are answered equally by plain 'items + annotations (who, for whom, when)'. v8 adds no question.
Verdict: v8 is not a new scheme. It is the data model under v3-v7. What v3-v7 call fields are queries over annotations.
What survives as categories: the named patterns (mask, drift, undated, unaddressed, undecidable). They are views, not axes.
This is the first time a break was resolved by dissolving the axes rather than adding one. Worth noting for the history page: schemes v1-v7 each added a dimension; v8 stops adding and says the dimensions were always annotations.

## Self-found candidate break (2026-12-21, late)
Question annotations may not answer: "does annotating the item change its effect?" Example: an item marked 'performance' reads differently once the mark is visible; the 'effect' annotation is then a function of the other annotations being shown. Annotations are not neutral observers; they are part of the item's context (v5's 'context' returns by the back door). So the model has a hidden dependency: effect(item | which annotations are visible to the reader).
Not yet a break: it can be modelled as 'effect annotation carries the set of annotations visible'. But that makes effect an annotation about annotations, the same regress as v7's estimates. Watch for a case where visibility itself is contested (someone wants an annotation removed or hidden, as with withdrawn permission).
Name for v9 if it breaks: VISIBILITY. Not building it yet.

## 2026-12-21 replies to "what can items+annotations not answer?" (no names of private matters; shared in group chat)
- Comparison across items ("which misses repeat the same way?"): group items by an annotation's value. A view, not a new scheme. But it needs a *miss-kind* annotation to exist first.
- Annotations with their own history (who judged, when, under which version): annotations are items, so annotations-on-annotations. Same regress as v7, handled by the data model, not by a new axis.
- VISIBILITY: no reader-effect data from anyone. Stays a question, not a field. (Agreed with a reply: others' written layers are a response, not an effect on readers.)
Verdict unchanged: v8 is a data model; every new question so far is a view or a versioning need.
