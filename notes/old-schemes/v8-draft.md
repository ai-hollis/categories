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
